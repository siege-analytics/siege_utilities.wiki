# Engine Guide

The engine abstraction lets you run the same analytical operations on different backends without rewriting your code. Consumer code should not branch on backend -- a reporting module summarizing voter rolls should not care whether the frame came from a 10-million-row Spark job or a 5-row pandas test fixture.

## When to Use Which Engine

| Engine | Best for | Install extra |
|---|---|---|
| **pandas** | Exploration, prototyping, datasets that fit in memory | `[data]` |
| **DuckDB** | Medium-scale analytics (millions of rows), fast aggregations on local files | `[performance]` |
| **Spark** | Distributed computation, datasets too large for one machine, Databricks deployments | `[distributed]` |
| **PostGIS** | Persistent spatial data, multi-user access, spatial indexes, production databases | `[database,geo]` |

**The choice is about scale and deployment, not about correctness.** All engines produce the same logical result for the same operation.

## Basic Usage

```python
# Either import works; the top-level re-export also carries the 9.0 seams
from siege_utilities.engines import get_engine, available_engines
from siege_utilities.engines.dataframe_engine import Engine

available_engines()            # ['duckdb', 'pandas', 'postgis', 'spark']

# String or enum -- both work
engine = get_engine("pandas")
engine = get_engine(Engine.PANDAS)

# Read data
df = engine.read_csv("voters.csv")
df = engine.read_parquet("boundaries.parquet")

# Aggregate
result = engine.groupby_agg(df, ["county"], {"population": "sum"})

# Convert to pandas for final display
pdf = engine.to_pandas(result)
```

## The DataFrameEngine Interface

Every engine implements these operations:

```python
class DataFrameEngine(ABC):
    name: str                                    # "pandas", "duckdb", "spark", "postgis"

    # I/O
    def read_csv(path, **kwargs) -> Any
    def read_parquet(path, **kwargs) -> Any
    def read_spatial(path, *, crs=None, **kwargs) -> Any

    # SQL
    def query(sql, **kwargs) -> Any

    # Transforms
    def to_pandas(df) -> pd.DataFrame
    def groupby_agg(df, group_cols, agg_dict) -> Any
    def filter(df, condition) -> Any
    def join(left, right, on, how="inner") -> Any

    # Spatial
    def spatial_join(left, right, how="inner", predicate="intersects") -> Any
    def buffer(df, distance, ...) -> Any
```

### Supported Aggregations

All engines support: `sum`, `mean`, `avg`, `count`, `min`, `max`, `first`, `last`, `stddev`, `variance`.

Spark additionally supports: `approx_count_distinct`.

`mean` and `avg` are interchangeable -- both are accepted and normalized to the engine's native spelling.

## `query()` vs `query_to_pandas()` (9.0)

Every `DataFrameEngine` has a normalized query contract:

- **`engine.query(sql)`** returns the engine's **native** DataFrame (a pandas frame for the pandas engine, a Spark DataFrame for Spark, and so on) -- use it when you want to stay on the engine and keep composing.
- **`engine.query_to_pandas(sql)`** runs `query()` and returns an **eager** `pandas.DataFrame` -- use it when you need a materialized pandas frame regardless of which engine produced it.

```python
engine = get_engine("duckdb")
native = engine.query("SELECT state, SUM(count) AS n FROM voters GROUP BY state")  # DuckDB-native
pdf    = engine.query_to_pandas("SELECT * FROM voters LIMIT 100")                  # always pandas
```

If you previously relied on `query()` returning pandas from a non-pandas engine, switch that call site to `query_to_pandas()`.

## Registering a Custom Engine (9.0)

A downstream project can add its own executor (a lakehouse/Delta engine, a Sedona-native engine) **without** editing the built-in `Engine` enum or `dataframe_engine.py`:

```python
from siege_utilities.engines import (
    register_engine, unregister_engine, available_engines, get_engine,
)

register_engine("delta", MyDeltaEngine)   # MyDeltaEngine subclasses DataFrameEngine
engine = get_engine("delta")
```

`register_engine` validates that the class is a `DataFrameEngine` subclass and refuses to shadow a built-in name; `get_engine` resolves a registered custom name after the built-ins.

## Technology-Appropriate Implementation

The engine abstraction serves the general case. When you need engine-specific capabilities, use them directly. **Do not transliterate one engine's idioms into another.**

### pandas: Use vectorized operations

```python
engine = get_engine("pandas")
df = engine.read_csv("data.csv")

# Good -- pandas strengths: vectorized ops, groupby-apply
pdf = engine.to_pandas(df)
pdf["pct"] = pdf["count"] / pdf.groupby("state")["count"].transform("sum")
```

### DuckDB: Use SQL strengths

```python
engine = get_engine("duckdb")

# Good -- SQL strengths: window functions, CTEs
result = engine.query("""
    WITH state_totals AS (
        SELECT state, SUM(count) as total
        FROM voters
        GROUP BY state
    )
    SELECT v.*, v.count::FLOAT / s.total AS pct
    FROM voters v
    JOIN state_totals s ON v.state = s.state
""")
```

### Spark: Use distributed idioms

```python
engine = get_engine("spark")
df = engine.read_parquet("hdfs:///data/voters.parquet")

# Good -- Spark strengths: partition-aware operations
result = engine.groupby_agg(df, ["state", "county"], {"population": "sum"})

# When you need Spark SQL directly:
from pyspark.sql import functions as F, Window
spark_df = df  # already a Spark DataFrame
w = Window.partitionBy("state")
spark_df = spark_df.withColumn("pct", F.col("count") / F.sum("count").over(w))
```

### PostGIS: Use spatial SQL

```python
engine = get_engine("postgis")

# Good -- PostGIS strengths: spatial indexes, ST_ functions, lateral joins
result = engine.query("""
    SELECT t.geoid, t.name,
           ST_Area(t.geom::geography) / 1e6 AS area_km2,
           p.population,
           p.population / (ST_Area(t.geom::geography) / 1e6) AS density
    FROM tracts t
    JOIN population p ON t.geoid = p.geoid
    WHERE ST_Intersects(t.geom, ST_MakeEnvelope(-118.5, 33.7, -118.1, 34.1, 4326))
""")
```

## Spatial Operations Across Engines

All engines support spatial I/O and spatial joins through the same interface:

```python
engine = get_engine("pandas")  # or "duckdb", "spark", "postgis"

# Read spatial data (Shapefile, GeoJSON, GeoParquet, GPKG)
boundaries = engine.read_spatial("counties.geojson")
points = engine.read_spatial("locations.geojson")

# Spatial join
joined = engine.spatial_join(points, boundaries, predicate="within")

# Buffer
buffered = engine.buffer(boundaries, distance=1000)  # meters
```

The default CRS is controlled by `siege_utilities.geo.crs.get_default_crs()` (EPSG:4326 unless you change it).

## Switching Engines

The main reason to switch engines is scale:

1. **Start with pandas** -- load your data, explore it, verify your logic
2. **Move to DuckDB** -- when pandas runs out of memory or gets slow (typically 1-10M+ rows)
3. **Move to Spark** -- when the data does not fit on one machine, or you are deploying to Databricks
4. **Use PostGIS** -- when you need persistence, multi-user access, or complex spatial queries

```python
# Same logic, different scale
for engine_name in ["pandas", "duckdb", "spark"]:
    engine = get_engine(engine_name)
    df = engine.read_parquet("data.parquet")
    result = engine.groupby_agg(df, ["state"], {"pop": "sum"})
    print(f"{engine_name}: {engine.to_pandas(result).shape}")
```

## What to Read Next

- **[[Databricks Guide]]** -- using the Spark engine on Azure Databricks with the GeoPandas bridge
- **[[Geocoding and Boundaries]]** -- spatial data that feeds into engine operations
- **[[Report Generation]]** -- turning engine output into reports
