### Step 1. Review Inputs.

[see here for full list](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/Architecture/_edit#inputs)

### Step 2. Identification of drivers to address.

Iteration goal: Focusing on PDF extraction module/plugin architecture.

UC2.3, UC2.4, UC2.5, QA1, QA3, QA5, CRN2, CRN4, CRN10, CRN12

### Step 3 & 4.

Elements to refine: PDF extraction and table processing, as it might change surface level perception of internal structure.

#### Discovered table structure (UC2.3, UC2.4, CRN4)

After doing thorough pdf examination, following tables and their structure were found.

<img width="2189" alt="image" src="https://github.com/user-attachments/assets/a0a51c44-217e-4c2a-b777-c149bc60c334" />

#### Legend:

- Rectangle - represents XTarget
- Big letter - **Tag** - e.g. **A**
- Small letter - **Pin** - e.g. **a**
- Link - e.g. -->--

### Step 5&6: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces; Sketch views and record design Decisions

#### Conclusions

1. Tables contain duplicated information - need a way to detect that and concat attributes
2. All tables can be represented with few concepts and relations between them:
   - Object (modelled as XTarget) - has Tag - has in/out going links using in/out pins - has attributes
   - Strip (modelled as XTarget) - has Tag - has in/out going links using in/out pins - has attributes
   - Cable (modelled as XTarget) - has Tag - has no pins, has *through* going links using wires (defined by color/conductor) - has attributes
   - Wire (modelled as Connection) - has NO tag - directional - goes from xtarget:pin to xtarget:pin (sometimes through xtarget:pin), can loopback - has attributes
   - Connection point (modelled as Pin) - has tag (is a part of a XTarget tag but behaves not as a tag - is not unique, can be just number)
   
However, because Cable Overview provides only information about connecton without giving any links (which might be founded later), another concept has to be introduced:
   - Connection (*Wire* rename to *Link*) - represents connection between two XTargets. Can have multiple links. Can have attributes. Basically is "virtual" cable - on the pgysical layer it is a cable.

3. PDF table/page format is extremely inconsistent even within one single pdf. 
   - One table can have default structure with N rows and M columns, but other can consist of multiple tables 
   - this requires comprehensive and flexible mechanism to extract tables from pages
   - after using autodetection prototype for a while, it was clear that it is too inacurate
     - table extraction relies on texts and lines positions - extremely vulnerable
   - It was detected that page extraction depends on (not full list(!) as some tables are very elaborate)
     - page can have several tables
     - to increase chance of correct extraction, ROI (region of interect) for extractor has to be provided. ROI can vary from pdf to pdf
     - even after using ROI, extractor can catch some non-related lines or text as a row/column
       - to solve this, header row offset must be given, while filtering all empty false-positive rows
     - even same table types can have arbitrary num of columns
       - to solve, key columns with roles must be given 
     - page columns generally are attribute names (but require internatianalization)
    - each page has a type, which generally can be read in a page header.
4. Other tables are simple and just provide more information.

Overall, extraction will be structured as a pipeline:
<img width="1988" alt="image" src="https://github.com/user-attachments/assets/70d321e9-70d5-420f-9aaf-90ff753a3980" />

This pipeline is default structure of a EPLAN PDF extraction, while inputs and outputs are interface of an extraction plugin

### Selected approach:

**Manual page processing setup according to specific format**
- allows any potential user to create their own plugins for page processing, providing default interface and dynamic settings

#### Positive sides:
- Addresses: CRN10, CRN4, UC2.3, UC2.4, UC2.5, QA2, QA1, QA3 and covers raised concerns in the prev section

#### Negatives:
- These settings has to be filled in - this is tedious - helper tool should be developed
- still might not cover all variety of tables
- slower than individual processing

#### Considered alternatives:

- **full autodetection** 
  - fails at CRN4 - extremely vulnerable to any little change
  - can be extremely complicated to develop to cover all edge cases of complex tables

- **separate handler per table**
  - very rigid, requires low-level code rewriting to add any new table

- **manual table extraction**
  - hey, that is what we try to avoid here!

### Step 7: Perform analysis of current design and review

Main conclusions:
- separate tool to do page setup required
- a single extraction algorithm is required

Addressed: 
- UC2.3, UC2.4 - attribute names are taken from table columns, values from the table itself. empty are skipped
- UC2.5 - location information is fetched during extraction step and stored in per row precision. Other meta-columns can be attached later
- QA1, QA5 - faults are detected on every stage of the pipeline, and are attached to the PDF page
- QA3 - allowed through the tool, plugin, and page setup
- CRN2 - mapped modelled in a prev iteration concepts to discovered per pdf
- CRN4 - yes, through the tool, plugin, and page setup 
- CRN10 - names of attributes can be changed to any other (including other langs) using page setup. Page detection relies un confirmed user input page name string search
- CRN12 - this approach squeezes maximum out of the tables 







