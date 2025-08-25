Architecture design is based on ADD3.0.

## Glossary

- **Prefix**/**Separator** - + ++ - = == / : & 
- **Level** - Bounds **Prefix** to type and priority. Priority can be reassigned.
- **Name** - a string of letters. Can contain spaces.
- **Aspect** = **Prefix** [ **Name** ]. Defines a single aspect of an object. Can be shared by multiple objects. 
- **Tag** = **Aspect** * - unique for an object - composed by **Prefix** priority bound by **Level**s.
- **XTarget** - all that has **Tag** and ID (guid format). In User Requirements referenced as **Object**. Renamed because of Object is too general and can be confused.
- **Attribute** - any property of **XTarget**. Contains name and value.
- **AttributeGroup** - Groups attributes. Default group is "attribute"
- **Document** - any input (PDF, JPG, ...) from which parsing is done. 
- **DocumentGroup** - list of **Document** which share common **Level** rules and **XTarget**s
- **Connection** - links two **XTarget**. Has direction
- **Cable** is an **Object** has multiple **Wires**, which can go from diff src object to diff tgt object 

## Iteration #1 (11.08 - 25.08)

### Step 1. Review Inputs.

#### Use Cases

ID | Description | Requirement Ref | Priority
-- | -- | -- | --
UC1.1 | User can add a PDF document for processing | UF1.1, UF2 |  
UC1.2 | User can add a SVG document for processing | UF1.1, UF14 |  
UC1.3 | User can add a JPG document for processing | UF1.1, UF15 |  
UC1.4 | User can initiate parsing the input | UF1.2, UF3, UF4, UF5 |  
UC1.5 | User can preview extracted data before export | UF1.3, UF6 |  
UC1.6 | User can manipulate extracted data before export | UF1.4, UF8 |  
UC1.7 | User can export extracted data in XML format | UF1.5, UF9.2 |  
UC1.8 | User can export extracted data in JSON format | UF1.5, UF9.1 |  
UC1.9 | User can export extracted data in AML format | UF1.5, UF11 |  
UC2.1 | User can view extracted objects as hierarchical tree in a text format | UF1.3, UF6, UF6.1-6.3 UF6.4, UF7, UF10.1 |  
UC2.2 | User can view extracted data as hierarchical tree in a visual graph format | UF1.3, UF6, UF6.1-6.3 UF6.5, UF7, UF10.1, UF10.2 |  
UC2.3 | User can see extracted attributes for each Object | UF3, UF3.1, UF3.2, UF4.\*, UF6.3, UF10.3 |  
UC2.4 | User can see extracted attributes for each Connection | UF5.\*, UF6.3, UF10.3 |  
UC2.5 | User can use page references to view object locations in the PDF | UF6.2 |  
UC3.1 | User can search objects by tag | UF4, UF4.1, ??? |  
UC3.2 | User can search objects by aspect | UF10, ??? |  
UC3.3 | User can search objects by attribute name | UF4, UF10, ??? |  
UC3.4 | User can search objects by attribute value | UF4, UF10, ??? |  
UC3.5 | User can search connections by attribute name | UF5, UF10, ??? |  
UC3.6 | User can search connections by attribute value | UF5, UF10, ??? |  
UC4 | User can configure aspects during preview (separator + level + function text) | UF7, UF7.1, UF7.2, UF7.3, UF17, UF16 |  
UC5.1 | User can add attributes to Objects | UF4.\*, UF8, UF8.1 |  
UC5.2 | User can edit attributes of Objects | UF4.\*, UF8, ??? |  
UC6.1 | User can define relations between Objects | UF5.\*, UF8, UF8.1 |  
UC7 | External system can perform UC1.1-1.4, UC1.7-1.9 via API |   |  

#### Quality Attribute Scenarios
ID | Quality Attribute | Description | Requirement Ref 
-- | -- | -- | --
QA1 | Availability | The system must detect faults during extraction process. | UF1
QA2 | Interoperability | The system must support multiple input (PDF, SVG, JPG) and output formats (JSON, XML, AutomationML) | UF2, UF9, UF11, UF14, UF15, UC5
QA3 | Modifiability | The system must allow easy extension of parsing rules, level configuration, separators, and object attributes without deep architectural changes | UF7, UF8, UF16, UC4
QA4 | Performance | The system must handle large and complex batches of inputs | UF1–UF5, UF6
QA5 | Security | The system must ensure data integrity, protect against malformed or malicious inputs | UC5, UF2
QA6 | Testability | Extraction, parsing, and export functionalities must be verifiable through automated and unit tests, with reproducible results across different PDF structures | UF3–UF5, UF9, UC4
QA7 | Usability | The system must provide intuitive previews (foldable hierarchy, tree text preview) and support multilingual documents for end users | UF6, UF11
QA8 | Performance | The system must search specified information in UC3* fast | ???

#### Constraints
ID | Constraint | Description | Requirement Ref
-- | -- | -- | --
CON1 | Licensing | Must be released under MIT License | UC3
CON2 | AutomationML Compliance | Must provide AutomationML export | UF11
CON3 | Data Persistence | Must store parsed data | UC2

#### Architectural Concerns
ID | Concern | Description | Requirement Ref
-- | -- | -- | --
CRN1 | System structure | Establishing an overall initial system structure. | UF10, UC1
CRN2 | Internal Data Representation | Model objects, connections versatile, to support variety of inputs and outputs. | UF10, UC1
CRN3 | Data Persistence | Choice of persistent storage (e.g., database schema, serialization). | UC2
CRN4 | Parsing Engine Extensibility | Ability to define/configure rules for different document structures. | UC4, UF16
CRN5 | Hierarchical Modeling | Handling separators, levels, and priorities in object organization. | UF7, UF17
CRN6 | Integration with External Systems | Supporting API access, JSON/XML/AutomationML exports. | UC5, UF9, UF11
CRN7 | Preview Generation | Efficient rendering of hierarchical previews for large extracted datasets. | UF6
CRN8 | Image Processing | Ability to extract from vectorized (SVG) and rasterized (JPG) images. | UF14, UF15
CRN9 | Data Enhancement | Mechanism to enrich objects with attributes and relationships post-extraction. | UF8
CRN10 | Language Handling | Extraction from tables in different languages. | UF11
CRN11 | UI Flexibility | Supporting both traditional GUI (tree preview) and chat-like interaction. | UF6, UF13
CRN12 | Flexibility | System must discover, process, and store all information discovered per object. | UF6.3

### Step 2. Identification of drivers to address.

Iteration goal: CRN1, CRN2, CRN4.

System context:
<img width="1032" height="344" alt="image" src="https://github.com/user-attachments/assets/d7e36b14-5c45-443c-b326-4153683271cf" />

### Step 3 & 4.

Elements to refine: The whole system, as this is a greenfield system.

#### System structure (CRN1, CRN4)

Decision | Description | Addresses | Pros | Cons
-- | -- | -- | -- | --
Alt 1 | Canonical data model. As our system must support different inputs of different structure and provide different outputs, internal representation which must be kept by CON3, system is going to be split into two separate concerns: parsing input and building output. They share underlying internal data structure. Further behavior can be specified by plugins. | QA2, QA3 | Clear separation of concerns (inputs vs outputs). Easy to extend.  | Complexity risk (too generic). Additional transformation steps may cost performance (QA4).
Alt 2 | Format-specific data model. | | Parsers can be highly optimized per input format. Simplifies exporter logic. |  No single source of truth causes redundancy. Harder to ensure consistency across exports QA2 QA6 Modifiability suffers (QA3).
Alt 3 | Microservice | | | Overkill as the system is used in a small scale
Alt 4 | Rule-Driven transformation engine with rule setup | QA6, QA3 | Extreme flexibility. Runtime modifications | Rule learning. Performance risks. Complex.

**Alt 1** matches best for required system setup as small but powerful tool. Addresses QA3, QA4, QA2 while keeping complexity normal for small team and limited time.

#### Internal data structure (CRN2, CRN4)

Decision | Description | Addresses | Pros | Cons
-- | -- | -- | -- | --
Alt 1 | Meta data structure, interpreted by plugins. As by CRN12 it is unclear what kind of data is required and which format it has - create general metastructure for any data, while allowing fast search for it | QA2, QA7, QA8, UC3 | Very flexible. Low coupling. Fast prototyping | Higher plugin complexity. "Blob storage" risks QA4, QA5, QA6. Suffers QA7 if too generic
Alt 2 | Fixed canonical schema. Find all attributes and bake them in into the structure. | QA7, QA8 | Easier to test. More predictable. Validation possible at core level. | Risk of schema bloat (bunch of nullable props).
Alt 3 | Hybrid Meta + Fixed Core. Allows meta-attributes while including key features as properties of schema. | QA2, QA7, QA8, UC3, QA4, QA5, QA6 | Predictable usability for core features. Extensible. Testable.  | Balancing core vs metadata scope may be problematic. Partial redundancy

**Alt 3** is the best for our case, as it allows for flexibility of Alt 1, while keeping efficiency of Alt 2. May introduce some redundancy. Inclusion of Alt 1 flexibility allows handling evolving requirements on early stages.

- pipe & filter + layers (?)

### Step 5: Instantiate Architectural Elements, Allocate
Responsibilities, and Define Interfaces

- refine system context:
  - add common internal data storage
  - add input processor
  - add output builder
- sketch internal data structure
  - add objects from glossary to the data structure
  - according to Hybrid Meta + Fixed Core approach, keep tags&aspects as separate concept.
- sketch EPlan PDF parser plugin class diagram

### Step 6: Sketch views and record design Decisions

#### Refined system Context:
<img width="851" height="881" alt="image" src="https://github.com/user-attachments/assets/0469919f-53c3-4587-959e-9b6a09189bf5" />

#### Internal Data Structure (Schema):
<img width="1969" height="708" alt="image" src="https://github.com/user-attachments/assets/1a806da5-a530-404d-be90-c60482782453" />
*redundant part in purple*

#### Schema Instantiation Example:
<img width="1422" height="1002" alt="image" src="https://github.com/user-attachments/assets/b7e95932-edae-45b4-b4e7-3d4d892cc02f" />

#### Class diagram (purple - EPlan processing special):
<img width="1613" height="833" alt="image" src="https://github.com/user-attachments/assets/532b7d0f-be87-462c-bfbb-135f4f3935ec" />


#### Required XML structure:
<img width="1172" height="563" alt="image" src="https://github.com/user-attachments/assets/20cc5cab-676a-406c-bd8e-4332d446d921" />

### Step 7: Perform analysis of current design and review
iteration goal and achievement of design purpose

#### Partially addressed: 
UC1.1, UC1.4, UC2.3, UC2.4, UC3.*, UC4, UC5*, QA2-8, CON3, CRN1, CRN2, CRN4, CRN12
