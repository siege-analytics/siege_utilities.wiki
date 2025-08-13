# Basic Setup - Getting Started with Siege Utilities

## Problem

You need to install and configure Siege Utilities on your system to start using its powerful utilities for data engineering, analytics, and file operations.

## Solution

Install Siege Utilities using pip and verify the installation with a simple test script. Configure logging and test basic functionality to ensure everything is working correctly.

## Quick Start

```bash
# Install from PyPI
pip install siege-utilities

# Verify installation
python -c "import siege_utilities; print('Installation successful!')"
```

## Complete Implementation

### 1. Installation Methods

#### Option A: Install from PyPI (Recommended)
```bash
# Install the latest stable version
pip install siege-utilities

# Install with specific version
pip install siege-utilities==2.0.0

# Install with extra dependencies
pip install siege-utilities[full]
```

#### Option B: Install from Source
```bash
# Clone the repository
git clone https://github.com/siege-analytics/siege_utilities.git
cd siege_utilities

# Install in development mode
pip install -e .
```

### 2. Verify Installation

```python
import siege_utilities

# Check available functions
print(f"Available functions: {len(dir(siege_utilities))}")

# Test basic functionality
print(f"Package version: {siege_utilities.__version__}")
```

### 3. Basic Configuration

```python
import siege_utilities

# Initialize logging
siege_utilities.log_info("Starting Siege Utilities configuration")

# Test logging functionality
siege_utilities.log_info("Siege Utilities initialized successfully!")
```

## Expected Output

```
Available functions: 1147
Package version: 2.0.0
Siege Utilities initialized successfully!
```

## Next Steps

After successful setup:
- Learn basic usage patterns
- Set up client profiles
- Master file handling
- Run comprehensive tests
