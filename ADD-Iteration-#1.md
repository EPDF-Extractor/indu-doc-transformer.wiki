## Iteration #1 (11.08 - 25.08)

### Step 1. Review Inputs.
[see here](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture/_edit#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: CRN1, CRN2, CRN4.

System context:
<img width="1032" height="344" alt="image" src="https://github.com/user-attachments/assets/d7e36b14-5c45-443c-b326-4153683271cf" />

### Step 3 & 4.

Elements to refine: Top level system architecture, internal data structure.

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