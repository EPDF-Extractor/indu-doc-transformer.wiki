Focus AMl export as the one required (by itself is an XML with certain rules)

AML document:
- 4 structures
  - functional (only objects with functional separators are here)
  - Locational - (same )
  - may be more
  - ECAD - full tree of objects (attributes are all here (?? verify it))
  - APC - PLC info - leave out
- ID - just unique id of item
- DiamondID - same for all mentions of item, same across exports
- IE = internal element
- AttributeName - look for artikelbeschreibung
- Pins?

Other
- RoutingTrack - for now just an attribute
- Mark a problem on page X if could not extract
- popup after extraction + warning signs
- where attributes go

Meeting times:
- 30.09 1PM
- 07.10 1PM

Tasks
- add page ref & PDF view
- make page processor multithreaddd (god is a single point of access)
- make aml export
- 


AML questions:
- line 134 has prefix - but written as . - -MA11.BG10
- RefSemantic what is CorrespondingAttributePath
- Line 157 IE with name which has not prefixes - what is that
- Line 182 IE Function& - what is that - 
- ConnPoint& IE is inside Function& - why 
- line 358 how to understand Connection&
- ConnectionPoint Name - how to get?
- ConnectionPoint ID - what it is?
- IDK what are two elements called Function wrapping ConnectionPoint and Connection
