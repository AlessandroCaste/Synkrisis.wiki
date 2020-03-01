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
Synkrisis standardized model is then tasked to interface with external tools.  
There are two kinds of such tools: 
* BRSI: Bigraphical Reactive System Interpreters, that produce a Doubly-Labeled transition system (DLTS) from our starting specification
* Model Checkers, the final target of our toolchain, in order to validate bigraphical models through existing software  

Note that in order to provide a meaningful and powerful integration with external model checkers we expect BRSI to be able to output not only an edge-labeled transition system, but also to mark states according to some propositional properties.  
Currently, Synkrisis runs on:

BigMC (the Bigraphical Model Checker) as Bigraphical Reaction System Interpreter, outputting transition graphs
(https://github.com/AlessandroCaste/bigmc)

And it allows exporting to the following model checkers:

SPOT model checker, HOA format (https://spot.lrde.epita.fr/)
PRISM model checker (https://www.prismmodelchecker.org/)

Details on how these interactions work require some basic level understanding of these tools, and are easily illustrated by the sample cases provided in the documentation and in the thesis.  