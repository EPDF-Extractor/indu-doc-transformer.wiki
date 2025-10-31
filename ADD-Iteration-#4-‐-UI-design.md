### Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Focusing on UI design.

ID | Description
-- | --
UC1.1 | User can add a PDF document for processing
UC1.4 | User can initiate parsing the input
UC1.5 | User can preview extracted data before export
UC1.7 | User can export extracted data in XML format
UC1.8 | User can export extracted data in JSON format
UC1.9 | User can export extracted data in AML format
UC2.1 | User can view extracted objects as hierarchical tree in a text format
UC2.2 | User can view extracted data as hierarchical tree in a visual graph format
UC2.3 | User can see extracted attributes for each Object
UC2.4 | User can see extracted attributes for each Connection
UC2.5 | User can use page references to view object locations in the PDF
UC3.1 | User can search objects by tag
UC4 | User can configure aspects during preview (separator + level + function text)
QA4 | The system must handle large and complex batches of inputs
QA7 | The system must provide intuitive previews (foldable hierarchy)
CRN6 | CLI access, JSON/XML/AutomationML exports
CRN7 | Efficient rendering of hierarchical previews for large extracted datasets
CRN11 | Supporting both traditional GUI (tree preview) and chat-like interaction
CRN13 | Created objects must have guids which are persistent through PDF extractions

### Step 3 & 4

Elements to refine: The GUI module.

#### Design Concepts:

The System needs to provide a quite complex and diverse set of functionalities to the user via the GUI. The main aspects to consider are:

1. **DC1: Usability**: The GUI should be intuitive and easy to navigate.
2. **DC2: Extensibility**: The GUI should be designed in a way that allows for easy addition of new features in the future.
3. **DC3: Python Integration**: The GUI should seamlessly integrate with the underlying Python modules to ensure smooth operation and data flow.
4. **DC4: Performance**: The GUI should be responsive and capable of handling large files without significant lag.

#### Decision Log

| Decision ID | Decision | Addresses | Discarded Alternatives |
|-------------|----------|-----------|-----------------------|
| Decision 1 | Use a GUI framework based on python | DC3 | Using a web-based GUI framework like React: While web-based GUIs can be powerful, they may introduce unnecessary complexity for a primarily desktop application. |
| Decision 2 | Selecting nicegui as the python-based GUI framework | DC1, DC2, DC3 | Using Tkinter: While Tkinter is a built-in option, it may not provide the modern look and feel desired for the application. <br> Using PyQt: While PyQt is powerful, it has licensing considerations that may not align with the project's goals. |
| Decision 3 | Using The Core's Manager Directly to handle GUI interactions |  DC4, QA4 | Doing a REST API based GUI: While REST APIs can be effective for Decoupled architectures, they may introduce unnecessary overhead for a desktop application primarily focused on local file processing. |
| Decision 4 | Using a multi-threaded multi-page approach for the GUI | DC1, DC4 | Single-threaded single-page approach: While simpler to implement, this approach may lead to performance bottlenecks and a less responsive user experience, especially when handling large files. |

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities

Decisions: 

- Develop GUI in a separate module using nicegui framework.
- Use The Core's Manager and God classes to handle GUI interactions directly, ensuring efficient data flow and responsiveness.
- Implement each page of the GUI in a separate file/class to enhance modularity and maintainability.
  Page structure to include:
  - **Home Page** (`gui.py`): For file selection and initial actions. Provides PDF import, configuration management, page settings upload, data extraction controls, and export functionality. Displays imported files with processing status (processed/pending) and offers navigation to other views.
  
  - **Tree View Page** (`tree_page.py`): Displays hierarchical structure of extracted targets with advanced search capabilities. Features a searchable tree with query syntax support (e.g., `@tag=E+A1`), collapsible nodes, and a split-panel layout showing object details including type, tag, GUID, attributes, and PDF page occurrences.
  
  - **Connections Page** (`connections_page.py`): Visualizes electrical connections between components. Provides filterable connection list with advanced query support, displays source-destination relationships, cable/medium information, pin-level links, and occurrence tracking across PDF pages.
  
  - **PDF Preview Page** (`pdf_preview_page.py`): Enables PDF page navigation with object overlay and highlighting. Features synchronized PDF rendering with object detection, interactive highlighting of selected objects via checkboxes, grouped object display by type (targets, connections, errors), and page navigation controls.

- Implement global state management (`global_state.py`) with support for both browser-based multi-client sessions and standalone executable mode with native window option.

- Create reusable UI components (`ui_components.py`) for consistent styling and behavior across pages, including collapsible sections, info cards, badges, and empty state displays.

