# Introduction

## Overview
AML builder has been created in the context of limited information available.
All necessary architectural decisions to continue development can be found [here](https://github.com/EPDF-Extractor/indu-doc-transformer/wiki/ADD-Iteration-%235-‐-building-AML)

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
 




