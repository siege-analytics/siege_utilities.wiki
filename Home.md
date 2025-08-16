# Siege Utilities Wiki

## Welcome to Siege Utilities

Siege Utilities is a comprehensive Python utilities package providing **1147+ functions** across **25 modules** for data engineering, analytics, and distributed computing workflows. Our recent comprehensive modernization has transformed this into a **modern, type-safe, and thoroughly tested** codebase.

## 🧠 **NEW: Census Data Intelligence System**

Our revolutionary new system makes complex Census data human-comprehensible! 

### **Key Benefits**
- **Intelligent Dataset Selection** - Automatically recommends the best Census datasets for your analysis
- **Relationship Mapping** - Maps relationships between different Census surveys (Decennial, ACS 1/3/5-year, Population Estimates)
- **Quality Guidance** - Provides methodology notes, best practices, and reliability ratings
- **Pitfall Prevention** - Helps avoid common Census data mistakes and ensures correct tabulation

### **Quick Start Example**
```python
from siege_utilities.geo import select_census_datasets

# Get recommendations for demographic analysis at tract level
recommendations = select_census_datasets(
    analysis_type="demographics",
    geography_level="tract",
    variables=["population", "income", "education"]
)

print(f"Use {recommendations['primary_recommendation']['dataset']}")
print(f"Reliability: {recommendations['primary_recommendation']['reliability']}")
```

## What's New in 2024

### 🚀 **Census Data Intelligence System**
- **Smart Dataset Selection**: AI-powered recommendations based on analysis type and geography
- **Comprehensive Relationship Mapping**: Understand how Census datasets relate to each other
- **Quality Assurance**: Built-in guidance for methodology and best practices
- **Market Intelligence**: Real estate and business location optimization tools

### Comprehensive Code Modernization
- **Modern Python Patterns**: Full type hints, dataclasses, pathlib, modern exception handling
- **Enhanced Architecture**: Eliminated global state, proper class-based management
- **Improved Error Handling**: Consistent error handling patterns throughout
- **Better Testing**: 158 comprehensive tests with 100% pass rate
- **Code Quality**: Clean function names, consistent return types, comprehensive documentation

### Advanced Geographic & Reporting System
- **Bivariate Choropleth Maps**: Two-variable geographic visualization
- **Comprehensive Reporting**: PDF and PowerPoint generation with client branding
- **Advanced Mapping**: Multiple map types and classification methods
- **Spatial Data Integration**: Census, government, and OpenStreetMap data sources

### Enhanced Client Management
- **Professional Branding**: Client-specific colors, fonts, and logos
- **Contact Management**: Comprehensive client profile management
- **Connection Profiles**: Database and service connection management
- **Branding Integration**: Automatic application to reports and presentations

## Current Status

**Tests**: 158/158 Passing ✅  
**Execution Time**: 33 seconds  
**Coverage**: Comprehensive across all modules  
**NEW**: Census Data Intelligence System ✅

## Examples & Recipes

### Examples
- **[Client Management](Examples/Client-Management)** - Profile creation and branding

### Recipes
- **[Analytics Integration](Analytics-Integration)** - Multi-platform data collection
- **[Architecture Analysis](Architecture-Analysis)** - Package structure and analysis tools
- **[Basic Setup](Basic-Setup)** - Installation and configuration
- **[Batch Processing](Batch-Processing)** - Efficient multi-file operations
- **[Bivariate Choropleth Maps](Bivariate-Choropleth-Maps)** - Two-variable geographic visualization
- **[Comprehensive Reporting](Comprehensive-Reporting)** - PDF & PowerPoint generation
- **[Spark Processing](Spark-Processing)** - Distributed computing with 500+ functions

### 🧠 **NEW: Census Data Intelligence Recipes**
- **[Enhanced Census Utilities](Enhanced-Census-Utilities)** - Dynamic discovery and intelligent data access
- **[Advanced Census Workflows](Advanced-Census-Workflows)** - End-to-end Census data analysis pipelines
- **[Census Data Intelligence Guide](Census-Data-Intelligence-Guide)** - Complete guide to Census data selection
- **[Complete Demographic Analysis Pipeline](Demographic-Analysis-Pipeline)** - Full demographic analysis workflow
- **[Real Estate Market Intelligence System](Real-Estate-Market-Intelligence-System)** - Market analysis and investment insights
- **[Business Intelligence Site Selection](Business-Intelligence-Site-Selection)** - Location optimization for businesses

### 🏗️ **NEW: Architecture & Design Documentation**
- **[System Architecture Overview](Architecture/System-Architecture-Overview)** - High-level system design and data flow
- **[Code Decisions and Design Patterns](Architecture/Code-Decisions-and-Design-Patterns)** - OOP vs functional choices and patterns
- **[System Interrelationships](Architecture/System-Interrelationships)** - Component interactions and dependencies

## Key Features

- **Auto-Discovery**: Automatically finds and imports all functions from new modules
- **Mutual Availability**: All 500+ functions accessible from any module without imports
- **Universal Logging**: Comprehensive logging system available everywhere
- **Graceful Dependencies**: Optional features (PySpark, geospatial) fail gracefully
- **Built-in Diagnostics**: Monitor package health and function availability
- **Zero Configuration**: Just `import siege_utilities` and everything works
- **Client Management**: Comprehensive client profile management with contact info and design artifacts
- **🧠 NEW: Census Intelligence**: Automatic dataset selection and relationship mapping

## Library Architecture

### Core Modules (156 functions)
- **Logging**: Advanced logging with file rotation and multiple handlers
- **String Utilities**: Text processing and manipulation functions

### File Operations (234 functions)
- **File Management**: Create, copy, move, delete, and analyze files
- **Path Operations**: Path manipulation and validation
- **Remote Operations**: Download, upload, and remote file management
- **Shell Integration**: Command execution and process management

### Distributed Computing (89 functions)
- **Spark Utilities**: 500+ enhanced PySpark functions
- **HDFS Operations**: Hadoop Distributed File System management
- **Cluster Management**: Distributed computing coordination

### Geographic & Spatial (67 functions)
- **Geocoding**: Address to coordinate conversion
- **Spatial Data**: Census, government, and OpenStreetMap integration
- **Data Transformation**: Format conversion and database integration
- **🧠 NEW: Census Intelligence**: Dataset mapping, selection, and relationship analysis

### Analytics & Reporting (45 functions)
- **Google Analytics**: Data collection and analysis
- **Facebook Business**: Marketing API integration
- **Report Generation**: PDF and PowerPoint creation
- **Chart Generation**: Data visualization and charts
- **🧠 NEW: Snowflake & Data.world**: Cloud data warehouse and data catalog integration

### Configuration & Management (23 functions)
- **Client Profiles**: Contact information and branding
- **Connection Profiles**: Database and service connections
- **User Configuration**: Personal preferences and API keys

## Getting Started

1. **[Basic Setup](Basic-Setup)** - Install and configure Siege Utilities
2. **[Getting Started Guide](Getting-Started)** - Learn basic usage patterns
3. **[Testing Guide](Testing-Guide)** - Verify your installation
4. **[Client Management](Examples/Client-Management)** - Set up your first client profile
5. **🧠 [Census Data Intelligence Guide](Census-Data-Intelligence-Guide)** - Master Census data analysis

## Contributing

We welcome contributions! Please see our contributing guidelines and code of conduct.

## Support

- **Documentation**: This wiki and our comprehensive guides
- **Issues**: Report bugs and request features on GitHub
- **Community**: Join our discussions and share your use cases

## License

Siege Utilities is licensed under the MIT License - see the LICENSE file for details.
