# Introduction

## Overview
AML file is created based on internal representation, which is accessed through `God` class.
After PDFs were processed, all elements were extracted and adjusted, AMLBuilder plugin can be called.
AML file has following primitives:
- CAEXFile 
- InstanceHierarchy 
- InternalElement 
- Attribute
- ExternalInterface
- InternalLink
However, after PDF is processed, it has following primitives, which must be mapped to AML primitives:
- XTarget -> InternalElement (but it must also contatin all connection points and connections inside)
- Pin (connection point) -> InternalElement + ExternalInterface
- Link -> InternalElement + 2*ExternalInterface + InternalLink
- Attribute -> Attribute
XTarget after it parsed does not include its connection points and connections => do preprocessing first
Thus, AMLBuilder process has 2 stages:
1. Preprocessing
2. AML-Building. 

## AML Abstractions:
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

## AML Builder
Is a concrete implementation of AML abstractions. Here all modifications/additions must go. 
Two main concepts:
- InternalAspect (based on Aspect)
- InternalXTarget (based on XTarget)
All are Internal Elements after serialization.
Their differences are: 
- InternalXTarget can hold connections and connection points
- InternalXTarget has ...OrientedReferenceDesignation (tag part related to speciefic aspect)
- InternalXTarget is created earlier that it can be populated with links and 

## Current AML structure implemented based on available materials
<img width="1564" alt="image" src="https://github.com/user-attachments/assets/405295a5-48c9-43ae-adc7-def7b20b2ea9" />

# How to Customize?
There are few points of customization:
1. Writing custom `build_tree` function. InstanceHierarchy by itself does not enforce any rules on the tree, only that root `TreeNode` has `item=None`, and `TreeNode` accepts only InternalElement objects (based on `InternalElementBase`)
2. Writing custom object based on any of abstractions to replace original behavior.
3. Modifying existing concrete objects to get custom behavior
4. Writing custom preprocessing logic. Might be the case for tree with custom behavior.

### E.g. 1: Adding custom tree - contains only XTargets with PLC attributes:
```
# Requires only custom preprocessing:
xtarget_lookup = {guid, xt for guid, xt in self.god.xtargets.items() 
    if any(isinstance(attr, PLCAddressAttribute) for attr in conn.through.attributes)}
# Build tree as normal
```
 




