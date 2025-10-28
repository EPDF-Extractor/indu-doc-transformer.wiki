# Settings file structure

Below you can find a page setup extensible json settings structure. 

If extraction algorithm requires additional parms - add them to the json

**Warning!** JSON does not support comments - they are here purely for better understanding of fields purpose 


## Setting file structure

#### Glossary
- ROI - region of interest - area where the search will be performed. Other parts of the page will be ignored 

```json
{
  "PAGE_TYPE_ENUM_VALUE": {
    "tables": {  // dict of all extracted areas here
      "main": {  // 1st table conventionally named main, this name used to access it in the code
        "key_columns": {  // dict of all key columns with their roles
          "col_access_key": "user friendly description",
          ...
        },
        "description": "what is this table about, how to search for it",
        "roi": [ 0.0, 1.0, 2.0, 3.0 ], // rectangle of p_min p_max where table is searched
        "text_only": false,            // if true, extracts as a text, all other settings are ignored
        "lines": [],                   // strictly vertical/horizontal line of p_min p_max which splits a row/column
        "columns": {                   // column setup (for each column table has)
          "Ignored0": [          
            false                      // include column = false
          ],
          "src_pin_tag": [
            true,                      
            "="                        // forward fill column by "=" symbol
          ],
          ...
        },
        "overlap_test_roi": null,      // another ROI used for overlap detection. keep null if no overlaps expected
        "expected_num_tables": N,      // if more than N tables detected => will fail
        "on_many_join": true,          // if more than 1 tables => will join them together
        "on_many_no_header": true,     // if joining - will treat 1+ tables as tables with no header line
        "row_offset": 0                // 1st col is detected as a header by default. Can offset here: [-1, +inf)
      }
    },
    "description": "what is this page about",
    "search_name": "Page header in bold, used for page type detection. Use here desired language"   
  },
   ...
}
```

Manual editing can be helpful in all the cases when the tool is just an overkill:
- Usecase 1 - changing the PDF language (assuming the ROIs are the same)
  - just modify `search_name` accordingly for each page
- Usecase 2 - changing attributes name
  - go to `column_setup` of desired table and change names there (only of non-key columns, startion with capital letter). Ensure uniqueness!
- Usecase 3 - too many tables detected: but the table amount is dynamic:
  - make `expected_num_tables` big enough
- Usecase 4 - manual ROI editing.
  - very simple to do, go to pdf editor which shows position of cursor in the pdf page (not in pixels, in points).
  - find starting and ending points of ROI, enter them [start, y start, x end, y end]

# Page Setup Tool

Understanding and filling in this setting is annoying. 

To ease this, a simple CLI tool was written. 

Usage: `uv run -m page_setup_wizard.launcher <pdf_file> [-o <output_file>] [-v]` 

After the tool was launched, it will show a menu with all hardcoded available page types:

<img width="341" alt="image" src="https://github.com/user-attachments/assets/e6363753-95a3-4a76-aca0-68ad14ea1390" />

1. Insert a number of a page type you want to setup
2. Then, insert page number of example page which will be used for setup
3. Insert page name (page header, text, that can be found in bold, used for page type detection)
   - the tool will test that it can detect a page type with text inserted. It will throw an error if it failed
4. Then, one by one, individual table setup will be prompted. First, ROI editor is prompted:
   - Controls:
     - mouse press to start selection
     - mouse release to end selection
     - 't' to "test" ROI - will clear previous test result and perform table extraction. Will show table outline with rows and cols. Table border is purple, table rows are blue. Header row (1st row of a table) can be outlined green. 
     - 'c' will add vertical line as a column divider AT MOUSE POS. Test it by pressing 't' again.
     - when satisfied, press 'enter'
   - Important
     - if table header row can not be detected accurately, just keep it with an excess buffer row, and then adjust it later with header row offset.
5. After you done, if more than 1 table was detected, it will prompt a merging strategy:
```
Detected multiple (2) tables inside ROI
Do you intend to merge them? [y/N]: y      // if your answer is no, extraction will fail, youre doing smth wrong
Do all tables have header row? [y/N]: n
```
6. Then it will prompt if table has overlaps. If you are not sure, keep it disabled - it is very expensive operation.
   - If you definitely know that table has overlaps, you need to select ROI **for overlap detection**
   - select area bigger than the table itself (can be the whole page in theory), but avoid vertical text!
   - do not do 'c' and 't' in this mode - will not affect anything
7. It will show you extracted header columns and number of them. Here you can adjust the header selection:
   - use 'd' to go 1 row down
   - use 'u' to **insert empty row** as a header - current header will be treated as a regular row.
   - use 'y' if you are satisfied with row selection
   - Important! It can not help if amount of columns is bigger than expected - do this at later stage!
8. After that, it will prompt selection of columns, where certain key information is located:
   - Just follow the prompts and insert required info
   ```md
   Detected column names & indexes: 
     1) Object Name
     2) Prop 1
     3) Prop 2
     4) Color
   Select column number which has object color: (here its 4)
   ```
9. Next, it will prompt to edit display names of other columns:
   - **Important!** Names must be unique!
   - E.g. 1:
     - Size - to rename "Prop 1" to "Size"
   - E.g. 2:
     - /i - will "delete" column - its not going to appear anymore
   - E.g. 3: 
     - The column is:
     ``` 
     Prop 1
     24.8m
     =      // implied 24.8m
     =      // implied 24.8m
     ```
     - To forward  fill, enter:
     - `/f= Length`
     - Will rename to Length
     - Want to keep name? Do `/f=`
   ```
   Edit attribute columns: 
           <name> to change attribute name
           empty to keep attribute name
           /i to ignore attribute
           /f<X> <name> to change attribute name & do forward fill by string X
   Edit attribute (column #2) 'Prop 1':
   Enter new attribute name:
   ```
10. When it was done - extraction test is performed automatically. It will try to use new settings to extract the tables. If it succeeds - it will save resulting settings, and move back to main menu. 

You will see `(ready)` label near the setup which is done.

Trying to set it again, it will give 2 options:

```
Settings for type 'connection list' are already set. Do you want to 't'est or 'o'verwrite them?:
```

Test will perform only test, override will prompt whole process again.
   
   
    
     
