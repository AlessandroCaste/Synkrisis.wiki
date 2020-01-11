## Overview

Synkrisis syntax aims to be light and accessible, and represents an updated, stricter version of the one found in [bigmc](https://github.com/bigmc/bigmc).  
Structure is the following:  

`controls`  
`names`  
`rules`  
`model specification` 
`markers`  
`spot-properties`  
`external properties`  

You can write multiple rules and markers statements.
Please note that with the sole exception of model specification itself all sections can be omitted.
Spacing does not matter and ';' gets simply discarded by the parser.

Single-Line comments are introduced by '#'  
Multi-Line comments are encapsuled /* like in c/Java */  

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
## Markers
Makers are tasked to mark (you guessed it) the state of the labeled transition system, producing a doubly labeled transition system. States are extremely valuable since they allow us to verify whether the model has satisfied some particular conditions, usually specific node configurations.
There can be multiple markers and they are specified in the following way:
 
```
marker IDENTIFIER = marker_body
``` 
_Example_ 
```
marker finished =  matches(A.B)
``` 
That is, a state is marked as 'finished' when the A.B bigraphical structure can be found inside it.
The markers follows a 'term language'.  

## Spot-properties
Spot-properties refer to the Spot LTL, ω-automata manipulation and model checking library.  
Together with the 'external properties' section, it is separated from the rest of the model by a 'properties:' keyword and allows for the definition of spot acceptance states through the 'acc-name' and 'Acceptance' Spot keywords. 
Note that the syntax is borrowed directly from Spot's own, but the arguments can be Synkrisis markers!  


_Example_
```
properties:
    SPOT-ACCEPTANCE =
        acc-name: generalized-co-Buchi 3
        Acceptance: 3 Fin(objective_met) | Fin(!he_forgot_the_pager) | Fin(nursestation_meeting)``` 
```
Here we defined a generalized-co-Buchi acceptance made of 3 states.  

## External Properties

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

n usually covers controls and names already defined.    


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
Predicates are akin to empty(), terminal(), matches(t) as specified in bigmc syntax.