# Enhanced Census Utilities

## Overview

The Enhanced Census Utilities provide intelligent, dynamic access to U.S. Census Bureau TIGER/Line shapefiles and demographic data. Unlike traditional approaches that require manual URL construction, our system automatically discovers available data and provides intelligent recommendations.

## Key Features

### 🧠 **Intelligent Data Discovery**
- **Dynamic Year Detection**: Automatically finds available Census years
- **Boundary Type Mapping**: Discovers available geographic boundary types
- **URL Construction**: Builds correct download URLs automatically
- **State Information**: Comprehensive FIPS codes, names, and abbreviations

### 🎯 **Smart Data Selection**
- **Dataset Recommendations**: AI-powered suggestions based on analysis needs
- **Quality Assessment**: Reliability ratings and methodology guidance
- **Relationship Mapping**: Understand how datasets relate to each other
- **Pitfall Prevention**: Avoid common Census data mistakes

### 🚀 **Performance & Reliability**
- **Caching**: Minimizes network requests with intelligent caching
- **Fallback Mechanisms**: SSL bypass and alternative data sources
- **Error Handling**: Graceful degradation with helpful error messages
- **Validation**: Comprehensive parameter validation

## Installation

```bash
# Install with geographic dependencies
pip install siege-utilities[geo]

# Or install all dependencies
pip install siege-utilities[all]
```

## Quick Start

### Basic Usage

```python
from siege_utilities.geo import CensusDirectoryDiscovery, CensusDataSource

# Initialize discovery system
discovery = CensusDirectoryDiscovery()

# Find available years
years = discovery.get_available_years()
print(f"Available years: {years}")

# Find available boundary types
boundaries = discovery.get_available_boundary_types()
print(f"Available boundaries: {boundaries}")

# Initialize data source
source = CensusDataSource()

# Get state information
state_info = source.get_comprehensive_state_info("CA")
print(f"California FIPS: {state_info['fips']}")
```

### Intelligent Dataset Selection

```python
from siege_utilities.geo import select_census_datasets

# Get recommendations for demographic analysis
recommendations = select_census_datasets(
    analysis_type="demographics",
    geography_level="tract",
    variables=["population", "income", "education"]
)

print(f"Primary dataset: {recommendations['primary_recommendation']['dataset']}")
print(f"Reliability: {recommendations['primary_recommendation']['reliability']}")
print(f"Methodology: {recommendations['primary_recommendation']['methodology_notes']}")
```

## Core Classes

### CensusDirectoryDiscovery

Discovers available Census data by parsing the TIGER/Line directory structure.

```python
discovery = CensusDirectoryDiscovery()

# Get available years (e.g., [2020, 2019, 2018, ...])
years = discovery.get_available_years()

# Get available boundary types
boundaries = discovery.get_available_boundary_types()

# Check if specific year/boundary combination exists
exists = discovery.check_data_availability(2020, "tract")
```

### CensusDataSource

Provides access to Census data with comprehensive state information.

```python
source = CensusDataSource()

# Get state by FIPS code
state = source.get_state_by_fips("06")  # California

# Get state by abbreviation
state = source.get_state_by_abbreviation("CA")

# Get state by name
state = source.get_state_by_name("California")

# Get comprehensive state information
info = source.get_comprehensive_state_info("CA")
# Returns: {'name': 'California', 'fips': '06', 'abbreviation': 'CA'}
```

## State Information System

### Available Methods

- `get_state_fips()` - Get FIPS code for a state
- `get_state_name()` - Get full state name
- `get_state_abbreviation()` - Get two-letter abbreviation
- `get_comprehensive_state_info()` - Get all state information
- `get_state_by_fips()` - Lookup state by FIPS code
- `get_state_by_abbreviation()` - Lookup state by abbreviation
- `get_state_by_name()` - Lookup state by name

### Example Usage

```python
source = CensusDataSource()

# Get all available state information
all_states = source.get_available_state_fips()

# Lookup specific state
ca_info = source.get_comprehensive_state_info("CA")
ny_info = source.get_comprehensive_state_info("NY")

print(f"CA: {ca_info['name']} (FIPS: {ca_info['fips']})")
print(f"NY: {ny_info['name']} (FIPS: {ny_info['fips']})")
```

## Data Discovery

### Year Discovery

```python
discovery = CensusDirectoryDiscovery()

# Get all available years
years = discovery.get_available_years()
print(f"Available years: {years}")

# Check specific year availability
if 2020 in years:
    print("2020 data is available")
```

### Boundary Type Discovery

```python
# Get available boundary types
boundaries = discovery.get_available_boundary_types()
print(f"Available boundaries: {boundaries}")

# Common boundary types:
# - 'state' - State boundaries
# - 'county' - County boundaries  
# - 'tract' - Census tracts
# - 'block' - Census blocks
# - 'cd' - Congressional districts
# - 'zcta' - ZIP Code Tabulation Areas
```

## Error Handling

### Network Issues

```python
try:
    years = discovery.get_available_years()
except requests.exceptions.SSLError:
    # SSL certificate issues - system will automatically retry with verify=False
    print("SSL issue detected, retrying with fallback...")
    years = discovery.get_available_years()
except requests.exceptions.RequestException as e:
    print(f"Network error: {e}")
```

### Parameter Validation

```python
try:
    source.get_comprehensive_state_info("INVALID")
except ValueError as e:
    print(f"Validation error: {e}")
```

## Performance Optimization

### Caching

The system automatically caches discovery results to minimize network requests:

```python
# First call - makes network request
years = discovery.get_available_years()

# Subsequent calls - uses cached results
years2 = discovery.get_available_years()  # No network request
```

### Batch Operations

```python
# Get multiple states efficiently
states = ["CA", "NY", "TX", "FL"]
state_info = {}

for state in states:
    state_info[state] = source.get_comprehensive_state_info(state)
```

## Integration Examples

### With Pandas

```python
import pandas as pd
from siege_utilities.geo import CensusDataSource

source = CensusDataSource()

# Create state lookup DataFrame
states = ["CA", "NY", "TX", "FL", "IL"]
state_data = []

for state in states:
    info = source.get_comprehensive_state_info(state)
    state_data.append(info)

df = pd.DataFrame(state_data)
print(df)
```

### With Geopandas

```python
import geopandas as gpd
from siege_utilities.geo import CensusDataSource

source = CensusDataSource()

# Get state boundaries
ca_fips = source.get_state_fips("CA")
# Use with your preferred Census data download method
```

## Troubleshooting

### Common Issues

1. **SSL Certificate Errors**
   - The system automatically retries with SSL verification disabled
   - Check your network configuration if issues persist

2. **Network Timeouts**
   - Increase timeout values in your requests configuration
   - Check firewall and proxy settings

3. **Parameter Validation Errors**
   - Ensure state abbreviations are valid two-letter codes
   - Check that years are within valid ranges

### Debug Mode

```python
import logging
logging.basicConfig(level=logging.DEBUG)

# Now you'll see detailed network and processing information
discovery = CensusDirectoryDiscovery()
years = discovery.get_available_years()
```

## Best Practices

### 1. **Use Caching**
   - Don't recreate discovery objects unnecessarily
   - Reuse instances for multiple operations

### 2. **Handle Errors Gracefully**
   - Always wrap network operations in try-catch blocks
   - Provide fallback behavior for critical operations

### 3. **Validate Inputs**
   - Use the built-in validation methods
   - Check parameter ranges before making requests

### 4. **Monitor Performance**
   - Use the built-in timing information
   - Cache results for repeated operations

## Next Steps

- **[Advanced Census Workflows](Advanced-Census-Workflows)** - Complex analysis pipelines
- **[Census Data Intelligence Guide](Census-Data-Intelligence-Guide)** - Complete user guide
- **[Complete Demographic Analysis Pipeline](Complete-Demographic-Analysis-Pipeline)** - End-to-end example
- **[Real Estate Market Intelligence System](Real-Estate-Market-Intelligence-System)** - Market analysis
- **[Business Intelligence Site Selection](Business-Intelligence-Site-Selection)** - Location optimization

## Support

- **Documentation**: This wiki and our comprehensive guides
- **Issues**: Report bugs and request features on GitHub
- **Examples**: Check our example scripts and test files
