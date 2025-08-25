Architecture derivation is going to happen based on ADD3.0.

## Glossary

## Iteration #1 (11.08 - 25.08)

### Step 1. Review Inputs.

#### Use Cases

ID | Description | User Requirement Ref | Priority
-- | -- | -- | --
UC1.1 | User can add a PDF document for processing | UF1.1, UF2 |  
UC1.2 | User can add a SVG document for processing | UF1.1, UF14 |  
UC1.3 | User can add a JPG document for processing | UF1.1, UF15 |  
UC1.4 | User can initiate parsing the input | UF1.2, UF3, UF4, UF5 |  
UC1.5 | User can preview extracted data before export | UF1.3, UF6 |  
UC1.6 | User can manipulate extracted data before export | UF1.4, UF8 |  
UC1.7 | User can export extracted data in XML format | UF1.5, UF9.2 |  
UC1.8 | User can export extracted data in JSON format | UF1.5, UF9.1 |  
UC1.9 | User can export extracted data in AML format | UF1.5, UF11 |  
UC2.1 | User can view extracted objects as hierarchical tree in a text format | UF1.3, UF6, UF6.1-6.3 UF6.4, UF7, UF10.1 |  
UC2.2 | User can view extracted data as hierarchical tree in a visual graph format | UF1.3, UF6, UF6.1-6.3 UF6.5, UF7, UF10.1, UF10.2 |  
UC2.3 | User can see extracted attributes for each Object | UF3, UF3.1, UF3.2, UF4.\*, UF6.3, UF10.3 |  
UC2.4 | User can see extracted attributes for each Connection | UF5.\*, UF6.3, UF10.3 |  
UC2.5 | User can use page references to view object locations in the PDF | UF6.2 |  
UC3.1 | User can search objects by tag | UF4, UF4.1, ??? |  
UC3.2 | User can search objects by aspect | UF10, ??? |  
UC3.3 | User can search objects by attribute name | UF4, UF10, ??? |  
UC3.4 | User can search objects by attribute value | UF4, UF10, ??? |  
UC3.5 | User can search connections by attribute name | UF5, UF10, ??? |  
UC3.6 | User can search connections by attribute value | UF5, UF10, ??? |  
UC4 | User can configure aspects during preview (separator + level + function text) | UF7, UF7.1, UF7.2, UF7.3, UF17, UF16 |  
UC5.1 | User can add attributes to Objects | UF4.\*, UF8, UF8.1 |  
UC5.2 | User can edit attributes of Objects | UF4.\*, UF8, ??? |  
UC6.1 | User can define relations between Objects | UF5.\*, UF8, UF8.1 |  
UC7 | External system can perform UC1.1-1.4, UC1.7-1.9 via API |   |  

#### Quality Attribute Scenarios



XML:
<img width="1172" height="563" alt="image" src="https://github.com/user-attachments/assets/20cc5cab-676a-406c-bd8e-4332d446d921" />

System Context:
<img width="851" height="881" alt="image" src="https://github.com/user-attachments/assets/0469919f-53c3-4587-959e-9b6a09189bf5" />
