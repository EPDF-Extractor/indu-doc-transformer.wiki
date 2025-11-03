### Step 1. Review Inputs.


[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Selecting architectural concepts to structure the software.

UC7, CRN1, CRN2, CRN4, CRN5, CRN11, CRN12, QA2, QA3

### Step 3 & 4.

Elements to refine: The whole system, as this is a greenfield system.

#### System structure (CRN1, CRN4)

The system workflow was defined like this:
<img width="2396" alt="image" src="https://github.com/user-attachments/assets/061efa52-c6e5-47ed-b7b2-36d02ff76762" />

This is a pipeline, thus, pipe&filter architecture seems like an obvious candidate, and was considered first.
However, according to QA2, QA3, high extentionability required, CRN3 requires system to have internal representation, CRN12 requires ability to store information of yet unknown format. This all leads to following:
- the system requires a single source of truth - and it is internal representation as decided in Iteration 1
- the system must allow extention of its behavior.
Second considered candidade - layered architecture. On the top layer there is user represented data. it goes through layers to the bottom, becoming internal representation. It can be called later to provide information about the parsed document in abstract way. The issue is the structure is rigid, and logic is bound to the middle layer. The idea -> make middle layer extensible, a plugin. It will be used as middleware between abstract internal representation and the viewer/editor. 

This approach requires at least 3 plugins to work:
- extraction plugin, which receives document and outputs internal represenation.
- visualizer/editor plugin, which provides interface to manipulate internal representation in human readable way. In the simple way it can be empty.
- output builder plugin, which goal is to create required output document using internal representation.

This solution implies that plugins themselves hide quite complex logic, which is a pipeline by its nature.  

### Step 5: Instantiate Architectural Elements, Allocate
Responsibilities, and Define Interfaces

- 

### Step 6: Sketch views and record design Decisions

#### Layered architecture

<img width="900" alt="image" src="https://github.com/user-attachments/assets/2f16e342-985f-4674-9d85-aa3f45de6196" />

#### Dataflow from top to bottom layer for extraction plugin

<img width="1772" alt="image" src="https://github.com/user-attachments/assets/a6ecec76-544c-4c78-a03f-183fe0e74952" />


### Step 7: Perform analysis of current design and review
iteration goal and achievement of design purpose

#### Partially addressed: 
UC7, CRN1, CRN2, CRN4, CRN5, CRN11, CRN12, QA2, QA3





