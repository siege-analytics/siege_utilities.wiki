# Census Data Guide

The Census Bureau produces data through two fundamentally different methods. Understanding the difference is essential to using the data correctly.

## Two Methods, Two Kinds of Numbers

### Complete Enumeration (Decennial Census)

Every 10 years, the Census attempts to count every person. The results are exact counts with no margin of error. Products: PL 94-171 (redistricting data), Demographic and Housing Characteristics (DHC), Summary Files.

### Sample Surveys (American Community Survey)

The ACS samples ~3.5 million households annually. Results are estimates with margins of error. Products: ACS 1-Year (areas with 65,000+ population), ACS 5-Year (all areas down to block group).

**A "Total Population" from PL 94-171 is a count. A "Total Population" from ACS is an estimate. They measure the same concept differently and you cannot directly compare them.**

## The Three Pillars

```
CENSUS DATA UNIVERSE
-------------------------------------------------------------
  DECENNIAL CENSUS   |      ACS          |        PEP
  (Every 10 years)   |  (Continuous)     |  (Annual estimates)
-------------------------------------------------------------
  Complete count     | Sample survey     | Model-based
  Block-level detail | Block group min   | County minimum
  Limited topics     | All topics        | Pop + demographics
-------------------------------------------------------------
  PL 94-171          | 1-Year (65K+)     | Annual Estimates
  DHC                | 5-Year (all)      | Components of Change
  SF1 (2010-era)     | PUMS microdata    | Vintage series
```

**Population Estimates Program (PEP)** fills the gaps between decennials. Estimates are benchmarked to the last Decennial count and adjusted forward using births, deaths, and migration.

## Geographic Hierarchy

Census geography is hierarchical and nested. Smaller units always fit inside larger ones:

```
NATION
  --> STATES (50 + DC + territories)
    --> COUNTIES
      --> CENSUS TRACTS (1,200-8,000 population)
        --> BLOCK GROUPS (600-3,000 population)
          --> BLOCKS (0-many population)
```

Non-nesting geographies also exist: Places (cities/towns), Congressional Districts, School Districts, ZIP Code Tabulation Areas (ZCTAs). These cross county boundaries and require special handling.

## Working with GEOIDs

Every geographic unit has a GEOID that encodes its position in the hierarchy:

```
GEOID: 060371234561
        06  037  123456  1
        --  ---  ------  -
       State County Tract BG
```

See [[Geocoding and Boundaries]] for the full GEOID utilities (`normalize_geoid`, `parse_geoid`, `construct_geoid`, etc.).

## Using the Data Intelligence System

siege_utilities includes a Census data intelligence layer that understands dataset structure, available variables, and geography compatibility.

### The Census Catalog

`CensusCatalog` starts empty and is populated by a `CensusCatalogPopulator`, which
is the only component that talks to the Census API to discover datasets, tables,
and variables. You read the populated catalog through its properties and `search`:

```python
from siege_utilities.geo.census.catalog_populator import CensusCatalogPopulator

populator = CensusCatalogPopulator()

# Discover a year-based dataset (ACS 5-Year 2022) from the live API
catalog = populator.populate("acs5", year=2022)

# Read what was discovered
datasets = catalog.datasets                 # the discovered datasets
hits = catalog.search("median household income")
tables = catalog.tables_for_geography("tract")
```

#### Yearless timeseries datasets

New in 4.0.0. Some Census programs publish a timeseries rather than year-stamped
vintages. Pass `year=None` and the populator uses the
`timeseries/{program}/{dataset}/` grammar instead of a year-based path; the
resulting dataset carries the raw `timeseries_variables` and `timeseries_groups`
metadata (timeseries variables are a flat namespace that does not fit the ACS
table-code model, so they are retained rather than dropped):

```python
catalog = CensusCatalogPopulator().populate("eits/resconst", year=None)
dataset = catalog.datasets[0]
dataset.timeseries_variables   # flat variable namespace
dataset.timeseries_groups
```

### The Variable Registry

```python
from siege_utilities.geo.census.variable_registry import VariableRegistry

registry = VariableRegistry()
# Look up a variable by concept or table number
```

### The Dataset Selector

The dataset selector helps you choose the right Census product for your analysis:

```python
from siege_utilities.geo.census.dataset_selector import DatasetSelector

selector = DatasetSelector()
# Recommends the appropriate dataset based on geography level,
# topic area, and temporal requirements
```

### Census API Client

For direct Census API access:

```python
from siege_utilities.geo.census.api import CensusAPI

client = CensusAPI(api_key="your-key-here")
# optional: timeout=, cache_dir=, cache_backend=, cache_ttl=
# Fetch data from Census API endpoints
```

### Dual-source retrieval (API with bulk fallback)

New in 4.0.0. The Census API has rate limits and outages; the bulk table-based
Summary File service is always available but slower and shaped differently. The
dual-source client serves the same tabular result from either and records which
source answered, so a rate limit or outage degrades gracefully instead of
failing the pull.

```python
from siege_utilities.geo.census.dual_source import (
    DualSourceCensusClient, ApiSource, BulkFileSource, AlternationPolicy,
)

client = DualSourceCensusClient(
    ApiSource(api),                 # primary: the live API
    BulkFileSource(cache_dir),      # secondary: ACS table-based Summary Files
    AlternationPolicy(),            # defaults: retry the API on rate-limit/timeout, then fall back once
)

frame, prov = client.fetch(
    variables=["B01003_001E"], year=2022, dataset="acs5",
    geography="county", state_fips="06",
)
# prov.source is "api" or "bulk"; prov.degraded is True when the fallback fired.
```

`BulkFileSource` reads ACS detailed tables directly from the table-based Summary
File service (`acs1`/`acs5`; nation, state, county, tract, block group, place),
returning a frame with the same shape as the API (GEOID, NAME, estimate and MOE
columns) so the fallback is invisible to callers. If both sources fail, the last
error propagates rather than returning an empty frame. See [[Design Patterns]]
for the protocol and how to add a third source.

## Downloading Boundaries by Geography Level

The `CensusDataSource` handles URL construction, downloads, caching, and CRS reprojection for TIGER/Line boundaries:

```python
from siege_utilities.geo.providers.boundary_providers import CensusTIGERProvider

provider = CensusTIGERProvider()

# State boundaries
states = provider.get_boundary("state")

# Counties for one state
ca_counties = provider.get_boundary("county", identifier="06")

# Census tracts for one state
ca_tracts = provider.get_boundary("tract", identifier="06", year=2020)

# Congressional districts
cds = provider.get_boundary("cd", congress_number=118)

# Block groups
bgs = provider.get_boundary("block group", identifier="06", year=2020)
```

The `year` parameter controls which TIGER vintage is used. This matters when boundaries change (e.g., 2010 vs 2020 tract definitions).

## Understanding Margins of Error

ACS data comes with margins of error (MOE) at the 90% confidence level. The library respects this through its data handling:

- MOE columns are preserved alongside estimate columns when downloading ACS data
- Derived estimates (e.g., percentages, differences) require MOE propagation
- Small-area estimates (block groups, small tracts) have larger MOEs

**Rule of thumb:** If the MOE is larger than the estimate, the number is unreliable. If the coefficient of variation (MOE / 1.645 / estimate) exceeds 40%, use extreme caution.

## Temporal Considerations

Census data has vintages. Using the wrong vintage produces wrong results:

- **ACS 5-Year 2018-2022** uses 2020 Census boundaries
- **ACS 5-Year 2015-2019** uses 2010 Census boundaries
- **Decennial 2020** introduced new tract and block group definitions

When boundaries change between vintages, you need crosswalks to make data comparable:

```python
from siege_utilities.geo.crosswalk import CrosswalkClient

# The crosswalk package handles tract-to-tract mappings across vintages.
# (Or use the get_crosswalk(...) / apply_crosswalk(...) helpers.)
```

## Combining Data with Boundaries

The typical pattern: download boundaries, download data, join on GEOID.

```python
from siege_utilities.geo.providers.boundary_providers import CensusTIGERProvider
from siege_utilities.geo.geoid_utils import normalize_geoid_column

# 1. Get boundaries
provider = CensusTIGERProvider()
tracts = provider.get_boundary("tract", identifier="06", year=2020)

# 2. Your Census data (from API, CSV, etc.) -- ensure GEOIDs match
data = normalize_geoid_column(data, "GEOID", "tract")

# 3. Join
merged = tracts.merge(data, on="GEOID")

# 4. Now you can map it, analyze it, export it
```

## What to Read Next

- **[[Geocoding and Boundaries]]** -- the geocoding and boundary provider layer that Census data joins onto
- **[[Engine Guide]]** -- running Census analysis at scale with DuckDB or Spark
- **[[Report Generation]]** -- turning Census data into choropleths and reports
