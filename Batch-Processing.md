# Batch File Processing - Efficient Multi-File Operations

## Problem

You have a large number of files that need to be processed, transformed, or analyzed. Processing them one by one would be inefficient and time-consuming.

## Solution

Use Siege Utilities to create efficient batch processing workflows that can handle multiple files simultaneously with proper error handling, logging, and parallel execution.

## Quick Start

```python
import siege_utilities
from pathlib import Path

# Process all files in a directory
input_dir = 'input_files'
output_dir = 'processed_files'

# Create output directory
siege_utilities.ensure_path_exists(output_dir)

# Get all files and process
files = siege_utilities.list_directory(input_dir)
results = [process_single_file(f) for f in files]

print(f"✅ Processed {len(results)} files")
```

## Complete Implementation

### 1. Basic Batch Processing

#### Simple File Processing
```python
import siege_utilities
from pathlib import Path
import time

def process_single_file(file_path):
    """Process a single file with basic operations."""
    try:
        # Get file information
        file_size = siege_utilities.get_file_size(file_path)
        file_exists = siege_utilities.file_exists(file_path)
        
        if not file_exists:
            return {'file': file_path, 'status': 'error', 'message': 'File not found'}
        
        # Process based on file type
        file_extension = Path(file_path).suffix.lower()
        
        if file_extension == '.txt':
            result = process_text_file(file_path)
        elif file_extension == '.csv':
            result = process_csv_file(file_path)
        elif file_extension == '.json':
            result = process_json_file(file_path)
        else:
            result = {'status': 'skipped', 'message': f'Unsupported file type: {file_extension}'}
        
        return {
            'file': file_path,
            'size': file_size,
            'status': 'success',
            'result': result
        }
        
    except Exception as e:
        return {
            'file': file_path,
            'status': 'error',
            'message': str(e)
        }

def process_text_file(file_path):
    """Process a text file."""
    try:
        # Count lines
        line_count = siege_utilities.count_lines(file_path)
        
        # Check if file is empty
        if line_count == 0:
            return {'action': 'empty_file', 'lines': 0}
        
        # Read first few lines for analysis
        with open(file_path, 'r') as f:
            first_lines = [f.readline().strip() for _ in range(min(5, line_count))]
        
        return {
            'action': 'text_analysis',
            'total_lines': line_count,
            'sample_lines': first_lines
        }
        
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

def process_csv_file(file_path):
    """Process a CSV file."""
    try:
        import pandas as pd
        
        # Read CSV
        df = pd.read_csv(file_path)
        
        return {
            'action': 'csv_analysis',
            'rows': len(df),
            'columns': len(df.columns),
            'column_names': list(df.columns),
            'data_types': df.dtypes.to_dict()
        }
        
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

def process_json_file(file_path):
    """Process a JSON file."""
    try:
        import json
        
        with open(file_path, 'r') as f:
            data = json.load(f)
        
        if isinstance(data, dict):
            return {
                'action': 'json_analysis',
                'type': 'object',
                'keys': list(data.keys()),
                'key_count': len(data)
            }
        elif isinstance(data, list):
            return {
                'action': 'json_analysis',
                'type': 'array',
                'length': len(data),
                'sample_items': data[:3] if len(data) > 3 else data
            }
        else:
            return {
                'action': 'json_analysis',
                'type': type(data).__name__,
                'value': str(data)[:100]  # Truncate long values
            }
            
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

# Run basic batch processing
def run_basic_batch_processing(input_directory):
    """Run basic batch processing on all files in a directory."""
    
    print(f"🚀 Starting basic batch processing for {input_directory}")
    
    # Get all files
    files = siege_utilities.list_directory(input_directory)
    
    if not files:
        print("⚠️ No files found in input directory")
        return []
    
    print(f"📁 Found {len(files)} files to process")
    
    # Process each file
    results = []
    for i, file_path in enumerate(files, 1):
        print(f"📄 Processing {i}/{len(files)}: {Path(file_path).name}")
        
        result = process_single_file(file_path)
        results.append(result)
        
        # Show progress
        if result['status'] == 'success':
            print(f"  ✅ Success: {result['result'].get('action', 'processed')}")
        else:
            print(f"  ❌ Error: {result['message']}")
    
    # Summary
    successful = sum(1 for r in results if r['status'] == 'success')
    errors = sum(1 for r in results if r['status'] == 'error')
    skipped = sum(1 for r in results if r['status'] == 'skipped')
    
    print(f"\n📊 Batch Processing Summary:")
    print(f"  Total files: {len(files)}")
    print(f"  Successful: {successful}")
    print(f"  Errors: {errors}")
    print(f"  Skipped: {skipped}")
    
    return results
```

### 2. Advanced Batch Processing with Parallel Execution

#### Parallel File Processing
```python
import concurrent.futures
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import os

def process_file_parallel(file_path, output_dir, max_workers=None):
    """Process a single file with output to specified directory."""
    try:
        file_name = Path(file_path).name
        output_path = Path(output_dir) / f"processed_{file_name}"
        
        # Process based on file type
        file_extension = Path(file_path).suffix.lower()
        
        if file_extension == '.txt':
            result = process_text_file_advanced(file_path, output_path)
        elif file_extension == '.csv':
            result = process_csv_file_advanced(file_path, output_path)
        elif file_extension == '.json':
            result = process_json_file_advanced(file_path, output_path)
        else:
            # Copy unsupported files as-is
            siege_utilities.copy_file(file_path, output_path)
            result = {'action': 'copied', 'message': 'Unsupported file type - copied as-is'}
        
        return {
            'file': file_path,
            'output': str(output_path),
            'status': 'success',
            'result': result
        }
        
    except Exception as e:
        return {
            'file': file_path,
            'status': 'error',
            'message': str(e)
        }

def process_text_file_advanced(input_path, output_path):
    """Process text file with advanced features."""
    try:
        # Read file content
        with open(input_path, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # Apply transformations
        processed_content = content.upper()  # Example: convert to uppercase
        
        # Write processed content
        with open(output_path, 'w', encoding='utf-8') as f:
            f.write(processed_content)
        
        return {
            'action': 'text_processed',
            'original_size': len(content),
            'processed_size': len(processed_content),
            'transformations': ['uppercase']
        }
        
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

def process_csv_file_advanced(input_path, output_path):
    """Process CSV file with advanced features."""
    try:
        import pandas as pd
        
        # Read CSV
        df = pd.read_csv(input_path)
        
        # Apply transformations
        # Example: Add processing timestamp
        df['processed_at'] = pd.Timestamp.now()
        
        # Example: Clean column names
        df.columns = df.columns.str.lower().str.replace(' ', '_')
        
        # Save processed CSV
        df.to_csv(output_path, index=False)
        
        return {
            'action': 'csv_processed',
            'original_rows': len(df),
            'original_columns': len(df.columns),
            'transformations': ['timestamp_added', 'columns_cleaned']
        }
        
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

def process_json_file_advanced(input_path, output_path):
    """Process JSON file with advanced features."""
    try:
        import json
        
        with open(input_path, 'r') as f:
            data = json.load(f)
        
        # Apply transformations
        # Example: Add metadata
        if isinstance(data, dict):
            data['_metadata'] = {
                'processed_at': str(pd.Timestamp.now()),
                'original_file': str(input_path),
                'transformation': 'metadata_added'
            }
        
        # Save processed JSON
        with open(output_path, 'w') as f:
            json.dump(data, f, indent=2)
        
        return {
            'action': 'json_processed',
            'original_type': type(data).__name__,
            'transformations': ['metadata_added']
        }
        
    except Exception as e:
        return {'action': 'error', 'message': str(e)}

def run_parallel_batch_processing(input_directory, output_directory, max_workers=None):
    """Run batch processing with parallel execution."""
    
    print(f"🚀 Starting parallel batch processing")
    print(f"📁 Input: {input_directory}")
    print(f"📁 Output: {output_directory}")
    
    # Ensure output directory exists
    siege_utilities.ensure_path_exists(output_directory)
    
    # Get all files
    files = siege_utilities.list_directory(input_directory)
    
    if not files:
        print("⚠️ No files found in input directory")
        return []
    
    print(f"📄 Found {len(files)} files to process")
    
    # Determine optimal number of workers
    if max_workers is None:
        max_workers = min(os.cpu_count() or 1, len(files))
    
    print(f"⚡ Using {max_workers} parallel workers")
    
    # Process files in parallel
    results = []
    start_time = time.time()
    
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        # Submit all tasks
        future_to_file = {
            executor.submit(process_file_parallel, file_path, output_directory): file_path
            for file_path in files
        }
        
        # Process completed tasks
        for i, future in enumerate(concurrent.futures.as_completed(future_to_file), 1):
            file_path = future_to_file[future]
            try:
                result = future.result()
                results.append(result)
                
                # Show progress
                print(f"📄 {i}/{len(files)}: {Path(file_path).name}")
                if result['status'] == 'success':
                    print(f"  ✅ Success: {result['result'].get('action', 'processed')}")
                else:
                    print(f"  ❌ Error: {result['message']}")
                    
            except Exception as e:
                error_result = {
                    'file': file_path,
                    'status': 'error',
                    'message': str(e)
                }
                results.append(error_result)
                print(f"  ❌ Exception: {e}")
    
    # Summary
    elapsed_time = time.time() - start_time
    successful = sum(1 for r in results if r['status'] == 'success')
    errors = sum(1 for r in results if r['status'] == 'error')
    
    print(f"\n📊 Parallel Batch Processing Summary:")
    print(f"  Total files: {len(files)}")
    print(f"  Successful: {successful}")
    print(f"  Errors: {errors}")
    print(f"  Time elapsed: {elapsed_time:.2f} seconds")
    print(f"  Average time per file: {elapsed_time/len(files):.2f} seconds")
    
    return results
```

### 3. File Type-Specific Processing

#### Image Processing Batch
```python
from PIL import Image
import os

def process_image_batch(input_directory, output_directory, transformations=None):
    """Process a batch of images with specified transformations."""
    
    if transformations is None:
        transformations = ['resize', 'convert_format']
    
    # Get image files
    image_extensions = {'.jpg', '.jpeg', '.png', '.bmp', '.tiff', '.webp'}
    files = siege_utilities.list_directory(input_directory)
    image_files = [f for f in files if Path(f).suffix.lower() in image_extensions]
    
    print(f"🖼️ Processing {len(image_files)} images")
    
    results = []
    for image_file in image_files:
        try:
            result = process_single_image(image_file, output_directory, transformations)
            results.append(result)
        except Exception as e:
            results.append({
                'file': image_file,
                'status': 'error',
                'message': str(e)
            })
    
    return results

def process_single_image(input_path, output_directory, transformations):
    """Process a single image with specified transformations."""
    
    # Open image
    with Image.open(input_path) as img:
        original_size = img.size
        original_format = img.format
        
        # Apply transformations
        if 'resize' in transformations:
            # Resize to max 800x800 while maintaining aspect ratio
            img.thumbnail((800, 800), Image.Resampling.LANCZOS)
        
        if 'convert_format' in transformations:
            # Convert to JPEG for web
            output_format = 'JPEG'
            output_path = Path(output_directory) / f"{Path(input_path).stem}.jpg"
        else:
            output_format = original_format
            output_path = Path(output_directory) / Path(input_path).name
        
        # Save processed image
        img.save(output_path, output_format, quality=85)
        
        return {
            'file': input_path,
            'output': str(output_path),
            'status': 'success',
            'original_size': original_size,
            'processed_size': img.size,
            'format': output_format,
            'transformations': transformations
        }
```

### 4. Progress Tracking and Error Handling

#### Progress Bar Implementation
```python
from tqdm import tqdm
import time

def run_batch_with_progress(input_directory, output_directory, process_func):
    """Run batch processing with progress bar."""
    
    files = siege_utilities.list_directory(input_directory)
    
    if not files:
        print("⚠️ No files found")
        return []
    
    results = []
    
    # Create progress bar
    with tqdm(total=len(files), desc="Processing files", unit="file") as pbar:
        for file_path in files:
            try:
                # Process file
                result = process_func(file_path, output_directory)
                results.append(result)
                
                # Update progress
                if result['status'] == 'success':
                    pbar.set_postfix(status="✅", file=Path(file_path).name)
                else:
                    pbar.set_postfix(status="❌", file=Path(file_path).name)
                
            except Exception as e:
                results.append({
                    'file': file_path,
                    'status': 'error',
                    'message': str(e)
                })
                pbar.set_postfix(status="💥", file=Path(file_path).name)
            
            pbar.update(1)
    
    return results
```

### 5. Complete Pipeline Example

#### End-to-End Batch Processing
```python
def run_complete_batch_pipeline():
    """Run a complete batch processing pipeline."""
    
    # Configuration
    config = {
        'input_directory': 'raw_data',
        'output_directory': 'processed_data',
        'temp_directory': 'temp_processing',
        'log_file': 'batch_processing.log',
        'max_workers': 4,
        'file_types': {
            'text': ['.txt', '.md', '.log'],
            'data': ['.csv', '.json', '.xml'],
            'images': ['.jpg', '.png', '.bmp']
        }
    }
    
    print("🚀 Starting Complete Batch Processing Pipeline")
    print("=" * 60)
    
    try:
        # Step 1: Setup directories
        print("📁 Setting up directories...")
        for directory in [config['output_directory'], config['temp_directory']]:
            siege_utilities.ensure_path_exists(directory)
        
        # Step 2: Process by file type
        all_results = {}
        
        for file_type, extensions in config['file_types'].items():
            print(f"\n🔧 Processing {file_type} files...")
            
            # Get files of this type
            all_files = siege_utilities.list_directory(config['input_directory'])
            type_files = [f for f in all_files if Path(f).suffix.lower() in extensions]
            
            if type_files:
                print(f"  Found {len(type_files)} {file_type} files")
                
                # Process based on type
                if file_type == 'text':
                    results = run_basic_batch_processing(config['input_directory'])
                elif file_type == 'data':
                    results = run_parallel_batch_processing(
                        config['input_directory'], 
                        config['output_directory'],
                        config['max_workers']
                    )
                elif file_type == 'images':
                    results = process_image_batch(
                        config['input_directory'],
                        config['output_directory']
                    )
                
                all_results[file_type] = results
            else:
                print(f"  No {file_type} files found")
                all_results[file_type] = []
        
        # Step 3: Generate summary report
        print("\n📊 Pipeline Summary Report")
        print("=" * 40)
        
        total_files = sum(len(results) for results in all_results.values())
        total_successful = sum(
            sum(1 for r in results if r['status'] == 'success')
            for results in all_results.values()
        )
        total_errors = sum(
            sum(1 for r in results if r['status'] == 'error')
            for results in all_results.values()
        )
        
        print(f"Total files processed: {total_files}")
        print(f"Successful: {total_successful}")
        print(f"Errors: {total_errors}")
        print(f"Success rate: {(total_successful/total_files)*100:.1f}%")
        
        # Step 4: Cleanup
        print("\n🧹 Cleaning up temporary files...")
        if siege_utilities.file_exists(config['temp_directory']):
            siege_utilities.remove_tree(config['temp_directory'])
        
        print("✅ Batch processing pipeline completed successfully!")
        return all_results
        
    except Exception as e:
        print(f"❌ Pipeline failed: {e}")
        return None

# Run the complete pipeline
if __name__ == "__main__":
    results = run_complete_batch_pipeline()
```

## Expected Output

```
🚀 Starting Complete Batch Processing Pipeline
============================================================
📁 Setting up directories...

🔧 Processing text files...
  Found 15 text files
📄 Processing 1/15: log_20240813.txt
  ✅ Success: text_analysis
📄 Processing 2/15: error_report.txt
  ✅ Success: text_analysis
...

🔧 Processing data files...
  Found 8 data files
📄 1/8: sales_data.csv
  ✅ Success: csv_processed
📄 2/8: user_analytics.json
  ✅ Success: json_processed
...

🔧 Processing images...
  Found 23 images
🖼️ Processing 23 images

📊 Pipeline Summary Report
========================================
Total files processed: 46
Successful: 44
Errors: 2
Success rate: 95.7%

🧹 Cleaning up temporary files...
✅ Batch processing pipeline completed successfully!
```

## Configuration Options

### Batch Processing Configuration
```yaml
batch_processing:
  input_directory: "raw_data"
  output_directory: "processed_data"
  temp_directory: "temp_processing"
  max_workers: 4
  file_types:
    text: [".txt", ".md", ".log"]
    data: [".csv", ".json", ".xml"]
    images: [".jpg", ".png", ".bmp"]
  transformations:
    text: ["uppercase", "line_count"]
    csv: ["timestamp", "clean_columns"]
    json: ["metadata", "format"]
  error_handling:
    continue_on_error: true
    log_errors: true
    retry_failed: false
```

### Performance Configuration
```python
performance_config = {
    'max_workers': min(os.cpu_count() or 1, 8),  # Max 8 workers
    'chunk_size': 100,  # Process files in chunks
    'memory_limit': '2GB',  # Memory limit for large files
    'timeout': 300,  # 5 minute timeout per file
    'retry_attempts': 3
}
```

## Troubleshooting

### Common Issues

1. **Memory Issues**
   - Process files in smaller chunks
   - Use streaming for large files
   - Implement memory monitoring

2. **File Permission Errors**
   - Check read/write permissions
   - Ensure output directory exists
   - Handle locked files gracefully

3. **Performance Issues**
   - Adjust number of workers
   - Use appropriate file processing methods
   - Implement caching where possible

### Error Handling Best Practices
```python
def robust_file_processing(file_path, output_path):
    """Robust file processing with comprehensive error handling."""
    
    try:
        # Check file accessibility
        if not siege_utilities.file_exists(file_path):
            raise FileNotFoundError(f"File not found: {file_path}")
        
        # Check file size
        file_size = siege_utilities.get_file_size(file_path)
        if file_size > 100 * 1024 * 1024:  # 100MB limit
            raise ValueError(f"File too large: {file_size} bytes")
        
        # Process file
        result = process_file(file_path, output_path)
        
        # Verify output
        if not siege_utilities.file_exists(output_path):
            raise RuntimeError("Output file not created")
        
        return result
        
    except FileNotFoundError as e:
        siege_utilities.log_error(f"File not found: {e}")
        return {'status': 'error', 'type': 'file_not_found', 'message': str(e)}
        
    except PermissionError as e:
        siege_utilities.log_error(f"Permission denied: {e}")
        return {'status': 'error', 'type': 'permission_denied', 'message': str(e)}
        
    except Exception as e:
        siege_utilities.log_error(f"Unexpected error: {e}")
        return {'status': 'error', 'type': 'unexpected', 'message': str(e)}
```

## Next Steps

After mastering batch processing:

- **Performance Optimization**: Implement caching and streaming
- **Monitoring**: Add real-time progress tracking
- **Scheduling**: Set up automated batch processing
- **Integration**: Connect with other data pipelines

## Related Recipes

- **[Basic Setup](Basic-Setup)** - Configure Siege Utilities for batch processing
- **[File Operations](File-Operations)** - Master individual file operations
- **[Comprehensive Reporting](Comprehensive-Reporting)** - Generate processing reports
- **[Analytics Integration](Analytics-Integration)** - Process analytics data in batches
