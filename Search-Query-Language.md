# Search Query Language User Guide

The Search Query Language allows you to search and filter documents or data in the Indu Doc Transformer tool. Use it to find specific items by tags, paths, attributes, and values.

## How It Works

A search query can include:
- An optional **tag** to categorize or label the search (e.g., `+A1`).
- One or more **filters** to specify what you're looking for, starting with `@`.

Filters target a **dotted path** (like `attributes.length`), optionally with **parameters** in parentheses (like `(Length [m])`), and an optional **value** after `=`.

- **Tag**: Starts with special characters (`=`, `+`, `-`, `.`) followed by letters, numbers, or underscores. Tag matching is partial; e.g., `+A1` matches any tag containing `+A1` somewhere inside.
- **Filter**: Begins with `@`, followed by the path, and optionally `=` and a value.
- **Value**: Any text, or enclosed in parentheses for multi-word values. Value matching is partial; e.g., searching for "cable" will match any value containing "cable".

Whitespace is ignored, so queries can span lines.

## Building Queries

### Basic Filters
- `@type=cable`: Find items where `type` equals "cable".
- `@attributes(length [m])=2,47`: Find items with attribute `length [m]` set to "2,47".

### Filters with Paths
- `@links.attributes(Cross-section)=1,5`: Find links with attribute `Cross-section` equal to "1,5".
- `@through_target.attributes(length [m])=1,`: Find through-targets with attribute `length [m]` equal to "1,".

### Combining Filters and Tags
- `+A1 @type=cable @attributes(length [m])=2,47`: Tag the search as "+A1" and apply two filters.

## Examples

Note that all searches use partial matching for tags and values.
Here are working examples you can use or adapt:

- `+A1 @type=cable @attributes(length [m]) = 2,47`  
  Searches for cables with length 2.47 meters, tagged as +A1.

- `+B1.X1 @attributes(Length [m]) = 0,66`  
  Searches for items with length 0.66 meters, tagged as +B1.X1.

- `+B1.X1 @attributes(Type number) =  ÖLFLEX® Servo`  
  Searches for items with type number "ÖLFLEX® Servo", tagged as +B1.X1.

- `+B1.X1 @attributes(Length [m])=0,66 @attributes(Type number)=ÖLFLEX®`  
  Searches for items matching both length 0.66 meters and type "ÖLFLEX®", tagged as +B1.X1.

- `@links.attributes(Cross-section)=1,5`  
  Searches for links with cross-section 1.5.

- `@links(guid)=b3be2f4e`  
  Searches for links with specific GUID.

- `@through_target.attributes(length [m])=1,`  
  Searches for through-targets with length 1 (note the trailing comma).

Use these as templates. Experiment by combining tags and filters to narrow down your searches in the tool.
