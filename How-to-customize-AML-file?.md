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

## AML Builder

# How to Customize?


