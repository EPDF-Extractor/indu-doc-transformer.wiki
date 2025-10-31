# Meeting
- 20.10 3 - 4 PM

## Agenda
#### Topic 0 - Organization Stuff
#### Topic 1 - Page Configuration Tool
- Dynamic extraction setup tool
How to add a table (current version)
#### Topic 2 - Plugin based Architecture for reuse 
#### Topic 3 - Highlighting Targets
#### Topic 4 - Documentations
- Query Search Language documentation
#### Topic 5 - Open Discussion

## Decisions
- document db representation plugin and how to use it
- prepare meeting with EPlan experts
- attributes are only inside ECAD tree => make AML pluigin extensable
- page setup wizard documentation
- architecture documentation - iterations for:
  - plugin architecture
  - manager stuff
  - ui
- Meeting with EPlan experts announced

# Meeting
- 24.10 1 - 2 PM
## Agenda
 • Architecture overview
 • PDF extraction challenges
 • Core data structure
 • How we understand AML structure
 • What we do not understand
 • Demonstration of current progress

## Discussion
- Drawings are key information 
- write clearly about architectural distinction between Links & Conbnections
- = aspect can be empty if cable, but overall do not need infere empty aspects
- APC tree impossible - not enough info in the sample doc

## Decisions
- Focus save to DB feature
- do e2e tests
- write documentation
- test the tool against requirements list
- wrap up

# Meeting 30.10

- create a single document with all links
- write tests
    - <s>Integration? </s>
    - E2E?
    - Blackbox stuff?

- write code documentation
- ADD architecture 
  - finalize iteration order
  - add ite for plugins
  - update ite2 and ite3 
  - update DB structure
- architecture to file mapping
- architecture overview (all latest stuff)
  - <s>architecture component connector stuff</s>
  - <s>Central repository style</s>
  - builders (pipe&filter, details)
  - <s>deployment view</s>
- Infrastructure section
  - CI/CD structure
- PM stuff - add complexity and time constr??

- <s>email Tina with finalization info</s>
- Ask Jan for his github email to grant access

