# Architecture Analysis - Package Structure and Diagram Generation

## Problem

You need to understand the structure of the Siege Utilities package, analyze its components, and generate visual representations of the architecture for documentation or development purposes.

## Solution

Use the built-in architecture analysis tools to dynamically generate package structure diagrams and analyze the codebase structure in multiple formats.

## Quick Start

```python
import siege_utilities

# Analyze the package structure
structure = siege_utilities.analyze_package_structure()

print(f"✅ Package: {structure['package_name']}")
print(f"✅ Total Functions: {structure['total_functions']}")
print(f"✅ Total Classes: {structure['total_classes']}")
```

## Complete Implementation

### 1. Basic Package Analysis

#### Get Package Overview
```python
import siege_utilities
from pprint import pprint

# Get basic package information
package_info = siege_utilities.analyze_package_structure()

print("📦 Package Structure Analysis")
print("=" * 50)
print(f"Package Name: {package_info['package_name']}")
print(f"Total Modules: {package_info['total_modules']}")
print(f"Total Functions: {package_info['total_functions']}")
print(f"Total Classes: {package_info['total_classes']}")
print(f"Total Lines of Code: {package_info['total_lines']}")

# Display module breakdown
print("\n📚 Module Breakdown:")
for module, info in package_info['modules'].items():
    print(f"  {module}: {info['functions']} functions, {info['classes']} classes")
```

#### Analyze Specific Modules
```python
# Analyze core module
core_analysis = siege_utilities.analyze_module('core')
print(f"\n🔧 Core Module Analysis:")
print(f"  Functions: {core_analysis['functions']}")
print(f"  Classes: {core_analysis['classes']}")
print(f"  Lines: {core_analysis['lines']}")

# Analyze file operations module
files_analysis = siege_utilities.analyze_module('files')
print(f"\n📁 Files Module Analysis:")
print(f"  Functions: {files_analysis['functions']}")
print(f"  Classes: {files_analysis['classes']}")
print(f"  Lines: {files_analysis['lines']}")
```

### 2. Text-Based Diagram Generation

#### Generate ASCII Diagram
```python
def generate_text_diagram():
    """Generate a text-based package structure diagram."""
    
    # Get package structure
    structure = siege_utilities.analyze_package_structure()
    
    print("🏗️ Siege Utilities Package Architecture")
    print("=" * 50)
    
    for module_name, module_info in structure['modules'].items():
        print(f"\n{module_name}/")
        
        # Show functions
        if module_info['functions'] > 0:
            print(f"  ├── functions/ ({module_info['functions']} functions)")
            
            # Get function names for this module
            functions = siege_utilities.get_module_functions(module_name)
            for func in functions[:5]:  # Show first 5 functions
                print(f"  │   ├── {func}")
            if len(functions) > 5:
                print(f"  │   └── ... and {len(functions) - 5} more")
        
        # Show classes
        if module_info['classes'] > 0:
            print(f"  ├── classes/ ({module_info['classes']} classes)")
            
            # Get class names for this module
            classes = siege_utilities.get_module_classes(module_name)
            for cls in classes[:3]:  # Show first 3 classes
                print(f"  │   ├── {cls}")
            if len(classes) > 3:
                print(f"  │   └── ... and {len(classes) - 3} more")
        
        # Show dependencies
        dependencies = siege_utilities.get_module_dependencies(module_name)
        if dependencies:
            print(f"  └── dependencies: {', '.join(dependencies)}")

# Generate the diagram
generate_text_diagram()
```

#### Generate Markdown Diagram
```python
def generate_markdown_diagram():
    """Generate a markdown-based package structure diagram."""
    
    structure = siege_utilities.analyze_package_structure()
    
    markdown = []
    markdown.append("# Siege Utilities Package Architecture")
    markdown.append("")
    markdown.append("## Package Overview")
    markdown.append("")
    markdown.append(f"- **Package Name**: {structure['package_name']}")
    markdown.append(f"- **Total Modules**: {structure['total_modules']}")
    markdown.append(f"- **Total Functions**: {structure['total_functions']}")
    markdown.append(f"- **Total Classes**: {structure['total_classes']}")
    markdown.append(f"- **Total Lines**: {structure['total_lines']}")
    markdown.append("")
    
    markdown.append("## Module Structure")
    markdown.append("")
    
    for module_name, module_info in structure['modules'].items():
        markdown.append(f"### {module_name}/")
        markdown.append("")
        
        if module_info['functions'] > 0:
            markdown.append(f"**Functions**: {module_info['functions']}")
            markdown.append("")
            
            functions = siege_utilities.get_module_functions(module_name)
            for func in functions[:10]:  # Show first 10 functions
                markdown.append(f"- `{func}`")
            if len(functions) > 10:
                markdown.append(f"- ... and {len(functions) - 10} more")
            markdown.append("")
        
        if module_info['classes'] > 0:
            markdown.append(f"**Classes**: {module_info['classes']}")
            markdown.append("")
            
            classes = siege_utilities.get_module_classes(module_name)
            for cls in classes:
                markdown.append(f"- `{cls}`")
            markdown.append("")
    
    return "\n".join(markdown)

# Generate and save markdown diagram
markdown_content = generate_markdown_diagram()
with open('package_architecture.md', 'w') as f:
    f.write(markdown_content)

print("✅ Markdown diagram saved to package_architecture.md")
```

### 3. Advanced Analysis Features

#### Function Complexity Analysis
```python
def analyze_function_complexity():
    """Analyze function complexity across the package."""
    
    structure = siege_utilities.analyze_package_structure()
    complexity_data = {}
    
    for module_name in structure['modules']:
        functions = siege_utilities.get_module_functions(module_name)
        module_complexity = []
        
        for func_name in functions:
            try:
                # Get function source code
                func_source = siege_utilities.get_function_source(module_name, func_name)
                
                # Analyze complexity metrics
                lines = len(func_source.split('\n'))
                complexity = siege_utilities.calculate_complexity(func_source)
                
                module_complexity.append({
                    'function': func_name,
                    'lines': lines,
                    'complexity': complexity
                })
                
            except Exception as e:
                print(f"⚠️ Could not analyze {func_name}: {e}")
        
        complexity_data[module_name] = module_complexity
    
    return complexity_data

# Run complexity analysis
complexity_results = analyze_function_complexity()

print("🔍 Function Complexity Analysis")
print("=" * 40)
for module, functions in complexity_results.items():
    if functions:
        avg_lines = sum(f['lines'] for f in functions) / len(functions)
        avg_complexity = sum(f['complexity'] for f in functions) / len(functions)
        
        print(f"\n{module}:")
        print(f"  Average lines: {avg_lines:.1f}")
        print(f"  Average complexity: {avg_complexity:.1f}")
        
        # Show most complex functions
        complex_functions = sorted(functions, key=lambda x: x['complexity'], reverse=True)[:3]
        print(f"  Most complex functions:")
        for func in complex_functions:
            print(f"    {func['function']}: {func['complexity']} complexity")
```

#### Dependency Analysis
```python
def analyze_package_dependencies():
    """Analyze dependencies between modules."""
    
    structure = siege_utilities.analyze_package_structure()
    dependency_graph = {}
    
    for module_name in structure['modules']:
        dependencies = siege_utilities.get_module_dependencies(module_name)
        dependency_graph[module_name] = dependencies
    
    return dependency_graph

def generate_dependency_diagram(dependency_graph):
    """Generate a dependency diagram in DOT format."""
    
    dot_content = ["digraph PackageDependencies {"]
    dot_content.append("  rankdir=TB;")
    dot_content.append("  node [shape=box, style=filled, fillcolor=lightblue];")
    dot_content.append("")
    
    # Add nodes
    for module in dependency_graph:
        dot_content.append(f'  "{module}" [label="{module}"];')
    
    dot_content.append("")
    
    # Add edges
    for module, deps in dependency_graph.items():
        for dep in deps:
            if dep in dependency_graph:  # Only show internal dependencies
                dot_content.append(f'  "{module}" -> "{dep}";')
    
    dot_content.append("}")
    
    return "\n".join(dot_content)

# Generate dependency analysis
deps = analyze_package_dependencies()
dot_diagram = generate_dependency_diagram(deps)

# Save DOT file for Graphviz
with open('package_dependencies.dot', 'w') as f:
    f.write(dot_diagram)

print("✅ Dependency diagram saved to package_dependencies.dot")
print("💡 Use Graphviz to render: dot -Tpng package_dependencies.dot -o deps.png")
```

### 4. Command Line Usage

#### Create Analysis Script
```python
#!/usr/bin/env python3
"""
Command-line package analysis tool for Siege Utilities.
"""

import argparse
import sys
import siege_utilities

def main():
    parser = argparse.ArgumentParser(description='Analyze Siege Utilities package structure')
    parser.add_argument('--format', choices=['text', 'markdown', 'json', 'dot'], 
                       default='text', help='Output format')
    parser.add_argument('--output', help='Output file path')
    parser.add_argument('--module', help='Analyze specific module only')
    parser.add_argument('--detailed', action='store_true', help='Include detailed analysis')
    
    args = parser.parse_args()
    
    try:
        if args.module:
            # Analyze specific module
            module_info = siege_utilities.analyze_module(args.module)
            if args.format == 'json':
                import json
                output = json.dumps(module_info, indent=2)
            else:
                output = f"Module: {args.module}\n"
                output += f"Functions: {module_info['functions']}\n"
                output += f"Classes: {module_info['classes']}\n"
                output += f"Lines: {module_info['lines']}\n"
        else:
            # Analyze entire package
            package_info = siege_utilities.analyze_package_structure()
            
            if args.format == 'json':
                import json
                output = json.dumps(package_info, indent=2)
            elif args.format == 'markdown':
                output = generate_markdown_diagram()
            elif args.format == 'dot':
                deps = analyze_package_dependencies()
                output = generate_dependency_diagram(deps)
            else:  # text format
                output = generate_text_diagram()
        
        # Output results
        if args.output:
            with open(args.output, 'w') as f:
                f.write(output)
            print(f"✅ Analysis saved to {args.output}")
        else:
            print(output)
            
    except Exception as e:
        print(f"❌ Analysis failed: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == '__main__':
    main()
```

### 5. Integration with Documentation

#### Generate RST Documentation
```python
def generate_rst_documentation():
    """Generate RST documentation for Sphinx."""
    
    structure = siege_utilities.analyze_package_structure()
    
    rst_content = []
    rst_content.append("Package Architecture")
    rst_content.append("==================")
    rst_content.append("")
    rst_content.append("Overview")
    rst_content.append("--------")
    rst_content.append("")
    rst_content.append(f"Siege Utilities is a comprehensive Python package with {structure['total_functions']} functions")
    rst_content.append(f"across {structure['total_modules']} modules.")
    rst_content.append("")
    
    rst_content.append("Module Reference")
    rst_content.append("----------------")
    rst_content.append("")
    
    for module_name, module_info in structure['modules'].items():
        rst_content.append(f".. _module-{module_name}:")
        rst_content.append("")
        rst_content.append(f"{module_name}")
        rst_content.append(f"{'=' * len(module_name)}")
        rst_content.append("")
        rst_content.append(f"**Functions**: {module_info['functions']}")
        rst_content.append(f"**Classes**: {module_info['classes']}")
        rst_content.append(f"**Lines of Code**: {module_info['lines']}")
        rst_content.append("")
        
        if args.detailed:
            # Add detailed function list
            functions = siege_utilities.get_module_functions(module_name)
            if functions:
                rst_content.append("Functions:")
                rst_content.append("")
                for func in functions:
                    rst_content.append(f"- :func:`{func}`")
                rst_content.append("")
    
    return "\n".join(rst_content)

# Generate RST documentation
rst_doc = generate_rst_documentation()
with open('package_architecture.rst', 'w') as f:
    f.write(rst_doc)

print("✅ RST documentation saved to package_architecture.rst")
```

## Expected Output

### Text Diagram
```
🏗️ Siege Utilities Package Architecture
==================================================

core/
  ├── functions/ (156 functions)
  │   ├── init_logger
  │   ├── log_info
  │   ├── log_debug
  │   ├── log_warning
  │   ├── log_error
  │   └── ... and 151 more
  ├── classes/ (3 classes)
  │   ├── LoggingConfig
  │   ├── LoggerManager
  │   └── LoggingHandler
  └── dependencies: logging, pathlib

files/
  ├── functions/ (234 functions)
  │   ├── file_exists
  │   ├── touch_file
  │   ├── copy_file
  │   ├── move_file
  │   ├── get_file_size
  │   └── ... and 229 more
  ├── classes/ (2 classes)
  │   ├── FileManager
  │   └── PathValidator
  └── dependencies: pathlib, shutil, os
```

### JSON Output
```json
{
  "package_name": "siege_utilities",
  "total_modules": 25,
  "total_functions": 1147,
  "total_classes": 89,
  "total_lines": 45678,
  "modules": {
    "core": {
      "functions": 156,
      "classes": 3,
      "lines": 2345
    },
    "files": {
      "functions": 234,
      "classes": 2,
      "lines": 3456
    }
  }
}
```

## Configuration Options

### Analysis Configuration
```yaml
analysis:
  include_private: false
  include_tests: false
  max_function_display: 10
  complexity_threshold: 10
  output_formats:
    - text
    - markdown
    - json
    - dot
    - rst
```

### Output Customization
```python
# Customize analysis output
analysis_config = {
    'include_source': True,
    'include_dependencies': True,
    'include_complexity': True,
    'max_display_items': 20,
    'sort_by': 'name'  # 'name', 'complexity', 'lines'
}
```

## Troubleshooting

### Common Issues

1. **Import Errors**
   - Ensure Siege Utilities is properly installed
   - Check Python path and environment
   - Verify module accessibility

2. **Memory Issues with Large Packages**
   - Use streaming analysis for very large codebases
   - Limit analysis depth
   - Process modules individually

3. **Output Format Issues**
   - Verify file permissions for output
   - Check format compatibility
   - Use appropriate encoding

### Performance Tips

```python
# For large packages, analyze incrementally
def analyze_large_package():
    """Analyze large packages efficiently."""
    
    structure = siege_utilities.analyze_package_structure()
    
    for module_name in structure['modules']:
        print(f"Analyzing {module_name}...")
        
        # Analyze one module at a time
        module_info = siege_utilities.analyze_module(module_name)
        
        # Process results immediately
        process_module_results(module_name, module_info)
        
        # Clear memory if needed
        del module_info
```

## Next Steps

After mastering package analysis:

- **Documentation Generation**: Create comprehensive package docs
- **Dependency Mapping**: Visualize module relationships
- **Code Quality Metrics**: Track complexity and maintainability
- **Architecture Evolution**: Monitor structural changes over time

## Related Recipes

- **[Basic Setup](Basic-Setup)** - Configure Siege Utilities for analysis
- **[Code Modernization](Code-Modernization)** - Understand the modernization process
- **[Testing Guide](Testing-Guide)** - Validate package functionality
- **[Comprehensive Reporting](Comprehensive-Reporting)** - Generate analysis reports
