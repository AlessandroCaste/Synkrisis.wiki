### A complying model

Synkrisis verifies your model satisfy certain standard.  
This way it ensures to correctly output and trasform it, submitting results to external tools.  
First of all, keep in mind that file and model must _share the same name_.  

Currently, the specification layer verifies the following conditions:  

### Grammar structure has to be respected.  

```
<controls>
<names>
<rules>
<model>
<properties>
```

This means you can't mix different sections. This make code cleaner and more functional.

***
### You can't give the same identifier to entities that belong to the same typeset 

Controls, names, rules, and properties are to be unique.  
This avoids typos, confusion and declaring multiple times the same entities with different properties.  

***
### Controls must be always used with respect to their arity

Arity must be respected in rules and model definition.

***
### All controls must be declared before being used

Your model is expected to be complete.  
Note names can appear for the first time inside the model definition.

***

### Unused controls and names are reported with a warning message

The model will be accepted but..just check if everything's as expected.