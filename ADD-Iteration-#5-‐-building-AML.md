### Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture/_edit#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Focusing on building AML based on acquired internal structure module/plugin architecture.

UC1.7, UC1.9, UC2.3, UC2.4, QA2, CON2, CRN1, CRN2, CRN12, CRN13

### Step 3 & 4.

Elements to refine: AML builder plugin, internal representation builder (God)

#### Discovered AML structure (CON2)

After doing thorough pdf examination, following structure was found:

<img width="1564" alt="image" src="https://github.com/user-attachments/assets/405295a5-48c9-43ae-adc7-def7b20b2ea9" />

- AML structure contains tree of Internal Elements (IE).
- **Every** IE has its GUID, which is unique across document and persistent across parses.

Using available inforomation, fuzzy area was detected:
- there are intermediate IEs which can not be clearly defined using available information. 
- APC tree seems not to follow the rules of aspect and ECAD trees. (Later it was confirmed that indeed there is not enough info)
- The structure seems stable, but the tree inside instance hierarchy must be subject of change

### Step 5&6: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces; Sketch views and record design Decisions

#### Conclusions:
IEs can be mapped to God's concepts: XTarget, Aspects, Connection, Pins & Links in the model. 

For every concept of God, GUID is required (CON2, CRN13). This is partially done in [ADD iteration #3](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%233-‐-Page-processing-&-Table-extraction), where uniqueness had to be ensured. It is possible to use this uniquenes to generate GUIDs. This is enough to use it as DiamondId - persistent id unique per object (not per file). To promote this id to GUID, *id is salted with the tree name*. However, this is not enough for **Aspects** as they can appear multiple times in the same tree. To solve this, Aspects have to recursively accumulate their GUID as well as their BMK. This is respected in result class diagram.

Internal representation must be mapped to AML primitives:
- XTarget -> InternalElement (but it must also contatin all connection points and connections inside)
- Pin (connection point) -> InternalElement + ExternalInterface
- Link -> InternalElement + 2*ExternalInterface + InternalLink
- Attribute -> Attribute
XTarget after it parsed does not include its connection points and connections => do preprocessing first
Thus, AMLBuilder process has 2 stages:
1. Preprocessing
2. AML-Building. 

As customization of behavior is required on such a level, abstractions were designed so AML building can be later extended or alterted.
There are no good alternatives in case of such limited information.

#### Class diagram.
<img width="1021" alt="image" src="https://github.com/user-attachments/assets/563462f5-65e4-464e-893d-edd9743b1b3e" />

Abstractions are in the white color, specializations are in the purple color.

#### AML Abstractions:
Base abstractions of AML Builder are located in `aml_abstractions.py`.
Out of them any AML document can be composed.
- ISerializeable - interface for all elements that can appear in the AML.
- InternalAttribute - represents AML Attribute
- InternalLink
- ExternalInterface
- InternalElementBase - abstract class for custom behavior based on Internal Element concept. Has GUID
- TreeNode - helper class to form a tree of InternalElements
- InstanceHierarchy
- CAEXFile - top level of AML hierarchy. 

#### Extension
To extend this behavior, custom tree building has to be performed, or/and custom classes has to be written and populated.
If done so, AML creation is as simple as calling serialize once on the CAEXFile.

### Step 7: Perform analysis of current design and review

A separate plugin structure for AML formation has been created. 
It accepts internal structure and maps it onto AML concepts.

Addressed: 
- Partially - UC1.7, UC2.3, UC2.4, QA2, CRN12
- Fully - UC1.9, CON2, CRN13

