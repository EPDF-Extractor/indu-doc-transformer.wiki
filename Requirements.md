# Requirements Document

These user requirements outline the core functionalities the system must provide from the perspective of the end-user. They will serve as the foundation for detailed design and development.

## Definitions

- **External Processor (EP)** - any external program, which uses the system.
(source email 14.07, 5)
- **Level** same as **Aspect** same as **device type**, has type, can be assigned with **Prefix**
- **Prefix** same as **Separator** - + ++ - = == / : & 
- **Tag** - ( **Prefix** [ **Name** ] )* - unique for an object - can be recomposed by **Level** priority
  - **Prefix** [ **Name** ] = **Aspect**
- **Object** - has **Tag** and ID (guid format)
- **Connection** - has **Object** tgt1 and **Object** tgt2. Can itself be an object (?)
- **Cable** is an **Object** has multiple **Wires**, which can go from diff src object to diff tgt object 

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

- **UF2** The system must accept PDF documents as input (UF1.1) for User.
  - _(source: project task presentation, pg. 4)_
- **UF3** The system must extract all objects found in PDF for User (comm. object list is similar to the "Betriebsmittelliste" = “Device tag list” structure in the PDF). 
	- _(source email 14.07, 2)_
	- **UF3.1** The system must extract from structured data (tables) (source email 14.07, 5)
	- **UF3.2** The system must extract from unstructured data (any other place where object is referenced by tag)
- **UF4** The system must extract following information for each object for External Processor:
  - **UF4.1** Tag (source: email 14.07, XML)
  - **UF4.2** Name (source: email 14.07, XML)
  - **UF4.3** ID as guid (source: email 14.07, XML) 
  - **UF4.4** Prefix (source: email 14.07, XML)
  - **UF4.5** Device type (sensor, actuator, ...) (source: email 14.07, 5)_
  - **UF4.6** Page references where the object was found
  - **UF4.7** Other existing attributes:
    - **UF4.7.1** Image references
    - **UF4.7.2** Connections
  - _(source: email 14.07, 5; XML; example PDF)_
- **UF5** The system must extract following information for each connection for External Processor:
  - **UF5.1** Connection endpoints (From/To, “von/bis”):
    - **UF5.1.1** Target Designations (Object from, Object to)
    - **UF5.1.2** Connection points (pin from, pin to)
    - **UF5.1.3** Terminal Designation (Object this)
    - **UF5.1.4** Direction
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
- **UF18** The system must allow search for following extracted information
  - **UF18.1** Tag
  - **UF18.2** attribute name
  - **UF18.2** attribute value
- **UF6** Before export the system must provide a preview of extracted data for user_(source email 14.07, 2)_
  - **UF6.1** Preview must show the object hierarchy (similar to the "Betriebsmittelbaum" structure in the PDF)
  - **UF6.2** Page references where the objects were found
  - **UF6.3** All information discovered per object
  - **UF6.4** tree text preview
  - **UF6.5** visual foldable tree preview
- **UF7** The system must use separators for level detection.
	- **UF7.1** Separator must consist of one or combination of symbols. 
	- **UF7.2** Separator must be unique.
	- **UF7.3** Separator must correspond to a level with a priority.
        - **UF7.4** The System must parse separators from object tags.
- **UF17** The system must have levels.
  - **UF17.1** level must have type (e.g., plant, component). _(source: project task presentation, pg. 7)_
  - **UF17.2** level must have priority.
- **UF16** The system must allow configuration of levels _(source: project task presentation, pg. 7)_
- **UF8** The system should allow enhancement of object data:
  - **UF8.1** Add attributes to objects.
  - **UF8.2** Define relations between objects (? connections).

- **UF9** The system must generate export:
  - **UF9.1** JSON export.
  - **UF9.2** XML export.
- **UF10** The system should have following internal structure:
	- **UF10.1** A list of objects.
	- **UF10.2** A list of connection.
	- **UF10.3** An object can have any number of attributes.
	- **UF10.4** Levels configuration.
- **UF12** The system must be capable of working with tables in different languages.

- **UC1** The system must store parsed data in a structured internal format.
- **UC2** The system must have persistent parsed data storage (database).
- **UC3** The system must be under MIT License
- **UC4** The system must allow customization of pdf processing behavior (rationale: as the system is going to be reused with PDFs of potentially different structure. source: stakeholder X)
- **UC5** The system must be available for non-human users.
  - **UC5.1** The system should provide an API to request data (structure?).

- **UF14** The system should extract objects and their information from vectorized images (SVG).
- **UF15** The system can extract objects and their information from rasterized images (JPG).
- **UF19** The system must provide User-friendly interfaces, both as a CLI and a GUI.

// Refine these later
- **UF11** The system should provide AutomationML export .
- **UF13** The system can provide a chat-like interface.