Architecture design is based on ADD3.0.

[Latest version of diagrams/ ADD summary](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#latest-architecture-version-summary)

## Glossary

- **Prefix**/**Separator** - + ++ - = == / : & 
- **Level** - Bounds **Prefix** to type and priority. Priority can be reassigned.
- **Name** - a string of letters. Can contain spaces.
- **Aspect** = **Prefix** [ **Name** ]. Defines a single aspect of an object. Can be shared by multiple objects. 
- **Tag** = ordered list of aspects - unique for an object - composed by **Prefix** priority bound by **Level**s.
- **XTarget** - all that has **Tag** and ID (guid format). In User Requirements referenced as **Object**. Renamed because of Object is too general and can be confused.
- **Attribute** - any property of **XTarget**. Contains name and value.
- **AttributeGroup** - Groups attributes. Default group is "attribute"
- **Document** - any input (PDF, JPG, ...) from which parsing is done. 
- **DocumentGroup** - list of **Document** which share common **Level** rules and **XTarget**s
- **Connection** - links two **XTarget**. Has direction. Can go through **XTarget** - cable
- **Link** - links two **Connection points**/**Pins**. Belongs to **Connection**. Has direction
- **Cable** is an **Object** has multiple **Wires**, which can go from diff src object to diff tgt object 

## Inputs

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
UC3.1 | User can search objects by tag | UF4, UF4.1, UF18.1 |  
UC3.2 | User can search objects by aspect | UF10, ??? |  
UC3.3 | User can search objects by attribute name | UF4, UF10, UF18.2 |  
UC3.4 | User can search objects by attribute value | UF4, UF10, UF18.3 |  
UC3.5 | User can search connections by attribute name | UF5, UF10, UF18.2 |  
UC3.6 | User can search connections by attribute value | UF5, UF10, UF18.3 |  
UC4 | User can configure aspects during preview (separator + level + function text) | UF7, UF7.1, UF7.2, UF7.3, UF17, UF16 |  
UC5.1 | User can add attributes to Objects | UF4.\*, UF8, UF8.1 |  
UC5.2 | User can edit attributes of Objects | UF4.\*, UF8, ??? |  
UC6.1 | User can define relations between Objects | UF5.\*, UF8, UF8.1 |  
UC7 | External system can perform UC1.1-1.4, UC1.7-1.9 via API |   |  

#### Quality Attribute Scenarios
ID | Quality Attribute | Description | Requirement Ref 
-- | -- | -- | --
QA1 | Availability | The system must detect faults during extraction process. | UF1, UF21
QA2 | Interoperability | The system must support multiple input (PDF, SVG, JPG) and output formats (JSON, XML, AutomationML) | UF2, UF9, UF11, UF14, UF15, UC5
QA3 | Modifiability | The system must allow easy extension of parsing rules, level configuration, separators, and object attributes without deep architectural changes | UF7, UF8, UF16, UC4
QA4 | Performance | The system must handle large and complex batches of inputs | UF1–UF5, UF6
QA5 | Security | The system must ensure data integrity, protect against malformed or malicious inputs | UC5, UF2
QA6 | Testability | Extraction, parsing, and export functionalities must be verifiable through automated and unit tests, with reproducible results across different PDF structures | UF3–UF5, UF9, UC4
QA7 | Usability | The system must provide intuitive previews (foldable hierarchy) | UF6, UF19.1
QA8 | Performance | The system must search specified information in UC3* fast | ???
QA9 | Usability | The system must provide CLI interface | UF6, UF19.2

#### Constraints
ID | Constraint | Description | Requirement Ref
-- | -- | -- | --
CON1 | Licensing | Must be released under MIT License | UC3
CON2 | AutomationML Compliance | Must provide AutomationML export | UF11, UF20
CON3 | Data Persistence | Must store parsed data | UC2

#### Architectural Concerns
ID | Concern | Description | Requirement Ref
-- | -- | -- | --
CRN1 | System structure | Establishing an overall initial system structure. | UF10, UC1
CRN2 | Internal Data Representation | Model objects, connections versatile, to support variety of inputs and outputs. | UF10, UC1
CRN3 | Data Persistence | Choice of persistent storage (e.g., database schema, serialization). | UC2
CRN4 | Parsing Engine Extensibility | Ability to define/configure rules for different document structures. | UC4, UF16
CRN5 | Hierarchical Modeling | Handling separators, levels, and priorities in object organization. | UF7, UF17
CRN6 | Integration with External Systems | CLI access, JSON/XML/AutomationML exports. | UC5, UF9, UF19.2
CRN7 | Preview Generation | Efficient rendering of hierarchical previews for large extracted datasets. | UF6
CRN8 | Image Processing | Ability to extract from vectorized (SVG) and rasterized (JPG) images. | UF14, UF15
CRN9 | Data Enhancement | Mechanism to add object's attributes and relationships post-extraction. | UF8
CRN10 | Language Handling | Extraction from tables in different languages. | UF12
CRN11 | UI Flexibility | Supporting both traditional GUI (tree preview) and chat-like interaction. | UF6, UF13
CRN12 | Flexibility | System must discover, process, and store all information discovered per object. | UF6.3
CRN13 | Data Persistence | Created objects must have guids which are persistent through PDF extractions. | UF20

## Current state:

Not addressed | Partially addressed | Fully Addressed | Details | Last Edit
-- | -- | -- | -- | --
| | | UC1.1 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | UC1.2 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | UC1.3 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | UC1.4 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | UC1.5 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | UC1.6 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | UC1.7 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | UC1.8 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | UC1.9 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | UC2.1 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | UC2.2 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | | UC2.3 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | | UC2.4 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | | UC2.5 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | | UC3.1 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC3.2 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC3.3 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC3.4 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC3.5 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC3.6 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | UC4 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | | UC5.1 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | UC5.2 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | UC6.1 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | UC7 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | QA1 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | QA2 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | QA3 | | | At [iteration #3](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%233-‐-Page-processing-&-Table-extraction)
| | | QA4 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | QA5 | | | At [iteration #3](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%233-‐-Page-processing-&-Table-extraction)
| | | QA6 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | QA7 | | | At [iteration #1](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%231)
| | | QA8 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | CON1 | | [here](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Quality-Plan#dependency-management)
| | | CON2 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | | CON3 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | CRN1 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | | CRN2 | | At [iteration #6](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%236-‐-Search-language-design)
| | | CRN3 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | CRN4 | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing)
| | CRN5 | | | At [iteration #1](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%231)
| | | CRN6 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | | CRN7 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | CRN8 | | | At [iteration #7](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%237---Plugin-Architecture-&-Event-Driven-Processing) 
| | CRN9 | | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)
| | | CRN10 | | At [iteration #3](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%233-‐-Page-processing-&-Table-extraction)
| | | CRN11 | | At [iteration #4](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%234-‐-UI-design)
| | | CRN12 | | At [iteration #5](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)
| | | CRN13 | | At [iteration #8](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%238---DB)

### Latest architecture version summary:

#### Top level system architecture - Shared Repository Viewtype:

<img width="844" alt="image" src="https://github.com/user-attachments/assets/698f8a80-6f90-4445-b40f-7bd4f1c42595" />

#### Layered architectural view:
<img width="480" alt="image" src="https://github.com/user-attachments/assets/d66d02d5-9800-414a-872e-bb54c2af67a6" />

#### Core structure:
<img width="921" alt="image" src="https://github.com/user-attachments/assets/5c7f6f12-b0d1-4927-ad7d-d54ba97c6492" />

#### Latest version internal structure:
<img width="949" alt="image" src="https://github.com/user-attachments/assets/3a973328-2de8-41a4-b78a-f0781dadbf2b" />

Example object diagram:
<img width="967" alt="image" src="https://github.com/user-attachments/assets/f1ea4e2c-0421-4933-afca-716a9b24c1a1" />

#### Implementation Structure:
<img width="597" alt="image" src="https://github.com/user-attachments/assets/761b83ff-dc60-46fd-950e-0ec39f2b1e52" />

#### Deployment structure:
- as the system is small, non-distributed deployment is used.

#### EPlan PDF parser plugin pipeline:
<img width="991" alt="image" src="https://github.com/user-attachments/assets/7984282c-1351-4c5e-9b64-9ee2bc4517ff" />

#### AML Builder plugin class diagram:
<img width="961" alt="image" src="https://github.com/user-attachments/assets/7e0c747f-0b47-4a30-8e2d-98fbd356098b" />
