# Iteration 1 - Meeting 03.07 

## Discussion

### Connections
- Connections are formed between objects as concatenation of line (from source to dest) => does it implies huge graph-like structure?

### Objects 

### Levels  
- What are leves???
  - = functional aspect
  - + product aspect
  - - scatial aspect
  - & document aspect
  - . ???
- They are just concatenated together showing the hierarchial enclosures (tree line structure)
- E.G. 
- =ABC

### Issues
- Different types of tables - headers are inconsistent - all different tables, 

### Our Goal:
- 

### Requirements

#### MUST
- The system must Read and parse PDF documents 
- Find and parse objects
- Use configurable separators (e.g., &, =, +) for level detection
- Define configurable types per level (e.g., plant, component)
- Track pages where objects occur
- Enhance Object Data
- Add custom attributes to objects
- Define relations between objects
- Detect and link images in the XML if available
- The system must Extract and analyze structured and unstructured data 
- The system must Store parsed data in a structured internal format 
- The system must support export to XML, AutomationML  and/or JSON formats 
- Allow custom selection and ordering of levels in the export
- The system must be under MIT License

#### Should
- The system should process vectorized images 
- The system should provide an API to request data ???

#### Can
- The system can process rasterized images (JPG) 
- The system can provide a chat-like interface

### Ask questions about
1. How numbers in connections are formed?
2. How it is intended to use VectorDB?
3. Tables????

# Iteration 1&2 - Meeting 08.07. 

## Discussion

### Agenda (Meeting Plan)
1. Review&Close iteration #1
1. Analyze the documents
2. Start the requirement elicitation: create interview questions (decide on elicitation type) - interview 
3. Define milestones and iterations

### Questions
Contact Tina on teams to create a group?
Add to the list of questions: 
XML documents request 
- Overview pages: what does that mean? Should we start understanding the documents from there? 
- Should we extract all tables? Only Tables? How to identify if yes or no? 
 - We are having problems understanding what everything means? Can you elaborate on this? (maybe we should ask for a smol meeting)
 - Do we need to export schematics? -> Optional Or Next Step But Are all pages relevant for the extraction 
- Which types of tables we have and what for?
- Ask for usecases (how our software is expected to be used)? 

& - means document is attached

### Analyze the documents:
- Base Alt: use tables 
(+) reliable
(-) tables are inconsistent through the document
- Alt: use links to create a tree
(+) much easier than parsing tables
(-) how stable are links?
- Alt: use document structure - build the tree based on it
(+) Simple
(-) not enough
- Alt: use levels- extract tags based on regex and build tree based on layers 
(+) Simple
(-) might be not enough

Database Engineering required - 

### Artifacts (also come as milestones):
- Ite #1
  - 7th July - Initial Project Setup
  - 7th July - Initial Project Plan 
- Ite #2
  - 14th July - Interview Questions
  - 21st July - Initial Requirements Document
- Ite #3
  - Requirements - 10th Aug
  - Initial architecture document - 10th Aug
  - Initial Quality Mangement Plan - 10th Aug
- Ite #4&5
  - 1st Sep - MVP
  - 1st Sep - CI/CD setup
  - 1st Sep - Tests
- Ite #6-7-8-9
  - 31st Oct - Feat deadline
- Ite #10-11
  - Final project report 
  - Final presentation ​
    
        
        