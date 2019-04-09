## Overview

Synkrisis syntax aims to be light and accessible.
Any model checker that wishes to integrate with Synkrisis can exploit the constructs we detail here.
Syntax represents an updated, stricter version of the one found in [bigmc](https://github.com/bigmc/bigmc).
Structure is the following:

<controls>
<names>
<rules>
<model specification>
<additional properties>

You can write multiple rules and properties statements.
With the exception of model specification itself all sections can be omitted.
Note that spacing does not matter and ';' gets simply discarded by the parser.

Single-Line comments are introduced by '#'  
Multi-Line comments are encapsuled between /* [TEXT] */  

Synkrisis as of now accepts .txt and .bigraph files.  
**Note:** code in this page refers to the 'airport.bigraph' you can find as a sample in the repo.
## Controls
In a bigraph, every node is assigned a control. Each control may have a number of ports, that is, its arity.
A "controls" statements enclose all controls of the models and has the following structure: 
```
controls:
     (active | passive) IDENTIFIER integer
``` 

If a controls statement is present you have to specify at least a control.  
The integer stands for control's arity.  
  
**Note going forward:**    
IDENTIFIER : The typical variable identifier that can't begin with a number ('x', 'Foo')  
You can't have two controls,names,rules,properties sharing the same identifier, but you can have repeted identifiers in different sets (a control and a rule sharing the same name).  
Properties can share names with rules without raising errors.  
This latter case generates a warning, but the model is considered fine.  
  

_Example_
```
controls:
	active Landside  0
	active Airside   0
	active Zone      2
``` 


## Names
Names serve the purpose of defining connection points and may be present in 'links'.  
A 'names' statement has the following structure:  

```
names:  
          (outer/inner) IDENTIFIER
```

_Example:_
```
names:  
        # Some flights
	outer SK100
	outer SK101
	outer SK102
``` 


## Rules
Reaction rules are the essential engine of bigraphical reaction systems and specify how our model should transform.  
You can have many rules! Variables are preceded by the AT ('@') symbol.  
Rules follow this structure:  

```
rule IDENTIFIER = rule_body
``` 

_Example_
 ```
# Rule that allow passengers to move through the airport
rule movementAirport =
	Zone[@w,@x].(Pax[@y] | $0) || Zone[@x,@z].$1 -> 
	Zone[@w,@x].$0 || Zone[@x,@z].(Pax[@y] | $1)
``` 

rule_body respects the 'term language'.


## Model
The model is the starting configuration of our bigraph.  
**Name model and file name must be the same!**

```
model IDENTIFIER = model_body
``` 

_Example_
 ```
model airport2 =

Landside.(
	Zone[-,CheckIn].(Pax[Bob] | Pax[Joe] | Pax[Jane] | Pax[Mary]) | 
	Zone[CheckIn,Security]
) | 
Airside.(
	Zone[Security,DutyFree] | 
	Zone[DutyFree,GateLounge] |
	Zone[GateLounge,Boarding]
) |
Gates.(
	Gate[SK100] | 
	Gate[SK102] |
	Gate[SK101]
) | DB.(
	PaxRecord[Joe,SK100] |
	PaxRecord[Bob,SK101] |
    PaxRecord[Jane,SK100]
)
``` 

The model_body respects the 'term language'.
Note that no variables ('@') can be specified in models.  
## Properties
Properties specify special condition the model must satisfy at any step during state generation.
There can be multiple properties and are specified in the following way:
 
```
property IDENTIFIER = property_body
``` 
_Example_ 
```
property finished = !empty()
``` 

The property_body respect the 'property language'.

## Term Language

T ::= K.T  
T ::= T | T  
T ::= T || T  
T ::= $n   
T ::= K  
T ::= nil  
K ::= k[names]  
K ::= k  
  
names ::= n , names   
names ::= n  

n ::= [a-zA-Z][a-zA-Z0-9]*   
n ::= -  
n ::= @[a-zA-Z][a-zA-Z0-9]*   

_____________________________

Bigraph formalisms:

.    : nesting  
|    : parallel region  
||   : top-level parallel region  
[]   : links  
$n   : bigraph hole  
nil  : empty node  
    -    : unlinked  

Of course, n may cover controls and names already defined.    


## Property Language

P ::= B && B  
P ::= B || B  
P ::= !B  
  
B ::= E == E  
B ::= E != E  
B ::= E <= E  
B ::= E >= E  
B ::= E < E  
B ::= E > E  
  
E ::= predicate(parameters)  
E ::= integer literal  

____________________________
Here usual boolean predicates are used.  
predicates may be something along the lines of empty(), terminal(), matches(t) as specified in bigmc syntax.