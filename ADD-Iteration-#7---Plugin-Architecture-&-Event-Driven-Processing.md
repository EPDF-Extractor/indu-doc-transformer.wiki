
## Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#inputs)

## Step 2. Identification of drivers to address.

Iteration goal: Designing a modular plugin architecture to support multiple document formats and enable extensibility for future processing capabilities while maintaining asynchronous, event-driven processing.

**Primary drivers:**

- UC1.1 - User can add a PDF document for processing
- UC1.2 - User can add a SVG document for processing
- UC1.3 - User can add a JPG document for processing
- UC1.4 - User can initiate parsing the input
- UC2.1 - User can view extracted objects as hierarchical tree in text format
- QA1 - Availability: The system must detect faults during extraction process
- QA2 - Interoperability: The system must support multiple input formats (PDF, SVG, JPG)
- QA4 - Performance: The system must handle large and complex batches of inputs
- QA6 - Testability: Extraction functionalities must be verifiable through automated tests
- CRN1 - System structure: Establishing an overall initial system structure
- CRN3 - Data Persistence: Choice of persistent storage
- CRN4 - Parsing Engine Extensibility: Ability to define/configure rules for different document structures
- CRN8 - Image Processing: Ability to extract from vectorized (SVG) and rasterized (JPG) images

## Step 3 & 4. Choose One or More Elements of the System to Refine and Identify Candidate Design Concepts

### Elements to refine:
- Document Processing Architecture (new)
- Plugin Coordination System (new)
- Event Communication Layer (new)
- Manager's Processing State Management

### Design Analysis:

The system must support multiple document types (PDF, SVG, JPG) per UC1.1-1.3. Each format has unique characteristics:
- **PDF**: Structured text and graphics, table extraction, multi-page processing
- **SVG**: Vector graphics, symbol recognition (CRN8)
- **JPG**: Raster images, OCR requirements, computer vision (CRN8)

**Key Design Questions:**
1. How should different document types be handled to satisfy QA2 (interoperability)?
2. How can we prevent long-running operations from blocking the UI (QA4)?
3. How should the system detect and report faults (QA1)?
4. How do multiple plugins contribute data to a unified structure (CRN1)?
5. How can new document formats be added to satisfy CRN4 (extensibility)?
6. How to ensure testability (QA6)?

### Design Alternatives Considered:

| Alternative | Structure | Pros | Cons | Decision |
|-------------|-----------|------|------|----------|
| **Alternative 1: Monolithic Processor with Conditional Logic** | Single class with if/else statements for each document type | • Simple initial implementation<br>• All logic in one place | • Violates Open/Closed Principle (extension requires modification)<br>• Poor separation of concerns<br>• Difficult to test individual format handlers (QA6)<br>• Complex dependency management<br>• Grows exponentially with new formats (CRN4) | **Rejected**: Does not satisfy CRN4 (extensibility) or QA6 (testability) |
| **Alternative 2: Strategy Pattern with Synchronous Processing** | Strategy interface with concrete implementations per format. Manager delegates to appropriate strategy | • Good separation of concerns<br>• Easy to add new formats (CRN4)<br>• Testable in isolation (QA6) | • Synchronous processing can block UI during large documents (QA4)<br>• No built-in progress reporting<br>• Difficult to cancel long operations<br>• Cannot process multiple files concurrently<br>• Fault detection limited to exceptions (QA1) | **Rejected**: Does not satisfy QA4 (performance for large batches) |
| **Alternative 3: Plugin Architecture with Event-Driven Async Processing** | Abstract plugin base class with lifecycle management, event emission for progress/completion/errors, Manager coordinates multiple plugins asynchronously | • Non-blocking async processing (QA4)<br>• Event-driven fault detection and reporting (QA1)<br>• Concurrent processing of multiple files (QA4)<br>• Clear plugin lifecycle (start, process, stop)<br>• Loose coupling via events<br>• Independent plugin development and testing (QA6)<br>• Easy to add new formats (CRN4)<br>• Supports interoperability (QA2) | • More complex initial setup<br>• Requires async/await understanding<br>• Event coordination adds complexity | **Selected**: Satisfies all primary requirements (UC1.1-1.4, QA1, QA2, QA4, QA6, CRN1, CRN3, CRN4, CRN8) |

## Step 5 & 6: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

### Architectural Style: Pipes-and-Filters with Observer Pattern

The architecture combines two patterns:

1. **Pipes-and-Filters**: Document flow through processing pipeline of independent plugins
2. **Observer (Event-Driven)**: Plugins emit events, Manager observes state changes

This addresses CRN1 (system structure) with clear component boundaries.

### Component Allocation:

**1. InduDocPlugin (Abstract Component)**

*Responsibility:* Define contract for all document processors (CRN4)

*Must Provide:*
- Async processing entry point
- Supported file extension declaration (QA2)
- Progress/state reporting capability
- Lifecycle management (start, stop, reset)
- Error detection and reporting (QA1)

---

**2. Event System**

*Responsibility:* Facilitate async communication for progress and fault reporting (QA1)

*Event Types Required:*
- Processing Started (which files, which plugin)
- Processing Progress (current page, total pages, percentage) - for QA4 large batches
- Processing Completed (success, extracted data)
- Processing Error (failure reason, error details) - for QA1 fault detection
- Processing Stopped (cancellation by user)

*Design Rationale:*
- Events provide loose coupling (plugins don't know consumers)
- Multiple listeners enable extensibility
- Exception isolation provides fault tolerance (QA1)
- Progress events enable quick updates for large batches (QA4)

---

**4. Processing State Model**

*States:*
- **IDLE**: Ready to accept work
- **PROCESSING**: Actively processing files
- **STOPPING**: Cancellation requested, cleaning up
- **ERROR**: Failed, retains error information (QA1)

*Transitions:*
![alt text](resources/plugin_sm.png)

---

### Step 7: Perform Analysis of Current Design and Review

#### Key Architectural Decisions:


### How Requirements Are Addressed:

| Requirement | Design Element | Status |
|------------|----------------|--------|
| UC1.1 (PDF) | PDF Plugin | Fully Addressed |
| UC1.2 (SVG) | Plugin Architecture | Partially Addressed (framework ready) |
| UC1.3 (JPG) | Plugin Architecture | Partially Addressed (framework ready) |
| UC1.4 (Initiate) | Manager.process_files_async() | Fully Addressed |
| UC2.1 (View tree) | Manager provides God access | Partially Addressed (data available) |
| QA1 (Fault detection) | Event system, state machine, error events | Fully Addressed |
| QA2 (Interoperability) | Plugin per format, file routing | Partially Addressed (PDF complete) |
| QA4 (Performance) | Async processing, concurrent plugins | Fully Addressed |
| QA6 (Testability) | Abstract interface, isolated plugins | Fully Addressed |
| CRN1 (System structure) | Plugin architecture, Manager coordination | Fully Addressed |
| CRN4 (Extensibility) | Plugin interface, event system | Fully Addressed |
| CRN8 (Image processing) | Plugin architecture supports SVG/JPG | Partially Addressed (framework ready) |


#### Integration with Existing System:

- **Manager**: Coordinates plugin lifecycle, processes file batches asynchronously.
- **God**: Plugins populate God with XTargets and Connections (CRN1, CRN3)
- **UI**: Subscribes to plugin events for progress display (QA4)
- **CLI**: Uses Manager for batch document processing (QA9)
