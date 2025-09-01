# Industrial Document Transformer CLI

A command-line interface for processing industrial PDF documents and extracting components, connections, and other engineering documentation elements.

## Installation Options

You have two options to use the Industrial Document Transformer CLI:

### Option 1: Use the Standalone Executable (Recommended)

Download the pre-built executable `indu_doc.exe` and use it directly without any setup:

```bash
# No installation required - just download and run
indu_doc.exe pdfs/sample.pdf -c config.json
```

### Option 2: Clone Repository and Use with UV or any other Python environment

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd indu-doc-transformer
   ```

2. Ensure you have Python 3.13+ installed

3. Install dependencies:
   ```bash
   uv sync
   ```

4. Run using uv:
   ```bash
   uv run python src/cli.py pdfs/sample.pdf -c config.json
   ```

## Quick Start

### 1. Ensure you have a Configuration File

The CLI requires a configuration file to operate. You can use the provided `config.json` or create your own based on the configuration format below.

### 2. Process a PDF Document

**Using the executable:**
```bash
indu_doc.exe pdfs/sample.pdf -c config.json
```

**Using the repository:**
```bash
uv run python src/cli.py pdfs/sample.pdf -c config.json
```

## Command Syntax

The CLI uses a simplified single-command structure:

**Using the executable:**
```bash
indu_doc.exe <pdf_file> -c <config_file> [options]
```

**Using the repository:**
```bash
uv run python src/cli.py <pdf_file> -c <config_file> [options]
```

**Required Arguments:**
- `pdf_file`: Path to the PDF file to process
- `-c, --config`: Path to configuration file (mandatory)

**Options:**
- `--no-stats`: Disable processing statistics display
- `--export <file>`: Export results to JSON file
- `--export-format {json}`: Export format (default: json)
- `-v, --verbose`: Enable verbose logging (equivalent to --log-level DEBUG)
- `--log-level {DEBUG,INFO,WARNING,ERROR,CRITICAL}`: Set logging level (default: INFO)
- `--out-to-std`: Enable logging output to stdout (disabled by default)
- `--log-file <file>`: Write logs to file

## Examples

### Basic Processing
```bash
# Process with default statistics display
indu_doc.exe pdfs/sample.pdf -c config.json

# Process without statistics
indu_doc.exe pdfs/sample.pdf -c config.json --no-stats
```

### Export Results
```bash
# Export to JSON file
indu_doc.exe pdfs/sample.pdf -c config.json --export results.json

# Export with specific format
indu_doc.exe pdfs/sample.pdf -c config.json --export results.json --export-format json
```

### Logging Control
```bash
# Silent processing (no logging output to console)
indu_doc.exe pdfs/sample.pdf -c config.json

# Enable logging to console with warnings only
indu_doc.exe pdfs/sample.pdf -c config.json --out-to-std --log-level WARNING

# Debug mode with verbose output to console
indu_doc.exe pdfs/sample.pdf -c config.json --verbose --out-to-std

# Log to file only (no console output)
indu_doc.exe pdfs/sample.pdf -c config.json --log-file processing.log --log-level DEBUG

# Log to both console and file
indu_doc.exe pdfs/sample.pdf -c config.json --out-to-std --log-file processing.log --log-level INFO
```

### Combined Operations
```bash
# Export results with verbose logging and no stats
indu_doc.exe pdfs/sample.pdf -c config.json --export results.json --verbose --out-to-std --no-stats
```

## Configuration File Format

The configuration file defines the parsing hierarchy and aspects. Example `config.json`:

```json
{
  "System": {
    "Order": "1st",
    "Separator": "+",
    "Aspect": "System Tag"
  },
  "Component": {
    "Order": "2nd",
    "Separator": "-",
    "Aspect": "Component Tag"
  },
  "Function": {
    "Order": "3rd",
    "Separator": "",
    "Aspect": "Function Tag"
  }
}
```

**Configuration Fields:**
- `Order`: Parsing order (1st, 2nd, 3rd, etc.)
- `Separator`: Character that separates this aspect from the next
- `Aspect`: Human-readable description of what this aspect represents

## Output

The CLI provides the following types of output:

### Statistics (default)
```
Processing Statistics:
====================
Xtargets: 4055
Connections: 1793
Attributes: 1231
Links: 1757
Pins: 3598
```

### Export Files
Results can be exported to JSON format containing all extracted data including:
- XTargets with parsed aspects
- Processing statistics
- Connections between components
- Component attributes
- Links and relationships
- Pin assignments

### JSON Export Format
```json
{
  "stats": {
    "num_xtargets": 15,
    "num_connections": 8,
    "num_attributes": 25,
    "num_links": 12,
    "num_pins": 6
  },
  "xtargets": [
    "XTarget string representation...",
    "..."
  ],
  "connections": [
    "Connection string representation...",
    "..."
  ],
  "attributes": [
    "Attribute string representation...",
    "..."
  ],
  "links": [
    "Link string representation...",
    "..."
  ],
  "pins": [
    "Pin string representation...",
    "..."
  ]
}
```

## Logging Levels

**Important**: Logging to stdout is **disabled by default** for clean output. Use `--out-to-std` to enable console logging.

- `DEBUG`: Detailed processing information for debugging
- `INFO`: General processing progress and results (default)
- `WARNING`: Only warnings and errors
- `ERROR`: Only errors and critical issues
- `CRITICAL`: Only critical errors

## Logging Behavior

- **Default**: No logging output to console, only results and progress bar
- **File Logging**: Always available via `--log-file`, regardless of console settings
- **Console Logging**: Must be explicitly enabled with `--out-to-std`
- **Combined**: You can log to both console and file simultaneously

## Performance Tips

- Use `--log-level WARNING` for faster processing when you don't need detailed output
- Large PDFs may take several minutes to process completely
- Use `--no-stats` to disable statistics display if not needed
- The standalone executable typically has faster startup time compared to the repository version