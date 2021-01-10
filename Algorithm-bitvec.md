The solver in the [bitvec](https://github.com/akinanop/mvl-solver/tree/master/bitvec) folder uses a different literal representation than the solver in [src](https://github.com/akinanop/mvl-solver/tree/master/src). With the literal representation the algorithm changes as well. This page focuses on the differences between the bitvec solver and the solver in src. For a more detailed description of the algorithms see the [Algorithm](https://github.com/akinanop/mvl-solver/wiki/Algorithm) page for the solver in src.

# Literal representation
The solver in src uses a triple (var, equals, val) as a literal where var and val are integers. Var is the variable and val is the domain value. Equals is a boolean. If equals is true, the literal is `var=val`. If equals is false, the literal is `var!=val`. The representation of the variable assignments is also different. The solver in src represents the current assignment with an integer array with the length of the domain size. If a domain value is assigned true, the corresponding array cell contains 1, if the value is assigned false it contains -1. If the value is unassigned the array contains 0 at that position.

The solver in bitvec uses a pair (var, vals) as a literal where var is the variable id and vals is a bit vector describing which domain values the literal allows. Variable assignments are represented with bit vectors as well. The bit vector contains a 1 at every position where the corresponding domain value is not assigned false. The least significant bit stands for the domain value 0. The bit vector can be longer than the domain size, then the leading bits are 0.

Example for clause representation where all variables have a domain size of 6, that means the values from 0 to 5 are allowed:

Clause in src:
```
1=0 v 1=2 v 1=3 v 1=5 v 2=1 v 2=3 v 2=4 v 3!=2
Clause length: 8

```

The same clause in bitvec solver:
```
1=0000101101 v 2=0000011010 v 3=0000111101
Clause length: 3

```
In the bitvec solver the clause length is equal to the number of variables in the clause.


Example for assignment representation where all variables again have a domain size of 6:

Assignment in src:
```
Variable 1:
ATOMASSIGN = 0 0 -1 -1 -1 0

Variable 2:
ATOMASSIGN = -1 1 -1 -1 -1 -1

Variable 3:
ATOMASSIGN = -1 -1 0 0 -1 -1

```

The same assignment in bitvec solver:
```
Variable 1:
CURRENT_DOMAIN = 0000110001

Variable 2:
CURRENT_DOMAIN = 0000010000

Variable 3:
CURRENT_DOMAIN = 0000001100

```
## Literal/Domain relationships
With that, literal and current domain relationships can be checked with logical operations.
The symbols &, | and ~ stand for bitwise logical AND, OR and NOT and 0 stands for a bit vector where all bits are set to 0.

* falsifies(var1=vals1, var2=vals2):
  There cannot be an interpretation that satisfies both literals.
  ```
  var1 == var2
  AND
  (vals1 & vals2) == 0
  ```

* isSuperset(vals1, vals2):
  Every bit of vals2 that has the value 1 is also set to 1 in vals1. When isSuperset(vals1, vals2) is true, then `var=vals2` implies `var=vals1`.
  ```
  (~vals1 & vals2) == 0
  ```

The checks whether a literal is satisfied, unassigned or falsified work as follows:

* satisfied(var=vals):
  The current domain of the variable does not allow any value that is not allowed by vals.
  ```
  isSuperset(var.CURRENT_DOMAIN, vals)
  ```

* falsified(var=vals):
  The current domain of the variable does not allow any value that is allowed by vals.
  ```
  falsifies(var=var.CURRENT_DOMAIN, var=vals)
  ```

* unassigned(var=vals):
  The literal is neither satisfied nor falsified.
  ```
  satisfied(var=vals) OR falsified(var=vals) == false
  ```

# Algorithm

The bitvec solver uses non-chronological backtracking and watched literals together with the VSIDS heuristic. The main algorithm works exactly the same as the algorithm of the solver in src. Only the algorithm details change. For a description of the main procedure look in [Algorithm](https://github.com/akinanop/mvl-solver/wiki/Algorithm). This page focuses on the differences between the solver in src and the solver in bitvec.

## Data structures

### Formula

* Header file: bitvec/Formula.h
* Implementation file: bitvec/Formula.cc

The Formula class uses almost the same data structures as the solver in src. The only difference is that this solver uses `int ATOMINDEX` instead of `vector <Literal> DECSTACK`. The solver in src uses DECSTACK to get an index for literal ordering and to generate the reason clause if the reason of a literal is -1 (decision reason). The bitvec solver does not have a reason -1, that means it is sufficient to store a counter of active assignments. The other data structures of the Formula class are the same as for the solver in src and not described here.

### Variable

* Header file: bitvec/Variable.h
* Implementation file: bitvec/Variable.cc

VAR, DOMAINSIZE and VSIDS_SCORE work the same as in the src solver. They contain the variable id, the size of the original variable domain and the literal score for VSIDS.
CURRENT_DOMAIN contains the current assignment. It is a bit vector as explained above.
VARRECORD is again a struct to store a linked list of clause ids. VARREC is a list of all clause ids that watch a literal belonging to the variable. The solver in src uses two arrays of VARRECORD lists to store a list for every domain value and positive and negative literals, the bitvec solver only uses a single list per variable.

The IGNode struct is only used by the bitvec solver. It stores an implication graph node. To store the implication graph the solver uses an array of IGNodes. The solver adds an IGNode for every assignment that is done. The src solver uses the arrays ATOMLEVEL, ATOMINDEX and CLAUSEID to store the implication graph information for every domain value. The bitvec solver cannot store information per domain value without having to iterate over every domain value, so it uses the IGNode struct instead. An IGNode stores index for ATOMINDEX, level for ATOMLEVEL and reason for CLAUSEID. The values field stores which domain values have changed with the corresponding assignment. When a literal `var=vals` has to be propagated, the solver creates an IGNode where `values=var.CURRENT_DOMAIN&~vals`. In this case var.CURRENT_DOMAIN is the variable domain before the literal is propagated.




```
struct VARRECORD
{
  //c_num = clause number
  int c_num;
  //next = link to next element
  VARRECORD * next;
  //next = link to previous element
  VARRECORD * prev;
};

struct IGNode
{
	int index;
	int level;
	int reason;
	bitset<MAX_DOMAIN> values;

	IGNode(int ind, int lev, int reas, bitset<MAX_DOMAIN> vals) {
		index=ind;
		level=lev;
		reason=reas;
		values=vals;
	}
};

  int VAR;
  bitset<MAX_DOMAIN> CURRENT_DOMAIN;
  int DOMAINSIZE;
  double * VSIDS_SCORE;
  vector< IGNode > graphNodes;
  VARRECORD * VARREC;
```

### Clause

* Header file: bitvec/Clause.h
* Implementation file: bitvec/Clause.cc

The clause class is very similar to the Clause class in src. It only needs to store the literals of the clause and the watched literals because the bookkeeping approach for unit and conflict detection is not implemented here.

```
  vector <Literal> ATOM_LIST;
  Literal WATCHED[2];
```

### Literal

* Header file: bitvec/Literal.h

As explained above, the literals in bitvec have a variable id VAR and a bit vector VALS that contains the allowed values. `MAX_DOMAIN` is a macro that is defined in Literal.h, it sets the length of the used bitset type and has to be greater than or equal to the maximum domain size.

```
  int VAR;
  bitset<MAX_DOMAIN> VALS;
```


## Formula import

Importing the formula works exactly the same as for the solver in src and is not described here. The only difference is how literals are added to a clause. Every clause can only have one literal per variable. Whenever a new literal is added, the solver iterates over the clause to look for a literal with the same variable. If such a literal exists, the solver uses logical OR to calculate the new value set. If no such literal exists, the solver adds the new literal.

```
Add literal a=b to a clause C:
	Create a bitset vals and set the bit with index b to 1, all other bits are 0
	For every literal lit of C
		If lit.VAR == a
			lit.VALS = lit.VALS | vals
	If C does not have a literal with the same variable
		Add a new literal a=vals to C
```

```
Add literal a!=b to a clause C:
	Create a bitset vals and set it to CURRENT_DOMAIN of the variable a
	Set the bit of vals with index b to 0
	For every literal lit of C
		If lit.VAR == a
			lit.VALS = lit.VALS | vals
	If C does not have a literal with the same variable
		Add a new literal a=vals to C
```



## Propagation


### Unit propagation

The main procedure of unit propagation is the same as for the solver in src. Only the propagation of a literal is different.

```
WatchedUnitPropagation()
	While UNITLIST is not empty and CONFLICT is false
		Take a clause c from UNITLIST
		Set UNITCLAUSE to c
		If c->WATCHED[0] is unassigned
			watchedReduceTheory(c->WATCHED[0])
		Else if c has more than one literal and c->WATCHED[1] is unassigned
			watchedReduceTheory(c->WATCHED[1])
```

### Literal propagation

Literal propagation is handled differently with bit vector literals. The literals are of the form (var,vals), so the solver needs to store information for the variable and not for the domain value of a variable. That means the watched lists, those are the lists that contain the clause ids of the clauses that watch a literal, need to contain the clause ids of all clauses that watch the variable of the literal. Due to that, the watched lists of the bitvec solver are longer than the watched lists of the solver in src and the bitvec solver needs to iterate over more clauses during propagation.
Another difference is the implication graph. The solver in src stores the reason for every assignment in VARLIST[val]->CLAUSEID[val]. The bitvec solver cannot do that without additional effort, so it stores a vector of IGNode objects for every variable.

```
watchedReduceTheory(Literal lit)
	change = VARLIST[lit.VAR]->CURRENT_DOMAIN & ~lit.VALS
	If change is not 0
		ATOMINDEX++
		Create an IGNode with index=ATOMINDEX, level=LEVEL, reason=UNITCLAUSE, values=change
		Add the IGNode to VARLIST[lit.VAR]->graphNodes
		VARLIST[lit.VAR]->CURRENT_DOMAIN = VARLIST[lit.VAR]->CURRENT_DOMAIN & lit.VALS
		watchedUpdateVar(lit.VAR)

watchedUpdateVar(int var)
	For every clause C that watches a literal with variable var
		If C->WATCHED[0] is not satisfied
			If C->WATCHED[1] is satisfied
				Swap C->WATCHED[0] and C->WATCHED[1]
			Else
				If C->WATCHED[1].VAR == var
					Swap C->WATCHED[0] and C->WATCHED[1]
				If C->WATCHED[0] is falsified
					SwapPointer(C)

SwapPointer(C)
	unitClause = true
	If C->WATCHED[1] is unassigned
		For every literal lit in C
			If lit is not falsified and lit.VAR != C->WATCHED[1].VAR
				Remove C from watched list of C->WATCHED[0].VAR
				C->WATCHED[0] = lit
				Add C to watched list of lit.VAR
				unitClause = false
				break;
	Else
		CONFLICT = true
		CONFLICTCLAUSE = C
	If unitClause is true
		Add C to UNITLIST
```

## Conflict handling

The solver uses non-chronological backtracking. That means it learns a clause on every conflict and can then undo one or more decisions. Non-chronological backtracking is described in the [non-chronological backtracking section](https://github.com/akinanop/mvl-solver/wiki/Conflict-handling#non-chronological-backtracking) of the solver in src.


```
handleConflict:
	If LEVEL == 0 // If the conflict occurred at level 0
		return UNSAT
	Clause learned = analyzeConflict(CLAUSELIST[CONFLICTINGCLAUSE])
	If learned has more than one literal
		LEVEL = VARLIST[learned->WATCHED[1].VAR]->getIGNode(learned->WATCHED[1].VALS).level;
	Else
		LEVEL = 0
	CONFLICT = false
	watchedUndoTheory(LEVEL)
	Clear UNITLIST
	Add the learned clause to UNITLIST
```

The solver backtracks to the level of the second most recently falsified literal. That is learned->WATCHED[1]. `VARLIST[learned->WATCHED[1].VAR]->getIGNode(learned->WATCHED[1].VALS)` returns the newest implication graph node of learned->WATCHED[1].VAR that assigned a domain value that occurs in learned->WATCHED[1].VALS to false. The level of that IGNode is the level of learned->WATCHED[1].


The resolution method of the bitvec solver is equivalent to the resolution used by the solver [CAMA](https://github.com/akinanop/mvl-solver/wiki/Other-solvers#cama) but the used algorithm is less efficient. The resolution is done with regard to a variable and gives slightly stronger clauses than the resolution used by the solver in src. From both clauses the literals with a different variable than the resolution variable are linked with OR in the resolved clause, the literals with the resolution variable are linked with AND and added to the resolved clause. 

Examples:
```
Resolution variable: 3
C_1: 1=1 v 2=2 v 2=3 v 3=0 v 3=1
C_1: 1=00010 v 2=01100 v 3=00011
C_2: 1=0 v 2=2 v 2=4 v 3!=0
C_2: 1=00001 v 2=10100 v 3=11110

Resolved clause: 
1=0 v 1=1 v 2=2 v 2=3 v 2=4 v 3=1
1=00011 v 2=11100 v 3=00010
```

```
Resolution variable: 3
C_1: 1=1 v 2=2 v 2=3 v 3=0 v 3=1 v 3=3
C_1: 1=00010 v 2=01100 v 3=01011
C_2: 1=0 v 2=2 v 2=4 v 3=1 v 3=2
C_2: 1=00001 v 2=10100 v 3=00110

Resolved clause:
1=0 v 1=1 v 2=2 v 2=3 v 2=4 v 3=1
1=00011 v 2=11100 v 3=00010
```

Conflict analysis works similar as in src. The main differences are the implication graph and that assignments can only be caused by other clauses. There is no entailment or decision reason.

```
analyzeConflict(Clause C)
	If C has only one literal assigned on the current decision level
		learnClause(C)
		Return C
	Set lastFalse to C->WATCHED[0]
	r_id = VARLIST[lastFalse.VAR]->getIGNode(lastFalse.VALS).reason
	reason = CLAUSELIST[r_id]
	// Resolution is performed on C and reason with regard to the variable of lastFalse
	resolvent = resolve(C,lastFalse,reason)
	assignWatched(resolvent)
	
	// The solver recursively resolves until analyzeConflict gets a clause with only one literal assigned on the current decision level
	Return analyzeConflict(resolvent)
```

```
learnClause(Clause C)
	Add C to CLAUSELIST
	Add the CLAUSELIST index of C to the watched list of C->WATCHED[0] 
	Add the CLAUSELIST index of C to the watched list of C->WATCHED[1]
```

If VSIDS is used, `learnClause` also updates the VSIDS score of the literals in the clause.

The function `getIGNode` in the Variable class is used to find the implication graph information for a bitset. It returns the newest implication graph entry that has common values with the given bitset.
```
getIGNode(bitset<MAX_DOMAIN> values)
	For every IGNode node in graphNodes starting with the newest nodes
		If (node.values & values) != 0
			return node
	return IGNode(-1,-1,-1,values)
```
The function `resolve` performs resolution.
```
resolve(Clause C, Literal lastFalse, Clause reason)
	Create a new empty clause resolvent
	For every literal lit in C
		If lit.VAR != lastFalse.VAR
			Add lit to resolvent
	For every literal lit in reason
		If lit.VAR != lastFalse.VAR
			Add lit to resolvent
		Else
			Calculate res=lastFalse.VALS & lit.VALS
			If res is not empty
				Add a new literal with VAR=lit.VAR and VALS=res to resolvent
	Return resolvent
```

The solver adds the literals in a way that every clause has at most one literal per variable. If the variable of a literal that has to be added already exists in a clause, the solver links both value sets with OR instead of adding a new literal.


`assignWatched` iterates over the clause to find the two literals with the highest decision index. The decision index for a literal lit is `VARLIST[lit.VAR] -> getIGNode(lit.VALS).index`. C->WATCHED[0] is set to the literal with the highest index and C->WATCHED[1] is set to the literal with the second highest index.


### Undo decisions
The function `watchedUndoTheory` removes all assignments that were assigned at a higher decision level than the parameter level. It looks at the implication graph nodes for every variable. When a graph node has to be removed, the values that were forbidden by the graph node assignment are added with logical OR to CURRENT_DOMAIN of the variable.  The counter for active assignments ATOMINDEX is decremented for every removed graph node.

```
watchedUndoTheory(int level)
	For every variable
		While VARLIST[i]->graphNodes is not empty and the newest node n has n.level > level
			Set VARLIST[i]->CURRENT_DOMAIN to VARLIST[i]->CURRENT_DOMAIN | VARLIST[i]->n.values
			Remove the newest element from VARLIST[i]->graphNodes
			ATOMINDEX--;
```


## Decision heuristic

The implemented heuristics are a lazy heuristic and the VSIDS heuristic.

### Lazy heuristic

The implemented lazy heuristic iterates over all clauses until it finds a watched literal that is not assigned. `lazyWatchedChooseLiteral` is only called when there are no unit clauses available, that means all clauses either have a satisfied watched literal or both watched literals are unassigned. Because of that it is sufficient to look at one watched literal per clause.

```
lazyWatchedChooseLiteral()
	For every clause C in CLAUSELIST
		If C->WATCHED[0] is unassigned
			Return C->WATCHED[0]
```

### VSIDS heuristic
The solver can use the VSIDS heuristic for choosing the next decision literal. The bitvec solver chooses a variable and a corresponding domain value and sets the variable value to that value. For example if the solver chooses variable 1 and value 3, the literal `1=0000001000` is propagated. To choose a domain value the solver needs to store information for every domain value separately, that means when a clause is learned the solver needs to iterate over all domain values for every variable contained in the clause. Since there are no negative literals, it is enough to store a VSIDS_SCORE counter for every (var,val) pair. There is no VSIDS_SCORE_NEG.

The fields have to be updated at the following algorithm parts:

In `BuildFormula(CommandLine* cline)` for every parsed clause C:
```
	For every literal lit in C
		For every domain value val of lit.VAR
			If lit.VALS[val] == 1
				VARLIST[lit.VAR]->VSIDS_SCORE[val]++
```

In `learnClause(Clause clause)`:
```
	For every literal lit in clause
		For every domain value val of lit.VAR
			If lit.VALS[val] == 1
				VARLIST[lit.VAR]->VSIDS_SCORE[val]++
	For every pair (var,val) where var is a variable and val is in domain of var
		VARLIST[var]->VSIDS_SCORE[val] /= 2
```
The `chooseLiteralVSIDS` function returns the literal for the next guess:
```
chooseLiteralVSIDS()
	Return the literal equivalent to `var=val` where VARLIST[var]->VSIDS_SCORE[val] is highest

```

# Summary

The code in bitvec is simpler than the code of the src solver because it is not necessary to differentiate between positive and negative literals. Conflict handling gets simpler because the only possible reason for an assignment is unit propagation.

The downside of the bit vector representation is that the solver cannot efficiently store information per domain value. To store information per domain value the solver would need to iterate over the domain values and with that it would lose the main advantage of using bit vectors. The effect of only storing information per variable is that the watched lists are longer. The implication graph also gets more complicated because it needs a different data structure to store the effect of every assignment.