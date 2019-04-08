Synkrisis syntax aims to be light and accessible.
Any model checker that wishes to integrate with Synkrisis can exploit the constructs we detail here.
Syntax represents an updated, stricter version of the one found in [bigmc](https://github.com/bigmc/bigmc).
Structure is the following:

controls
names
rules
model specification
additional properties

You can write multiple rules and properties statements.
With the exception of model specification itself all sections can be omitted.
Note that spacing does not matter and ';' gets simply discarded by the parser.

Single-Line comments are introduced by '#'
Multi-Line comments are encapsuled between /* [TEXT] */

## Controls
In a bigraph, every node is assigned a control. Each control may have a number of ports, that is, its arity.
A "controls" statements enclose all controls of the models and has the following structure: 
```
controls:
     (active | passive) IDENTIFIER ARITY
``` 

If a controls statement is present you have to specify at least a control.
Note going forward: 
IDENTIFIER : The typical variable identifier that can't begin with a number ('x', 'Foo')
You can't have two controls,names,rules,properties sharing the same identifier, but you can have repeted identifiers in different sets (a control and a rule sharing the same name). 
This latter case generates a warning, but the model is considered fine.
ARITY : a natural integer.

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
You can have many rules!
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

The body of both rules and models use a term language specified this way:

T ::= K.T
T ::= T | T  
T ::= T || T  
T ::= $n   
T ::= K T ::= nil
K ::= k[names] K ::= k
names ::= n , names names ::= n
n ::= [a-zA-Z][a-zA-Z0-9]* n ::= The construct $NUMBER is a _hole_


