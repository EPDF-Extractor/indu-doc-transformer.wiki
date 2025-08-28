# + Meeting 21.08, Meeting with the Customer 22.08 

# Overview

## questions:
Can we have separators with empty values? How we treat the '.' symbol?

Device tag list: if object referenced and in the footer there is default place -> it goes to every object on the page

Does object always have a tag? If yes, add it as a concept to the internal data structure. If not -> make it abstract!
Does internal representation include pdf itself (in the db)? 
Does internal representation include tag setup?

How preview looks like? We have tons of objects, how to select them

​Table Extractor -
- show, explain how it works and limitations
- ask why tables are different in german and english

## Tasks for Ite 4 (do not forget to create issues & branches for them!!!!!)
- * Create a prototype on the main repo (move 
- GUI: create gui according to mockup, create tree view, focus on core features (no search, editing)
- * fix architecture (connections) 
- * Document architecture
- * Create quality assurnce wiwki page + criterias
- Create pipeline (unit tests)
- Send email to customer =) with current output of the extractor & parser
- Address multilanguage tables issue

## Meeting protocol

- Rename Object -> Xtarget to avoid confusion
- How to treat empty entries in tables (those that are "too" empty) 
  - once in the doc
  - collect as XTarget
  - no atttribute -> no connection!
- Collect page number for each object.
- Keep direction of a connection!
- Typnummer - Ref to stuckliste
  - QR code tables - ignore for now (collect as attributes, link by Typnummer )
- Color as a connection property (?) Impl. dependent
- Cable is also an object
- Cable has X Wires - connections with different objects
  - Separate concept!
- Sample Project - is core template of a project - focus
  - solve multilangage using header map as has same 
- Cable Type table - as in german table with pictures (Also parse it) - has wires
- OFLEX - 3 wired cable 
- UI present as a tree
- No german in the code!
- Send output by email
- Document can be an Image

## questions:
- Wires parts list table (in sample) has routing track. What does that mean?
- Connection list has connection called '*'
- Also just empty '=' sign in terminal diagram.
- Terminal diargam wtf is going on there?
- We really need info how connections are working!
- PLC diagram? PLC connection point?


## Discussed modifications of internal data structure and class diagramm

Problem page 170 - text overlap
