### Welcome to the Synkrisis wiki!

Synkrisis is a BRS (bigraphic reactive systems) toolchain designed to be extensible: it supports  and integrates different tools to provide a complete model analysis.  
A detailed explanation of Synkrisis' scope and inner working can be found here: 
https://www.politesi.polimi.it/handle/10589/149876.  
Here you will find quicker resources on how to actually handle the tool itself.

## The toolchain
Synkrisis behavior can be split into two main phases: 
1. Static Analysis, that deals with syntax checking and model translation
2. Dynamic Analysis, that deals with bigraph exporting to external interpreters and streamlining of subsequent results
  
A BRS specifies a bigraphical structure and a set of reactions tasked to change it: by progressively reconfiguring nodes and links, a series of states is produced. It may be better understood by thinking of the similar graph rewriting techniques.  
The final result is a doubly labeled transition system (DLTS) representing the dynamical behaviour of our entities.  

### Static Analysis 
***
Synkrisis provides a unique, standardized bigraphical representation; it's been inspired by the BigMC model checker own syntax and is a stricter and lighter version of it.
You may find sample Synkrisis models in the jupyter notebook or, naturally, in this very repo ('src/test/java/models').  
Synkrisis' model syntax constitutes an indipendent specification layer that easily allows to plug-in external checkers and pre-emptively type check model definitions. 

[Synkrisis Syntax](https://github.com/AlessandroCaste/Synkrisis/wiki/Synkrisis-Syntax)  
[Specification Layer: relevant checks](https://github.com/AlessandroCaste/Synkrisis/wiki/Specification-Layer)

### Dynamic Analysis
***
WIP
   

