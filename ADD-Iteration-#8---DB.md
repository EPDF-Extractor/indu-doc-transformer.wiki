# ADD Iteration - Database Structure for Data Persistence

### Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Designing a database schema to persist extracted data from document processing, enabling querying, editing, and data manipulation.

**Primary drivers:**

- UC1.5 - User can preview extracted data before export
- UC1.6 - User can manipulate extracted data before export
- UC5.1 - User can add attributes to Objects
- UC5.2 - User can edit attributes of Objects
- UC6.1 - User can define relations between Objects
- CON3 - Data Persistence: Must store parsed data
- CRN3 - Data Persistence: Choice of persistent storage
- CRN9 - Data Enhancement: Mechanism to add object's attributes and relationships post-extraction
- CRN13 - Data Persistence: Created objects must have GUIDs which are persistent through PDF extractions

### Step 3 & 4. Choose One or More Elements of the System to Refine and Identify Candidate Design Concepts

#### Elements to refine:
- Database schema (new)
- God-to-DB mapping (new)
- DB-to-God mapping (new)

#### Design Analysis:

The internal data structure (God, XTarget, Connection) needs persistent representation to support:
1. **Data survival** across application sessions (CON3)
2. **GUID persistence** across re-extractions (CRN13)
3. **User modifications** to attributes and relations (UC5.1, UC6.1)
4. **Preview and manipulation** before export (UC1.5, UC1.6)

#### Design Alternatives Considered:
| Alternative | Pros | Cons | Decision |
|------------|------|------|----------|
| **Alternative 1: File-based Serialization (JSON/Pickle)** | Simple, no database dependency | No querying capability, poor concurrent access, no partial updates | **Rejected**: Does not support UC1.6 (manipulation) or CRN3 (querying needs) |
| **Alternative 2: Document Database (MongoDB)** | Flexible schema, nested structures | External dependency, overkill for use case | **Rejected**: Adds complexity without significant benefit |
| **Alternative 3: Relational Database (SQLite)** | No external server, SQL querying, ACID compliance, JSON support, easy integration | Requires schema definition | **Selected**: Balances simplicity with functionality, satisfies all requirements |

### Step 5 & 6: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

#### Database Schema Design:

The schema reflects the internal structure: XTargets, Connections, Attributes, and their relationships.

**Entity-Relationship Diagram:**

![alt text](resources/db.png)
#### Key Design Decisions:

**DD1: GUID as Primary Key**
- Ensures persistence across re-extractions (CRN13)
- GUIDs generated deterministically from content

**DD2: Separate Attributes Table**
- Supports variable number of attributes per object (CRN12)
- Enables efficient attribute-based search (UC3.3, UC3.4)
- Facilitates UC5.1, UC5.2 (add/edit attributes)


### Step 7: Perform Analysis of Current Design and Review

#### How Requirements Are Addressed:

| Requirement | Design Element | Status |
|------------|----------------|--------|
| UC1.5 (Preview) | All data persisted and queryable | Fully Addressed |
| UC1.6 (Manipulate) | UPDATE operations on all tables | Fully Addressed |
| UC5.1 (Add attributes) | INSERT into Attributes table | Fully Addressed |
| UC6.1 (Define relations) | Connections table with FKs | Fully Addressed |
| CON3 (Persistence) | SQLite database storage | Fully Addressed |
| CRN3 (Storage choice) | SQLite chosen for simplicity | Fully Addressed |
| CRN9 (Data Enhancement) | INSERT/UPDATE through persistent storage and common access interface | Fully Addressed |
| CRN13 (GUID persistence) | GUID as PK, deterministic generation | Fully Addressed |

#### Integration:

- **God → DB**: Exporter converts internal structure to DB rows
- **DB → God**: Importer reconstructs God from DB
- **UI**: Queries DB for preview and manipulation
- **Exporters**: Read from DB for XML/AML export
