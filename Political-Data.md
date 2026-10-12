# Political Data

The political package provides DDL-layer entities for political infrastructure shared across projects (LegiNation, socialwarehouse, electinfo). It encodes domain expertise -- what political data structures exist and how they relate -- not domain analysis.

## Core Entities

The political schema defines these tables (managed via raw SQL migrations in PostgreSQL):

### Seats

A political identity that persists across redistricting cycles. A Senate seat for California exists regardless of which district boundaries are in effect.

```python
from siege_utilities.political.readers import seats

# Read all seats via any engine
all_seats = seats(engine)

# Filter by office type
senate_seats = seats(engine, office_code="SEN")

# Filter by state
ca_seats = seats(engine, state_code="CA")

# Filter by Senate class (for staggered terms)
class_1 = seats(engine, senate_class=1)
```

### Office Terms and Congressional Terms

Service periods that link a person to a Seat for a specific time range.

### Redistricting Plans

Plan-scoped mappings from Seats to polygons. A redistricting plan has an effective date range -- the same Seat maps to different polygons under different plans.

### State Election Calendars

Per-state election dates for each election cycle.

## Temporal Awareness

Political geography is inherently temporal. The library enforces this:

- **Redistricting plans have effective dates.** A congressional district boundary is only valid during the congress that adopted it.
- **Congress number maps to vintage year.** The 118th Congress uses 2020 Census boundaries. The 116th Congress uses 2010 Census boundaries. Getting this mapping wrong produces silently wrong spatial joins.
- **Senate classes create staggered cycles.** Class 1, 2, and 3 seats are up for election in different years.

## Schema Migrations

The political schema lives in PostgreSQL. Consumer projects apply these migrations before their own:

```python
from siege_utilities.schema import MigrationRunner
from siege_utilities.political import schema_migrations_dir

# Apply political schema migrations first
political_runner = MigrationRunner(
    dsn="postgresql://user:pass@host/db",
    migrations_dir=schema_migrations_dir(),
    tracking_schema="political",
    tracking_table="_schema_migrations",
)
political_runner.apply_all()

# Then apply the consumer project's own migrations
```

The `schema_migrations_dir()` function returns the path to the raw SQL migration files bundled with the package.

## Cross-Engine Reading

The readers module works with any `DataFrameEngine` backend:

```python
from siege_utilities.engines.dataframe_engine import get_engine
from siege_utilities.political.readers import seats

# PostgreSQL (direct query)
engine = get_engine("postgis")
df = seats(engine, state_code="CA")

# Spark (JDBC read via PostgreSQL driver)
engine = get_engine("spark")
df = seats(engine, state_code="CA")

# DuckDB (postgres_scanner extension)
engine = get_engine("duckdb")
df = seats(engine, state_code="CA")

# pandas (SQLAlchemy + pandas.read_sql)
engine = get_engine("pandas")
df = seats(engine, state_code="CA")
```

**Note on parameter binding:** Readers pass `params=` to `engine.query()`. PostGIS forwards them to the underlying read. DuckDB silently ignores `params`, so a filter passed that way has no effect. Spark is stricter still -- its `query()` rejects any engine-specific kwarg and raises `NotImplementedError` if `params` is supplied. The pandas engine requires a `connection=` kwarg and raises without one, so a reader on pandas needs a connection-bound engine. In short: use PostGIS for parameter-bound reader queries; on the other engines, apply filters through the engine's own mechanisms rather than `params`.

## Relationship to Geospatial Data

Political entities need space-time location to be analytically useful. The typical pattern:

1. Query political seats and terms from the political schema
2. Join redistricting plan boundaries from Census TIGER (congressional districts) or RDH (state legislative districts)
3. Match the vintage year to the congress number
4. Overlay demographic data for the correct Census vintage

```python
from siege_utilities.political.readers import seats
from siege_utilities.geo.providers.boundary_providers import CensusTIGERProvider

# Get congressional seats for a state
ca_cds = seats(engine, office_code="CD", state_code="CA")

# Get the matching boundaries (118th Congress -> 2020 vintage)
provider = CensusTIGERProvider()
cd_boundaries = provider.get_boundary("cd", identifier="06", congress_number=118)

# Join on district identifier
# (exact join logic depends on your GEOID/district mapping)
```

## Precinct and VTD Data

For precinct-level political data (election results, voter files), the library provides matching and crosswalk tools:

```python
from siege_utilities.geo.precinct_vtd import (
    # Precinct-to-VTD matching, name normalization, fuzzy joins
)
```

Precinct names from different vendors (Secretary of State, county registrars, third-party data) rarely agree. The library provides canonicalization and fuzzy matching; heavy entity resolution belongs in downstream applications.

## What to Read Next

- **[[Census Data Guide]]** -- the Census boundaries and demographics that political geography overlays onto
- **[[Geocoding and Boundaries]]** -- boundary providers including Census TIGER for congressional districts
- **[[Engine Guide]]** -- the engine abstraction that powers cross-backend political data reads
