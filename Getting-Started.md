# Getting Started

## Installation Tiers

siege_utilities has a small core and optional dependency groups. Install only what you need.

### Core (minimal)

```bash
pip install siege-utilities
```

Gives you: configuration, file operations, logging, string utilities, reference data lookups. Core dependencies are `pyyaml`, `requests`, `httpx`, `tqdm`, and `pydantic`.

### Core + Data

```bash
pip install "siege-utilities[data]"
```

Adds pandas, numpy, openpyxl, pyarrow, scipy, and faker. Enough for tabular work without any geospatial dependencies. Note that `pandas` is capped `>=2.0,<3.0` (pandas 3.0's Arrow-backed default string dtype is not yet stable on the current native stack).

### Geo (recommended for most users)

```bash
pip install "siege-utilities[geo]"
```

Adds the geo stack: geopandas, shapely, pyproj, fiona, geopy, rtree, mapclassify, tobler, osmnx, pysal, numba, censusgeocode, and more. This is the gravitational center of the library -- most workflows start here. With compatible binary wheels it installs **without system GDAL**, because those wheels (Fiona, Shapely, PyProj, etc.) bundle their own GDAL/GEOS/PROJ.

**Note:** the native OSGeo bindings (`from osgeo import gdal`) are a separate opt-in `[gdal]` extra — not part of `[geo]`. The wheel-based `[geo]` stack needs no system GDAL on common platforms; you only need a system `libgdal` if pip has to **build Fiona or Rasterio from source** (or you install Pyogrio), or if you want the native `[gdal]` bindings, in which case pin them to your installed libgdal:

```bash
pip install "siege-utilities[geo]"
pip install "gdal==$(gdal-config --version)"   # requires system GDAL: brew install gdal / apt install gdal-bin libgdal-dev
```

Without GDAL you can still do in-memory geometry work; read GeoParquet or GeoJSON instead of Shapefiles. See the [[Databricks Guide]] for managed-environment paths.

### GeoDjango

```bash
pip install "siege-utilities[geodjango]"
```

Adds Django, DRF, DRF-GIS, and psycopg2-binary for building spatial APIs backed by PostGIS.

### Full Installation

```bash
pip install "siege-utilities[all]"
```

Everything except dev tools. Use this for a workstation where disk space is not a concern.

### Development

```bash
pip install "siege-utilities[dev]"
```

Adds pytest, hypothesis, black, flake8, bandit, and notebook testing tools.

## Verify Your Install

```python
import siege_utilities as su

# If you installed [geo]:
from siege_utilities.geo.crs import get_default_crs
print(f"Default CRS: {get_default_crs()}")  # EPSG:4326
```

If this raises `ImportError`, the geospatial dependencies are not installed. The error message will tell you which package is missing and how to install it.

## Your First Composition Chain

This walkthrough runs through the canonical chain: geocode an address, get its GEOID, fetch the boundary, and display it.

### Step 1: Geocode an address

The library provides two geocoding paths. Nominatim (OpenStreetMap) works for any address worldwide. The Census Bureau geocoder returns FIPS codes directly for US addresses.

```python
import json
from siege_utilities.geo.geocoding import use_nominatim_geocoder

# Nominatim geocoding -- returns JSON with lat/lng
result = use_nominatim_geocoder("1600 Pennsylvania Ave, Washington, DC")
if result:
    coords = json.loads(result)
    print(f"Lat: {coords['nominatim_lat']}, Lng: {coords['nominatim_lng']}")
```

For US addresses where you need FIPS codes (state, county, tract, block):

```python
from siege_utilities.geo.providers.census_geocoder import geocode_single

result = geocode_single(
    street="1600 Pennsylvania Ave NW",
    city="Washington",
    state="DC",
    zipcode="20500",
)
if result.matched:
    print(f"State FIPS: {result.state_fips}")
    print(f"County FIPS: {result.county_fips}")
    print(f"Tract: {result.tract}")
```

### Step 2: Work with GEOIDs

GEOIDs are hierarchical Census identifiers. The library normalizes and validates them:

```python
from siege_utilities.geo.geoid_utils import normalize_geoid, parse_geoid

# Normalize a GEOID that lost its leading zero
geoid = normalize_geoid("6037", "county")  # Returns "06037"

# Parse a GEOID into its components
components = parse_geoid("06037101100", "tract")
# {'state': '06', 'county': '037', 'tract': '101100'}
```

### Step 3: Fetch boundaries

```python
from siege_utilities.geo.providers.boundary_providers import resolve_boundary_provider

# The provider factory selects Census TIGER for US, GADM for international
provider = resolve_boundary_provider("US")
gdf = provider.get_boundary("county", identifier="06")  # California counties

print(f"Found {len(gdf)} counties")
print(gdf.columns.tolist())
```

### Step 4: Put it together

```python
# Geocode -> GEOID -> boundary -> display
from siege_utilities.geo.providers.census_geocoder import geocode_single
from siege_utilities.geo.geoid_utils import construct_geoid
from siege_utilities.geo.providers.boundary_providers import resolve_boundary_provider

result = geocode_single("350 Fifth Ave", "New York", "NY", "10118")
if result.matched:
    county_geoid = construct_geoid(
        state=result.state_fips,
        county=result.county_fips,
        geography="county",
    )
    print(f"County GEOID: {county_geoid}")  # 36061 (New York County)

    provider = resolve_boundary_provider("US")
    gdf = provider.get_boundary("county", identifier=result.state_fips)
    my_county = gdf[gdf["GEOID"] == county_geoid]
    print(f"County name: {my_county.iloc[0]['NAME']}")
```

## What to Read Next

- **[[Geocoding and Boundaries]]** -- deeper coverage of geocoding providers, batch geocoding, CRS management
- **[[Census Data Guide]]** -- understanding Census data products and how to use them
- **[[Engine Guide]]** -- running your analysis at different scales
- **[[Credential Setup]]** -- configuring API keys and secrets before calling external services

## Troubleshooting

### ImportError on first use

The library uses PEP 562 lazy loading. Import errors surface when you first access a name, not at module import time. The error message tells you which optional dependency is missing:

```
ImportError: pyproj is required for reproject_geom.
Install with: pip install 'siege-utilities[geo]'
```

Follow the install instruction in the error. Do not catch and swallow these errors -- they are telling you something you need to fix.

### GDAL not found

If you see errors about GDAL/OGR, the C libraries are not installed:

```bash
# macOS
brew install gdal

# Ubuntu/Debian
sudo apt install gdal-bin libgdal-dev

# Then reinstall the Python bindings
pip install --force-reinstall "siege-utilities[geo]"
```

If you cannot install GDAL (serverless, Databricks), see [[Databricks Guide]] for GDAL-free spatial paths using Sedona or DuckDB-spatial.
