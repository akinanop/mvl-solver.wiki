The solver in the bitvec folder uses a different literal representation than the solver in src. With the literal representation the algorithms change as well.

The solver in src uses a triple (var, equals, val) as a literal where var and val are integers. Var is the variable and val is the domain value. Equals is a boolean. If equals is true the literal is var=val, if equals is false the literal is var!=val. The representation of the variable assignments is also different. The solver in src represents the current assignment with an integer array with the length of the domain size. If a domain value is assigned true the corresponding array cell contains 1, if the value is assigned false it contains -1. If the value is unassigned the array contains 0 at that position.

The solver in bitvec uses a pair (var, vals) as a literal where var is the variable id and vals is a bitvector describing which domain values the literal allows. Variable assignments are represented with bitvectors as well. The bitvector contains a 1 at every position where the corresponding domain value is not assigned false. The least significant bit stands for the domain value 0. The bitvector can be longer than the domain size, then the leading bits are 0.

Example for clause representation:
In this example all variables have a domain size of 6, that means the values from 0 to 5 are allowed.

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


Example for assignment representation:
In this example all variables again have a domain size of 6.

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

With that literal and domain representation the checks whether a literal is satisfied, unassigned or falsified work as follows:
&, || and ~ are the symbols for logical AND, OR and NOT.

satisfied(var=vals):
The current domain of the variable does not allow any value that is not allowed by vals.
```
(var.CURRENT_DOMAIN & ~(vals)) == 0
```

falsified(var=vals):
The current domain of the variable does not allow any value that is allowed by vals.
```
(var.CURRENT_DOMAIN & vals) == 0
```

unassigned(var=vals):
The literal is neither satisfied nor falsified.
```
satisfied(var=vals) || falsified(var=vals) == false
```


# Algorithm

The bitvec solver uses non-chronological backtracking and watched literals together with the VSIDS heuristic. The main algorithm works exactly the same as the algorithm of the solver in src. Only the algorithm details change. For a description of the main procedure look in [Algorithm]. This page focuses on the differences between the solver in src and the solver in bitvec.

## Datastructures

### Formula
The Formula class uses the same datastructures as the solver in src. It is not described here.

### Variable
VAR, DOMAINSIZE and VSIDS_SCORE work the same as in the src solver. They contain the variable number, the size of the original variable domain and the literal score for VSIDS.
CURRENT_DOMAIN contains the current assignment. It is a bitvector as explained above.
VARRECORD is again a struct to store a linked list of clause ids. VARREC is a list of all clause ids that watch a literal belonging to the variable. The solver in src uses two arrays of VARRECORD lists to store a list for every domain value and positive and negative literals, the bitvec solver only uses a single list per variable.

The IGNode struct is only used by the bitvec solver. It stores an implication graph node. To store the implication graph the solver uses an array of IGNodes. The solver adds an IGNode for every assignment that is done. The src solver uses the arrays ATOMLEVEL, ATOMINDEX and CLAUSEID to store the implication graph information for every domain value. The bitvec solver cannot store information per domain value without having to iterate over every domain value, so it uses the IGNode struct instead. An IGNode stores index for ATOMINDEX, level for ATOMLEVEL and reason for CLAUSEID. The values field stores which domain values have changed with the corresponding assignment.


```
struct VARRECORD
{
  //c_num = clause number
  int c_num;
  //next = link to next element
  VARRECORD * next;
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
The clause class is very similar to the Clause class in src. It only needs to store the literals of the clause and the watched literals because the bookkeeping approach for unit and conflict detection is not implemented here.

```
  vector <Literal> ATOM_LIST;
  Literal WATCHED[2];
```
  
### Literal
As explained above the literals in bitvec have a variable number VAR and a bitvector VALS that contains the allowed values. `MAX_DOMAIN` is a macro that is defined in Literal.h, it sets the length of the used bitset type.

```
  int VAR;
  bitset<MAX_DOMAIN> VALS;
```

## Propagation


### Unit propagation

The main procedure of unit propagation works the same as with the other literal representation variant. Only the propagation of a literal is different.

```
While UNITLIST is not empty and CONFLICT is false
	Take a clause c from UNITLIST
	If c is not marked as satisfied (c->WATCHED[0] is not satisfied)
		If c->WATCHED[0] is unassigned
			reduceTheory(c->WATCHED[0])
		Else if c->WATCHED[1] is unassigned
			reduceTheory(c->WATCHED[1])
```

### Literal propagation

Literal propagation works different with bitvector literals. With bitvectors the literals are of the form (var,vals), so the solver needs to store information for the variable and not for the domain value of a variable. That means the watched lists, the lists that contain the clause ids of the clauses that watch a literal, need to contain the clause ids of all clauses that contain the variable the list is for. Due to that the watched lists of the bitvec solver are longer than the watched lists of the solver in src and the bitvec solver needs to iterate over more clauses during propagation.
Another difference is the implication graph. The solver in src stores the reason for every assignment in VARLIST[val]->CLAUSEID[val]. The bitvec solver cannot do that without additional effort so it stores a vector of IGNode objects for every variable.

```
propagateLiteral(Literal lit)
	change = VARLIST[lit.var]->CURRENT_DOMAIN & ~lit.vals
	If change is not 0
		Add lit to DECSTACK
		Create an IGNode with index=DECSTACK.size() - 1, level=LEVEL, reason=UNITCLAUSE, values=change
		Add the IGNode to VARLIST[lit.var]->graphNodes
		VARLIST[lit.var]->CURRENT_DOMAIN = VARLIST[lit.var]->CURRENT_DOMAIN & lit.vals
		updateClauses(lit)

updateClauses(Literal lit)
	For every clause C that watches a literal with variable lit.var
		If C->WATCHED[0] is not satisfied
			If C->WATCHED[1] is satisfied
				Swap C->WATCHED[0] and C->WATCHED[1]
			Else
				If C->WATCHED[1].var == lit.var
					Swap C->WATCHED[0] and C->WATCHED[1]
				If C->WATCHED[0] is falsified
					SwapPointer(C)
					
SwapPointer(C)
	unitClause = true
	If C->WATCHED[1] is unassigned
		For every literal lit in C
			If lit is unassigned and lit.VAR != C->WATCHED[1].VAR
				Remove C from watched list of C->WATCHED[0].VAR
				C->WATCHED[0] = lit
				Add C to watched list of lit.VAR
				unitClause = false
				break;
			If lit is satisfied
				Remove C from watched list of C->WATCHED[0].VAR
				C->WATCHED[0] = lit
				Add C to watched list of lit.VAR
				unitClause = false
				break;
		If C->WATCHED[0] is falsified
			Add C to UNITLIST
	Else
		CONFLICT = true
		CONFLICTCLAUSE = C
	If unitClause is true
		Add C to UNITLIST
```

## Conflict handling

The solver uses non-chronological backtracking. That means the solver learns a clause on every conflict and can then undo one or more decisions.


The resolution of the bitvec solver is equivalent to the resolution used by the solver CAMA. The resolution is done with regard to a variable and gives slightly stronger clauses than the resolution used by the solver in src. From both clauses the literals with a different variable than the resolution variable are linked with OR in the resolved clause, the literals with the resolution variable from both clauses are linked with AND and added to the resolved clause. 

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

The conflict analysis works similar as in src. The main differences are the implication graph and that assignments can only be caused by other clauses. There is no entailment or decision reason.

```
analyzeConflict(Clause C)
	If C has only one literal assigned on the current decision level
		Return C
	Set lastFalse to C->WATCHED[0]
	r_id = VARLIST[lastFalse.VAR]->getIGNode(lastFalse.VALS).reason
	reason = CLAUSELIST[r_id]
	resolvent = resolve(C,lastFalse,reason)     // Resolution is performed on C and reason with regard to the literal lastFalse
	assignWatched(resolvent)
	Return analyzeConflict(resolvent)        // The solver recursively resolves until analyzeConflict gets a clause with only one literal assigned on the current decision level
```

The function getIGNode in the Variable class is used to find the implication graph information for a bitset. It returns the newest implication graph entry that has common values with the given bitset.
```
getIGNode(bitset<MAX_DOMAIN> values)
	For every IGNode node in graphNodes starting with the newest nodes
		If (node.values & values) != 0
			return node
	return IGNode(-1,-1,-1,values)
```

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

```
assignWatched(Clause C)
	Find the two literals in C with the highest decision index
	Set C->WATCHED[0] to the literal with the highest index
	Set C->WATCHED[1] to the literal with the second highest index
```


## Decision heuristic

The solver uses the VSIDS heuristic for choosing the next decision literal. For better comparison of the solvers the bitvec solver chooses a variable and a corresponding domain value and sets the variable value to that value. For example if the solver chooses variable 1 and value 3 the literal `1=0000001000` is propagated. To choose a domain value the solver needs to store information for every domain value separately, that means when a clause is learned the solver needs to iterate over all domain values for every variable contained in the clause. Since there are no negative literals it is enough to store a VSIDS_SCORE counter for every (var,val) pair. There is no VSIDS_SCORE_NEG.


```
In analyzeConflict when a clause is learned:
	For every literal lit in the learned clause
		For every domain value val of lit.VAR
			If lit.VALS[val] == 1
				VARLIST[lit.VAR]->VSIDS_SCORE[val]++
	For every pair (var,val) where var is a variable and val is in domain of var
		VARLIST[var]->ATOMCNTPOS[val] /= 2

chooseLiteral()
	Return the literal equivalent to `var=val` where VARLIST[var]->VSIDS_SCORE[val] is highest

```

# Summary

The code in bitvec is simpler than the code of the src solver because it is not necessary to differentiate between positive and negative literals. Conflict handling gets simpler because the only possible reason for an assignment is unit propagation.

The downside of the bitvector representation is that the solver cannot efficiently store information per domain value. To store information per domain value the solver would need to iterate over the domain values and with that it would lose the main advantage of the bitvectors. The effect of only storing information per variable is that the watched lists get longer and therefore propagation takes longer. The implication graph also gets more complicated because it needs to store the effect of every assignment.