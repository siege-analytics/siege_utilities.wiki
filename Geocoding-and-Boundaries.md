# Geocoding and Boundaries

Geocoding places addresses in space. Boundaries define the regions those points fall within. Together they form the first two links of the composition chain.

## Geocoding Providers

siege_utilities provides two geocoding paths with different tradeoffs.

### Nominatim (OpenStreetMap)

Works worldwide. Returns coordinates (lat/lng) but not Census FIPS codes. Good for international addresses or when you only need a point on a map.

```python
import json
from siege_utilities.geo.geocoding import use_nominatim_geocoder

result = use_nominatim_geocoder("10 Downing Street, London, UK")
if result:
    coords = json.loads(result)
    lat = coords["nominatim_lat"]
    lng = coords["nominatim_lng"]
    print(f"{lat}, {lng}")
```

Nominatim results are cached in a local SpatiaLite database to avoid repeated API calls:

```python
from siege_utilities.geo.geocoding import SpatiaLiteCache

cache = SpatiaLiteCache()
# Cache is used automatically by use_nominatim_geocoder
```

You can also get structured classification data (place type, administrative hierarchy):

```python
from siege_utilities.geo.geocoding import NominatimGeoClassifier

classifier = NominatimGeoClassifier()
# Classify an address into admin hierarchy
```

### Census Bureau Geocoder (US only)

Returns FIPS codes directly (state, county, tract, block) -- no spatial join needed. Supports historical vintages for temporal accuracy.

```python
from siege_utilities.geo.providers.census_geocoder import (
    geocode_single,
    geocode_batch,
    CensusVintage,
    CensusGeocodeResult,
)

# Single address
result = geocode_single(
    street="1600 Pennsylvania Ave NW",
    city="Washington",
    state="DC",
    zipcode="20500",
)
if result.matched:
    print(f"State: {result.state_fips}")
    print(f"County: {result.county_fips}")
    print(f"Tract: {result.tract}")
    print(f"Block: {result.block}")
    print(f"Lat: {result.lat}, Lng: {result.lon}")
```

### Batch Geocoding

The Census geocoder accepts CSV batches of up to 10,000 addresses. For larger sets, `geocode_batch_chunked` handles the splitting automatically:

```python
from siege_utilities.geo.providers.census_geocoder import (
    geocode_batch,
    geocode_batch_chunked,
    geocode_results_to_dataframe,
    CensusVintage,
)

# addresses is a list of dicts with keys: id, street, city, state, zipcode
addresses = [
    {"id": "1", "street": "1600 Pennsylvania Ave NW", "city": "Washington", "state": "DC", "zipcode": "20500"},
    {"id": "2", "street": "350 Fifth Ave", "city": "New York", "state": "NY", "zipcode": "10118"},
]

# Small batch (under 10,000)
results = geocode_batch(addresses, vintage=CensusVintage.CENSUS_2020)

# Large batch -- automatically chunks into 10k pieces
results = geocode_batch_chunked(addresses, vintage=CensusVintage.CENSUS_2020)

# Convert results to a DataFrame
df = geocode_results_to_dataframe(results)
```

### Vintage Selection

Census geography changes over time. The geocoder supports historical vintages so you can geocode against the boundaries that were in effect when your data was collected:

```python
from siege_utilities.geo.providers.census_geocoder import (
    CensusVintage,
    select_vintage_for_cycle,
)

# Auto-select the appropriate vintage for an election cycle year
vintage = select_vintage_for_cycle(2018)  # Returns CensusVintage.CENSUS_2020

# Or specify explicitly
vintage = CensusVintage.CENSUS_2020
```

## Boundary Providers

Boundary providers are pluggable -- you get the same interface regardless of which data source backs it.

### The Provider Factory

```python
from siege_utilities.geo.providers.boundary_providers import resolve_boundary_provider

# Automatically selects Census TIGER for US, GADM for international
us_provider = resolve_boundary_provider("US")
de_provider = resolve_boundary_provider("DE")
```

### Census TIGER/Line (US)

Downloads boundaries from the Census Bureau's TIGER/Line files. Supports all standard geographic levels.

```python
from siege_utilities.geo.providers.boundary_providers import CensusTIGERProvider

provider = CensusTIGERProvider()

# What levels are available?
print(provider.list_levels())

# Fetch county boundaries for California
counties = provider.get_boundary("county", identifier="06")

# Fetch all congressional districts (118th Congress)
cds = provider.get_boundary("cd", congress_number=118)

# Fetch tracts for a specific state
tracts = provider.get_boundary("tract", identifier="06", year=2020)
```

The provider wraps `CensusDataSource`, which handles URL construction, caching, retries, and CRS reprojection.

### GADM (International)

The Database of Global Administrative Areas provides boundaries for every country.

```python
from siege_utilities.geo.providers.boundary_providers import GADMProvider

provider = GADMProvider()

# Fetch admin level 1 (states/provinces) for Germany
states = provider.get_boundary("admin1", country_code="DEU")
```

### RDH (Redistricting Data Hub)

For redistricting-specific boundaries (precinct-level, proposed plans):

```python
from siege_utilities.geo.providers.boundary_providers import RDHProvider

provider = RDHProvider()
```

### Shared Contract

All providers implement the same interface:

```python
class BoundaryProvider(ABC):
    provider_name: str                    # Human-readable name
    def get_boundary(level, identifier=None, **kwargs) -> GeoDataFrame
    def list_levels() -> list[str]
    def is_available() -> bool
```

Same return shape. Same failure modes (`BoundaryFetchError`). Same column names in the output. This means you can swap providers without changing downstream code.

## Working with GEOIDs

GEOIDs are hierarchical identifiers for Census geographies. They encode the nesting structure:

```
06     037    101100    1       2345
--     ---    ------    -       ----
State  County  Tract   BG      Block

06037          = County (5 digits)
06037101100    = Tract (11 digits)
060371011001   = Block Group (12 digits)
```

### Normalize and Validate

Numeric data processing often strips leading zeros. The library fixes this:

```python
from siege_utilities.geo.geoid_utils import (
    normalize_geoid,
    validate_geoid,
    can_normalize_geoid,
    parse_geoid,
    construct_geoid,
)

# Fix a GEOID that lost its leading zero
normalize_geoid("6037", "county")       # "06037"

# Strict validation (requires leading zeros)
validate_geoid("06037", "county")       # True
validate_geoid("6037", "county")        # False (missing leading zero)

# Can we fix it?
can_normalize_geoid("6037", "county")   # True

# Parse into components
parse_geoid("06037101100", "tract")
# {'state': '06', 'county': '037', 'tract': '101100'}

# Build from components
construct_geoid(state="06", county="037", geography="county")  # "06037"
```

### Prepare GEOIDs for Joins

When joining boundary data to tabular data, GEOIDs must match exactly:

```python
from siege_utilities.geo.geoid_utils import (
    normalize_geoid_column,
    prepare_geoid_for_join,
    find_geoid_column,
)

# Normalize an entire DataFrame column
df = normalize_geoid_column(df, "GEOID", "county")

# Find the GEOID column automatically
geoid_col = find_geoid_column(df)
```

## CRS Management

The library defaults to EPSG:4326 (WGS 84, latitude/longitude). You can change the default globally:

```python
from siege_utilities.geo.crs import get_default_crs, set_default_crs

print(get_default_crs())    # "EPSG:4326"

# Change the default for this session
set_default_crs("EPSG:3857")  # Web Mercator
```

For geometry-level reprojection with explicit axis-order control:

```python
from siege_utilities.geo.crs import reproject_geom, reproject_if_needed

# Reproject a GeoDataFrame to match a target CRS
gdf = reproject_if_needed(gdf, "EPSG:3857")

# Reproject a single geometry with axis-order control
# "trad_gis" = lon-first (file conventions, most common)
# "auth_compliant" = lat-first (EPSG authority, standards-compliant)
geom = reproject_geom(geom, src_crs="EPSG:4326", dst_crs="EPSG:3857",
                       axis_order="trad_gis")
```

**Axis order matters.** GeoJSON and Shapefiles store coordinates lon-first (x, y), but EPSG:4326 technically specifies lat-first (y, x). The default `"trad_gis"` mode honors file conventions. Only use `"auth_compliant"` if you know your pipeline requires it.

## Spatial Joins

Once you have boundaries and point data in the same CRS, join them:

```python
import geopandas as gpd

# points_gdf has a geometry column from geocoding
# boundaries_gdf has polygon geometries from a boundary provider
joined = gpd.sjoin(points_gdf, boundaries_gdf, how="inner", predicate="within")
```

Or use the engine-agnostic spatial join (see [[Engine Guide]]):

```python
from siege_utilities.engines.dataframe_engine import get_engine, Engine

engine = get_engine(Engine.PANDAS)
joined = engine.spatial_join(points, boundaries, predicate="within")
```
