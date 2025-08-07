# Requirements Document

These user requirements outline the core functionalities the system must provide from the perspective of the end-user. They will serve as the foundation for detailed design and development.

## Definitions

**External Processor (EP)** - any external program, which uses the system.
(source email 14.07, 5)

The priority lies in data that supports identifying devices and their connectivity relevant for virtual commissioning

## User Stories

1. The core purpose of the software is to translate structured information from the EPLAN PDF export into a corresponding XML format. Therefore, the base workflow remains as follows: 
` Open PDF → Parse PDF → Produce and Save XML`

2. A preview of the extracted data would be very helpful — ideally showing:
The object hierarchy (similar to the "Betriebsmittelbaum" structure in the PDF)
Page references where the objects were found
And eventually, all additional information discovered per object

## User Requirements list

- **UF1** The system must provide following workflow for External Processor:
  - **UF1.1** Open input document
  - **UF1.2** Parse input document
  - **UF1.3** Preview output document
  - **UF1.4** (Optional) manipulate output
  - **UF1.5** Produce output document
  - _(source email 14.07, 2)_

- **UF2** The system must accept PDF documents as input (UF1.1) from EP.
  - _(source: project task presentation, pg. 4)_
- **UF3** The system must extract all objects found in PDF for External Processor (comm. object list is similar to the "Betriebsmittelliste" = “Device tag list” structure in the PDF). 
	- _(source email 14.07, 2)_
	- **UF3.1** The system must extract from structured data (tables) (source email 14.07, 5) – structured == tables????
	- **UF3.2** The system must extract from unstructured data (any other object related information mentioned not in the tables) 
- **UF4** The system must extract following information for each object for External Processor:
  - **UF4.1** Name (source: email 14.07, XML)
  - **UF4.2** ID (source: email 14.07, XML) 
  - **UF4.3** Prefix (== Separator (???)) (source: email 14.07, XML)
  - **UF4.4** Device type (sensor, actuator) _(is there more?) (source: email 14.07, 5)_
  - **UF4.5** Page references where the object was found
  - **UF4.6** Other existing attributes:
    - **UF4.6.1** Image references
    - **UF4.6.2** Connections
  - _(source: email 14.07, 5; XML; example PDF)_
- **UF5** The system must extract following information for each connection for External Processor:
  - **UF5.1** Connection endpoints (From/To, “von/bis”):
    - **UF5.1.1** Target Designations (Object from, Object to)
    - **UF5.1.2** Connection points (pin from, pin to)
    - **UF5.1.3** Terminal Designation (Object this)
    - _(source: project task presentation, pg. 4)_
  - **UF5.2** Conductor(s)
  - **UF5.3** Cable name
  - **UF5.4** Cable type
  - **UF5.5** Number of cores (Adern)
  - **UF5.6** Diameter
  - **UF5.7** Length
  - **UF5.8** Comment
  - _(focus on the "Kabelübersicht")_
  - _(source: email 14.07, 3)_
- **UF6** Before export the system must provide a preview of extracted data for _(??? - if it is non-human?). (source email 14.07, 2)_
  - **UF6.1** Preview must show the object hierarchy (similar to the "Betriebsmittelbaum" structure in the PDF)
  - **UF6.2** Page references where the objects were found
  - **UF6.3** All information discovered per object
- **UF7** The system must allow configurable separators (e.g., &, =, +) for level detection.
	- **UF7.1** Separators must have type (e.g., plant, component). _(??? Level == Separator - Define configurable types per level (e.g., plant, component)) (source: project task presentation, pg. 7)_
	- **UF7.2** Separators must consist of one or combination of symbols.
	- **UF7.3** Separators must be unique.
	- **UF7.4** Separators must have a level.
	- **UF7.5** Allow custom selection and ordering of levels in the export _(??)(source: project task presentation, pg. 7)_
	- _The question is, is the hierarchy of separators kept from the initial PDF? Do I define a hierarchy of separators before parsing or before export? Type is linked to the separator or to the level or ?_
- **UF8** The system should allow enhancement of object data:
  - **UF8.1** Add custom attributes to objects.
  - **UF8.2** Define relations between objects.

- **UF9** The system must generate export:
  - **UF9.1** JSON export.
  - **UF9.2** XML export.
- **UF10** The system must have following export structure:
	- **UF10.1** A tree of objects.
	- **UF10.2** An object can have any number of attributes.

- **UC1** The system must store parsed data in a structured internal format.
- **UC2** The system must have persistent parsed data storage (database).
- **UC3** The system must be under MIT License
- **UC4** The system must allow customization of pdf processing behavior (rationale: as the system is going to be reused with PDFs of potentially different structure. source: stakeholder X)
- **UC5** The system must be available for non-human users.
  - **UC5.1** The system should provide an API to request data (structure?).

- **UF2.1** The system should extract objects and their information from vectorized images (SVG).
- **UF2.2** The system can extract objects and their information from rasterized images (JPG).

// Refine these later
- **UF11** The system should provide AutomationML export .
- **UF13** The system can provide a chat-like interface.