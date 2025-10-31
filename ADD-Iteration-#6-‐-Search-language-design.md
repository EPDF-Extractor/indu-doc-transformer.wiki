### Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Designing and implementing a search engine with a custom query language to enable efficient filtering and retrieval of XTargets and Connections from the internal data structure.

**Primary drivers:**

- UC3.1 - User can search objects by tag
- UC3.2 - User can search objects by aspect
- UC3.3 - User can search objects by attribute name
- UC3.4 - User can search objects by attribute value
- UC3.5 - User can search connections by attribute name
- UC3.6 - User can search connections by attribute value
- QA8 - The system must search specified information in UC3* fast
- CRN2 - Internal Data Representation must support versatile querying

### Step 3 & 4. Choose One or More Elements of the System to Refine and Identify Candidate Design Concepts

#### Elements to refine:

- Searcher module (new component)
- Query Language Parser (new component)
- God (internal data structure) - indexing capabilities

#### Design Analysis:

The search requirements necessitate:

1. **Query Language**: A human-readable syntax to express complex search criteria combining tag matching, path navigation, and value filtering
2. **Parser**: Transform query strings into structured filter objects
3. **Indexer**: Maintain searchable representations of XTargets and Connections
4. **Search Engine**: Execute queries against indexed data efficiently

#### Query Language Design:

After analyzing the requirements, the following query syntax was designed:

```
[tag_pattern] @path.to.field(parameter)=value
```

**Components:**

- **Tag pattern** (optional): Uses separators (`=`, `+`, `-`) to match XTarget/Connection tags
- **Filter expressions**: Begin with `@`, specify dotted paths through nested structures
- **Parameters** (optional): Enclosed in parentheses `()` to filter within lists
- **Value matching** (optional): `=value` for partial matching

**Examples:**

- `@src.tag==E+A1` - Find connections where source tag contains "=E+A1"
- `@links.attributes(color)=blue` - Find connections with a link attribute named "color" containing "blue"
- `=E+A1 @page=4` - Find XTargets tagged with "=E+A1" on page 4

### Step 5&6: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

#### Architecture Components:

**Query Language Grammar (lark_parser.py)**

Using Lark parsing library, a formal grammar was defined:

- Handles tag assignment patterns
- Parses dotted path notation for nested field access
- Supports parameterized filtering for list elements


#### Search Algorithm:

1. Parse query string into tag pattern and filter list
2. For each indexed object:
   - Match tag pattern (if specified) using partial string matching
   - For each filter:
     - Navigate dotted path through nested structure
     - Handle list elements with parameter filtering
     - Apply value matching (partial string match)
   - Return GUID if all filters match

### Step 7: Perform analysis of current design and review

#### Architectural Decisions:

**AD1: Custom Query Language vs. Existing Solutions**

- **Decision**: Implement custom domain-specific query language
- **Rationale**: 
  - Domain-specific syntax matches user mental model (aspect hierarchy, separators)
  - Full control over nested list filtering semantics
  - Lightweight, no external query engine dependencies

**AD2: Lark Parser Library**

- **Decision**: Use Lark for parsing implementation
- **Rationale**:
  - Declarative grammar definition
  - Built-in AST transformation
  - Well-tested, maintained library

**AD3: In-Memory Index**

- **Decision**: Store normalized dict representations in memory
- **Rationale**:
  - Fast access for QA8 performance requirement
  - Data size manageable for typical P&ID documents
  - Simplifies implementation (CON3 persistence handled by God)

**AD4: Partial String Matching**

- **Decision**: Normalize and use substring matching for all value comparisons
- **Rationale**:
  - User-friendly for exploratory searches
  - Handles minor typos and variations
  - Consistent with tag matching behavior

**AD5: Recursive List Handling**

- **Decision**: When path encounters list, recursively check all items
- **Rationale**:
  - Supports arbitrary nesting depth
  - Matches user expectation (search within connections' links)
  - Enables powerful filtering like `@links.attributes(color)=blue`

#### Addressed Requirements:

**Fully Addressed:**

- UC3.1 - Tag-based search implemented with separator parsing
- UC3.2 - Aspect search via dotted path navigation
- UC3.3 - Attribute name search via path and parameter filtering
- UC3.4 - Attribute value search via value matching
- UC3.5 - Connection attribute name search
- UC3.6 - Connection attribute value search

**Partially Addressed:**

- QA8 - O(n) search over indexed data, optimized with early termination
- CRN2 - Versatile querying supported, but could be extended with more operators

#### Integration Points:

- **God**: Provides XTarget and Connection data structures for indexing
- **UI Layer**: Consumes search results (GUIDs) and search guide trees
