# Databricks Guide

Azure Databricks is a first-class deployment target. This guide covers why it needs special handling and how to work around the constraints.

## The GDAL Problem

The default geospatial stack (GDAL/OGR, Fiona, rasterio) requires C libraries that cannot be installed on Azure Databricks managed clusters. This is not a configuration issue -- it is a platform constraint.

siege_utilities addresses this with three strategies:

1. **The DataFrame bridge** -- move data between Spark and driver-side GeoPandas
2. **Apache Sedona** -- spatial operations natively in Spark
3. **DuckDB-spatial** -- lightweight spatial operations without GDAL

## The DataFrame Bridge

The bridge pattern: Spark handles distributed computation, then results are collected to the driver where GeoPandas can do spatial work, then pushed back to Spark.

```python
from siege_utilities.databricks import (
    spark_to_pandas,
    pandas_to_spark,
    spark_to_geopandas,
    geopandas_to_spark,
)

# Spark DataFrame --> pandas (for non-spatial work)
pdf = spark_to_pandas(spark_df, limit=100_000)

# pandas --> Spark
spark_df = pandas_to_spark(pdf)

# Spark --> GeoPandas (for spatial work on the driver)
gdf = spark_to_geopandas(
    spark_df,
    geometry_column="geometry",  # column containing WKT or WKB hex
    geometry_format="wkt",       # "wkt" or "wkb_hex"
    target_crs="EPSG:4326",
)

# GeoPandas --> Spark (geometry serialized as WKT for cluster safety)
spark_df = geopandas_to_spark(
    gdf,
    geometry_column="geometry",
    geometry_format="wkt",       # serializes geometry to WKT string
    crs_column="geometry_crs",   # stores the CRS as a string column
)
```

**Key constraint:** The bridge collects data to the driver. Do not bridge datasets that exceed driver memory. Filter and aggregate in Spark first, bridge the results.

### Typical Bridge Workflow

```python
from siege_utilities.databricks import spark_to_geopandas, geopandas_to_spark

# 1. Big data work in Spark
spark_df = spark.read.parquet("/mnt/data/addresses.parquet")
state_totals = spark_df.groupBy("state_fips").count()

# 2. Bridge to GeoPandas for spatial operations
gdf = spark_to_geopandas(state_totals, geometry_column="centroid_wkt")

# 3. Spatial join with boundaries (on the driver)
import geopandas as gpd
boundaries = gpd.read_parquet("/dbfs/boundaries/states.parquet")
joined = gpd.sjoin(gdf, boundaries, predicate="within")

# 4. Bridge results back to Spark
result_spark = geopandas_to_spark(joined)
result_spark.write.parquet("/mnt/output/state_analysis.parquet")
```

## Apache Sedona

For spatial operations that must stay distributed (too large to bridge), use Sedona:

```bash
pip install "siege-utilities[distributed]"
# Installs pyspark and apache-sedona
```

Sedona provides spatial SQL and DataFrame operations natively in Spark:

```python
from sedona.spark import SedonaContext

sedona = SedonaContext.builder().getOrCreate()

# Register spatial functions
sedona.sql("""
    SELECT ST_GeomFromWKT(geometry_wkt) as geom, *
    FROM addresses
""")

# Spatial join in distributed Spark
sedona.sql("""
    SELECT a.*, b.county_name
    FROM addresses a, boundaries b
    WHERE ST_Contains(b.geom, a.geom)
""")
```

## DuckDB-Spatial

For medium-scale spatial work without GDAL:

```bash
pip install "siege-utilities[performance]"
```

DuckDB's spatial extension provides geometry operations in a single process:

```python
import duckdb

conn = duckdb.connect()
conn.execute("INSTALL spatial; LOAD spatial;")

# Read spatial data
conn.execute("""
    SELECT ST_GeomFromWKB(geometry) as geom, *
    FROM 'boundaries.parquet'
""")

# Spatial operations
conn.execute("""
    SELECT a.*, b.county_name
    FROM points a, boundaries b
    WHERE ST_Contains(b.geom, a.geom)
""")
```

## Workspace Authentication

```python
from siege_utilities.databricks import get_workspace_client

# Uses Databricks SDK authentication (token, OAuth, or Azure AD)
client = get_workspace_client()
```

## Databricks Secrets

Use Databricks secret scopes instead of environment variables:

```python
from siege_utilities.databricks.secrets import (
    ensure_secret_scope,
    put_secret,
    get_runtime_secret,
    runtime_secret_exists,
)

from siege_utilities.databricks.auth import get_workspace_client

wc = get_workspace_client()

# Create a scope if it does not exist (the workspace client is required)
ensure_secret_scope("siege-analytics", wc)

# Store and retrieve secrets (put_secret takes scope, key, value, workspace_client)
put_secret("siege-analytics", "census-api-key", "your-key-here", wc)
api_key = get_runtime_secret("siege-analytics", "census-api-key")

# Check existence without retrieving
if runtime_secret_exists("siege-analytics", "census-api-key"):
    print("Secret is configured")
```

## Spark Session Management

```python
from siege_utilities.databricks.session import get_active_spark_session, get_dbutils

# Get the active Spark session. By default it returns the existing session and
# does NOT create one; pass create_if_missing=True to build one when absent.
spark = get_active_spark_session(create_if_missing=True)

# Get dbutils for DBFS, widgets, secrets
dbutils = get_dbutils()
```

## LakeBase and Lakehouse Federation

For connecting Databricks to external databases:

```python
from siege_utilities.databricks import (
    build_jdbc_url,
    build_lakebase_psql_command,
    build_pgpass_entry,
    build_foreign_table_sql,
    build_schema_and_table_sync_sql,
)

# Build a JDBC URL for external database access (the db param is `dbname`)
jdbc_url = build_jdbc_url(host="db.example.com", dbname="analytics", port=5432)

# Generate SQL for foreign table federation. connection_name and source_schema
# are required (the Unity Catalog connection and the schema on the source DB).
sql = build_foreign_table_sql(
    catalog="external_pg",
    schema="public",
    table="voter_rolls",
    connection_name="pg_conn",
    source_schema="public",
)
```

## Asset Bundle Integration

```python
from siege_utilities.databricks import build_databricks_run_url

# Construct a run URL for linking in notifications/logs
# (host, workspace_id, run_id)
run_url = build_databricks_run_url(host="https://adb-xxx.azuredatabricks.net",
                                   workspace_id="<org-id>",
                                   run_id="12345")
```

## Choosing Your Spatial Strategy

| Situation | Strategy |
|---|---|
| Result fits in driver memory | DataFrame bridge to GeoPandas |
| Need distributed spatial joins | Apache Sedona |
| Medium scale, no GDAL available | DuckDB-spatial |
| Complex spatial analysis (interpolation, buffers) | Bridge to driver, use full OSGeo stack |
| Simple point-in-polygon at scale | Sedona ST_Contains in Spark SQL |

The constraint (no GDAL on managed clusters) must be explicit in your code. A missing non-GDAL path is a gap to fill, not a design choice to accept.

## What to Read Next

- **[[Engine Guide]]** -- the engine abstraction that underlies all backend choices
- **[[Credential Setup]]** -- configuring secrets on Databricks
- **[[Geocoding and Boundaries]]** -- getting spatial data into the system
