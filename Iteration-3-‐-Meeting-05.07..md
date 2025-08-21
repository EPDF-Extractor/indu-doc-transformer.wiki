## Discussion

### Agenda (Meeting Plan)
1. Analysis of the answers of the questionaire
2. Requirements document creation
3. Early architecture draft

### User Stories

1. The core purpose of the software is to translate structured information from the EPLAN PDF export into a corresponding XML format. Therefore, the base workflow remains as follows:  Open PDF → Parse PDF → Produce and Save XML

2. A preview of the extracted data would be very helpful — ideally showing: The object hierarchy (similar to the "Betriebsmittelbaum" structure in the PDF) Page references where the objects were found And eventually, all additional information discovered per object  

### Requirements list 

[here](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Requirements)   

### System Context

As defined in Constraint **UC5** - the main user of our system is External Processor.
The External Processor (??? or who) can setup levels - how? ***UF7** - ??? when?
The External Processor sends input to the system **UF1.1** (PDF **UF2**) and waits for output **UF1.5** (XML **UF9.2**).
The External Processor (??? or who) can request modifications of the structure - how? ***UF8**
The External Processor (??? or who) can request preview of the structure - how? **UF6**

Simplified Context Diagram - TODO 
<img width="622" height="319" alt="image" src="https://github.com/user-attachments/assets/a87315b6-bfa9-45a7-9cf4-3b51cb68b9f0" />

According to **UC4**, PDF processing behavior can be changed - separate Extractor and Output Bulder required, that can be substituted.
Database is required, *UC2*.
Orchestrator is behavior core which is the same for all types of inputs and outputs.

<img width="727" height="745" alt="image" src="https://github.com/user-attachments/assets/38d107ae-5e22-46a7-827f-0641834cceef" />

### XML structure

<img width="1158" height="537" alt="image" src="https://github.com/user-attachments/assets/16f7fcf3-be68-4f32-b325-f518ac958bd0" />

### Architecture Idea
Store tree of objects, (find them using device tree).

Cables: also have name and separators, (as object) but also has from to connections

from can be NULL (means?)

### Tables structure:

- Assume: Diagram = list of stuff
- 

- ! Terminal diagram:
  - Strip <name> 
  - `<dev from><pin from><terminal design pin(=dev this)><dev to><pin to>`

- ! Cable overview:
`<designation (_lnk to svg_)><dev from><dev to><Cable type(_null_)(_lnk to cable diagram entry_)><conductors(_null_)><len(_null_)><func(_null_)>`

- Cable diagram (can have multiple cables):
  - name , type , function, no. of conductors, cross section, len -- (_lnk to svg_)
  - `<func(_can be =_)>`<page><dev from><port from><conductor><dev to><port to><page><conductors(_null_)><func(_can be =_)>

- Terminal-strip overview:
  - <name><function txt> ???

- Device tag list:
  - <tag (_lnk to ???_)><quantity><info>

- 

There are table of cables and table of objects. Do we need the same in the internal data structure?
Totally yes if it is used multiple times.

### Questions:
- Q: What are States? (In presentation)
- @see requirements
- 
  
        