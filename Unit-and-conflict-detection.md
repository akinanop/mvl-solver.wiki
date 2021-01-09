Unit clauses are clauses where one literal is unassigned and all other literals are falsified. Conflict clauses are clauses where all literals are falsified. Unit clauses can be used to simplify the formula and therefore speed up the search. A conflict clause means that the current assignment cannot lead to an assignment that satisfies the formula, so if there is a conflict clause the solver needs to do some conflict handling. It would be possible to go through all clauses and check every clause on being unit or conflicting, but that is inefficient. In mvl-solver two methods for unit/conflict detection are implemented. The older method is called "Bookkeeping", the state-of-the-art method is called "Watched Literals".  Both methods detect conflicts and units immediately during propagation as soon as they occur. In this section the algorithm parts that are influenced by the unit/conflict detection method are described. These parts are importing the formula, literal propagation, undoing of assignments and in the case of non-chronological backtracking also learning a new clause.

# Bookkeeping

The bookkeeping approach is the older one of the implemented methods and less efficient. The solver keeps track of the number of unassigned literals in every clause. For a not yet satisfied clause the solver knows that if the number is 1, the clause is unit. If the number is 0, the clause is a conflict clause. To keep that counter up to date, the solver needs to visit every clause that contains the literal whenever a literal is changed. The solver also stores for every satisfied clause the decision level at which a clause got satisfied. The decision level of the clause is used when decisions are undone. If a clause is not satisfied, the decision level variable has the value -1. This is used to check if a clause is satisfied.

## Additional data structures

In Clause:

NumUnAss contains the number of unassigned literals in the clause, LEVEL is the decision level at which the clause got satisfied or -1 if the clause is not satisfied yet.
```
int NumUnAss;
int LEVEL;
```

In Variable:

ATOMRECPOS and ATOMRECNEG are occurrence lists of the literals. VARLIST[var]->ATOMRECPOS[i] contains the ids of all clauses that contain `var=i` and VARLIST[var]->ATOMRECNEG[i] contains the ids of all clauses that contain `var!=i`. 
```
  vector<int>* ATOMRECPOS;
  vector<int>* ATOMRECNEG;
```


## Formula import

The function `BuildFormula` parses the formula from a file in [Extended DIMACS format](https://github.com/akinanop/mvl-solver/wiki/Extended-DIMACS-format). It creates Variable and Clause objects and fills occurrence lists. Clauses with only one literal are immediately added to UNITLIST. Depending on the decision heuristic, the function also sets initial literal counters. This is described in [Decision heuristics](https://github.com/akinanop/mvl-solver/wiki/Decision-heuristics).

```
BuildFormula(CommandLine* cline)
	For every line in the file cline->FILE
		If line starts with 'c' 
			//if line is a comment
			Continue
		If line starts with p 
			//line has the format 'p cnf num_var num_clause'
			Continue //the solver doesn't use the values
		If line starts with d 
			//line has the format 'd var_id domain_size'
			Read var_id and domain_size from line
			Create a Variable object with domain size domain_size and add it to VARLIST
		else 
			//line is a list of literals in the format 'var=val' or 'var!=val', 
			//the literals are separated by space and the list is terminated with '0'
			Create an empty clause C
			For every literal lit in line
				Add lit to C
				Add C to the occurrence list of lit
			Add C to CLAUSELIST
			If C only has 1 literal
				Add C to UNITLIST
```

CommandLine is a struct that is used to store command line parameters. The attribute FILE of CommandLine contains the name of the input file.

## Conflict handling

Conflict handling is described in the section [Conflict handling](https://github.com/akinanop/mvl-solver/wiki/Conflict-handling). In this section only undoing decisions and adding a clause to the clause database are described because these parts differ, depending on the clause management method in use.

### Undo decisions
The undoTheory function sets all atoms that were assigned at a higher decision level than the parameter level to unassigned. When updating the assignments, the NumUnAss and LEVEL variables of affected clauses must be updated as well.

```
undoTheory(int level)
	For every literal
		If the literal is true and was assigned at a higher decision level than level
			For every clause C that contains the negation of the literal and has C->LEVEL == -1
				C->NumUnAss++
	For every literal
		If the literal is true and was assigned at a higher decision level than level
			For every clause C that contains the literal
				If C->LEVEL > level
					For every literal lit in C
						If level(lit) > level
							C->NumUnAss++
					C->LEVEL = -1
			Unassign the literal
	Remove all unassigned literals from the decision stack
```

To unassign a literal `i=j` or `i!=j`, the following fields are set:
```
	VARLIST[i]->ATOMLEVEL[j] = -10;
	VARLIST[i]->ATOMASSIGN[j] = 0;
	VARLIST[i]->CLAUSEID[j] = -10;
	VARLIST[i] -> VAL = -1;
```

### Learn a clause

When using non-chronological backtracking, the solver learns a new clause on every conflict. That clause needs to be added to the clause database. The learned clause is created in such a way that only one literal in the clause was assigned at the current decision level. That way the clause becomes unit after backtracking. The clause is added before the conflicting assignment is undone, so when the clause is added to the clause database there are no unassigned literals and the clause is not satisfied. That means clause->NumUnAss is set to 0 and clause->LEVEL is -1. clause->LEVEL is set to -1 in the constructor of the Clause class. The clause is also added to the occurrence lists of all contained literals and the solver updates heuristic variables if the VSIDS heuristic is used. The updated heuristic variables are described in [Decision heuristics](https://github.com/akinanop/mvl-solver/wiki/Decision-heuristics).

```
learnClause(Clause clause)
	clause->NumUnAss = 0
	Add clause to CLAUSELIST
	
	For every literal in clause
		Add clause to the occurrence list of the literal
```

## Unit propagation

The list UNITLIST in Formula contains all clauses that might be unit. Whenever a clause becomes unit during propagation, it is added to UNITLIST. If a clause is in UNITLIST, all literals but one have been falsified. That means the clause can be a unit clause or it can be satisfied if an earlier propagation satisfied the remaining literal. While UNITLIST is non-empty, the unit propagation function takes the first element from that list and if that clause is unit, the unit literal gets propagated. Unit propagation stops if a conflict occurs. Below is the algorithm for unit propagation.

```
unitPropagation()
	While UNITLIST is not empty and CONFLICT is false
		Take a clause c from UNITLIST
		Set UNITCLAUSE to c
		If c is not yet satisfied (c->LEVEL==-1)
			For every literal lit in c
				If lit is unassigned
					reduceTheory(lit)
					break
```

## Propagate a literal

In this step, a single literal is propagated in the formula. This is the step that is called most often by the solver. It is called for every decision and for every unit literal that needs to be propagated. With the bookkeeping approach, all clauses that contain the propagated literal or its negation need to be visited to update NumUnAss and LEVEL. All clauses that contain the literal are satisfied and LEVEL has to be set. The clauses that contain the negation of the propagated literal have one unassigned literal less, NumUnAss is decreased by 1 and the solver checks whether the clause becomes unit or has a conflict. When a clause gets unit during propagation, it is added to UNITLIST. When a conflict occurs, propagation stops. The check for units and conflicts happens in `removeLiteral(Literal)`. If a negative literal is propagated, it is also necessary to check whether there is exactly one domain value of that variable left because when all but one domain value are falsified, the variable needs to take on the remaining value. That is called entailment.

```
reduceTheory(Literal literal)
	If literal is positive (var=val)
		Add the literal to DECSTACK
		Set var=val to true and assign the required fields
		satisfyClauses(var=val)
		removeLiteral(var!=val)
		For every other domain value i of var
			If var=i is unassigned (VARLIST[var] -> ATOMASSIGN[i] == 0)
				Set var=i to false and assign the required fields
				satisfyClauses(var!=i)
				removeLiteral(var=i)
	Else (literal is var!=val)
		Add the literal to DECSTACK
		Set var=val to false and assign the required fields
		satisfyClauses(var!=val)
		removeLiteral(var=val)
		If exactly one domain value entailVal of var is unassigned
			UNITCLAUSE = -2
			reduceTheory(var=entailVal)

satisfyClauses(Literal literal)
	For every clause C that contains literal
		If C is not marked as satisfied (C->LEVEL == -1)
			C->LEVEL = LEVEL
			C->NumUnAss = 0
			
removeLiteral(Literal literal)
	For every clause C that contains literal
		If C is not marked as satisfied (C->LEVEL == -1)
			C->NumUnAss--
			If C->NumUnAss == 1
				Add C to UNITLIST
			If C->NumUnAss == 0
				CONFLICT = true
				CONFLICTCLAUSE = C
```


To set a literal `var=val` to true, the following fields are set:
```
	VARLIST[var] -> ATOMASSIGN[val] = 1
	VARLIST[var] -> ATOMLEVEL[val] = LEVEL
	VARLIST[var] -> VAL = val
	VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
	VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
```

To set a literal `var=val` to false (`var!=val` is true), the following fields are set:
```
	VARLIST[var] -> ATOMASSIGN[val] = -1
	VARLIST[var] -> ATOMLEVEL[val] = LEVEL
	VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
	VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
```

CLAUSEID and ATOMINDEX are only used by [Non-chronological backtracking](https://github.com/akinanop/mvl-solver/wiki/Conflict-handling#non-chronological-backtracking) but the fields are always assigned. Every assigned literal is added to DECSTACK to keep track of the number of currently assigned literals. The size of DECSTACK at the time when a literal was assigned is stored in ATOMINDEX of the literal. This is used to determine the order in which the literals were assigned.

# Watched literals

Watched literals is a state-of-the-art technique for boolean SAT solving. It speeds up the search by reducing the effort of unit propagation and backtracking.

With watched literals, the solver does not care about the status of clauses anymore. Every clause has two pointers that point to two different literals of the clause. To check whether a clause is conflict or unit, the solver only looks at these two so-called watched literals. The watched literals are maintained such that there is a conflict exactly when both watched literals are falsified. A clause is unit if and only if one watched literal is unassigned and one watched literal is falsified.

With watched literals, literal propagation does not require to visit all clauses that contain a literal but only the clauses that watch the literal. UndoTheory gets simpler as well because no clause fields need to be updated.

The rules for the watched pointers are as follows:
* In the beginning, both watched literals point to unassigned literals.
* When a watched literal gets falsified and the other watched literal of the clause is unassigned, the solver looks for a replacement.
  * If the solver finds a satisfied literal, that literal becomes the new watched literal.
  * If the solver finds an unassigned literal, that literal becomes the new watched literal.
  * If there is no other unassigned/satisfied literal and the second watched literal is unassigned, the clause is unit.
* When a watched literal gets falsified and the other watched literal of the clause is falsified, there is a conflict.
  
The two watched literals of a clause need to be two different literals. These rules ensure that if the watched literals of a clause point to falsified literals, they always point to the most recently falsified literals. The most recently falsified literals are also the literals that will first become unassigned after a backtrack, so when the solver backtracks it is not necessary to update any watched literals.

Clauses with only one literal are treated differently. The first watched literal watches the literal of the clause and the second watched literal remains unassigned. The solver always checks if the clause has more than one literal before accessing the second watched literal. Clauses with one literal are trivially unit clauses.

## Additional data structures

To store the watched literals, every clause has a literal array WATCHED of length 2. Since only clauses that watch the literal need to be visited on propagation, the solver also stores watched lists for every literal. Such a watched list contains all clauses where one of the watched literals is the literal in question.

In Clause:
```
Literal WATCHED[2];
```

In Variable:
```
  VARRECORD ** ATOMWATCHPOS;
  VARRECORD ** ATOMWATCHNEG;
```

VARRECORD is a struct that is used to create a linked list. ATOMWATCHPOS and ATOMWATCHNEG are arrays of pointers to objects of type VARRECORD. The VARRECORD at every array position is the start of a linked list that contains the ids of the watching clauses. Every VARRECORD points to the next and the previous VARRECORD in the list or NULL, c_num contains the clause id of the record.
The list at VARLIST[var]->ATOMWATCHPOS[i] contains the ids of all clauses where `var=i` is a watched literal, VARLIST[var]->ATOMWATCHNEG[i] contains the ids of all clauses where `var!=i` is a watched literal.
The bookkeeping approach uses a vector (a dynamic array) to store occurrence lists. The watched lists of watched literals change often and elements in the middle of the list might have to be removed, therefore a linked list is used.

```
struct VARRECORD
{
  int c_num;
  VARRECORD * next;
  VARRECORD * prev;
};
```


## Formula import

The function `BuildFormula` parses the formula from a file in [Extended DIMACS format](https://github.com/akinanop/mvl-solver/wiki/Extended-DIMACS-format). It creates Variable and Clause objects, sets watched literals and fills watched lists. Clauses with only one literal are immediately added to UNITLIST. Depending on the decision heuristic, the function also sets initial literal counters. This is described in [Decision heuristics](https://github.com/akinanop/mvl-solver/wiki/Decision-heuristics).
This is the same function as for the bookkeeping approach, the only difference is that there are watched literals and watched lists. It does not matter which literals are watched, so the solver starts with watching the first two literals of every clause. If a clause only has one literal, the second watched literal remains unassigned.

```
BuildFormula(CommandLine* cline)
	For every line in the file cline->FILE
		If line starts with 'c' 
			//if line is a comment
			Continue
		If line starts with p 
			//line has the format 'p cnf num_var num_clause'
			Continue //the solver doesn't use the values
		If line starts with d 
			//line has the format 'd var_id domain_size'
			Read var_id and domain_size from line
			Create a Variable object with domain size domain_size and add it to VARLIST
		Else 
			//line is a list of literals in the format 'var=val' or 'var!=val', 
			//the literals are separated by space and the list is terminated with '0'
			Create an empty clause C
			For every literal lit in line
				Add lit to C
			Add C to CLAUSELIST
			If C only has 1 literal
				Add C to UNITLIST
			Set C->WATCHED[0] to the first literal of C
			Add C to the watched list of C->WATCHED[0]
			If C has at least 2 literals
				Set C->WATCHED[1] to the second literal of C
				Add C to the watched list of C->WATCHED[1]
```

CommandLine is a struct that is used to store command line parameters. The attribute FILE of CommandLine contains the name of the input file.


## Conflict handling


### Undo decisions
`undoTheory` unassigns all atoms that were assigned at a higher decision level than the parameter level. With the watched literals approach it is not necessary to update anything else besides the variable assignments and the decision stack.

```
watchedUndoTheory(int level)
	For every literal that was assigned at a higher decision level than level
		Unassign the literal
		Remove the literal from the decision stack
```

To unassign a literal `i=j` or `i!=j` the following fields are set:
```
	VARLIST[i]->ATOMLEVEL[j] = -10;
	VARLIST[i]->ATOMASSIGN[j] = 0;
	VARLIST[i]->CLAUSEID[j] = -10;
	VARLIST[i] -> VAL = -1;
```

### Learn a clause

Before the new clause is added to the clause database, the watched literals must be set to the two most recently falsified literals. The last falsified literal is the only literal in the clause that was assigned on the current level and this literal will be a unit literal after backtracking. The second last falsified literal is the first literal that will become unassigned when there are more backtracks. Assigning the watched literals is done in `analyzeConflict`. When the clause is learned, it is added to the watched lists of the watched literals and the solver updates heuristic variables if the VSIDS heuristic is used. The updated heuristic variables are described in [Decision heuristics](https://github.com/akinanop/mvl-solver/wiki/Decision-heuristics).

```
learnClause(Clause C)
	Add C to CLAUSELIST
	Add the CLAUSELIST index of C to the watched lists (ATOMRECPOS or ATOMRECNEG) of C->WATCHED[0] and C->WATCHED[1]
```


## Unit propagation

The unit propagation algorithm with watched literals works essentially the same as the algorithm with the bookkeeping approach, except that it is not necessary to go through the literals of the clause to find the unit literal. The unit literal is one of the watched literals.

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


## Propagate a literal

As mentioned above, literal propagation is the step that is called most often by the solver. With the watched literals approach, only clauses where the negation of the propagated literal is watched need to be visited. When negative literals are propagated, the solver needs to check for entailment. When a clause gets unit during propagation it is added to UNITLIST, when a conflict occurs propagation stops.

With watched literals, fewer clauses need to be visited but visiting a clause is more effort because the solver has to iterate over the literals of some clauses to find a replacement for the watched pointer. `watchedReduceTheory` sets the fields for the literals, `watchedFalsifyLiteral` iterates over the clauses where the watched pointers might have to be updated and `SwapPointer` updates the watched literals for a clause and checks for unit clauses and conflicts. As mentioned above, a clause where one watched literal is unassigned and one falsified is a unit clause. A clause where both literals are falsified is a conflict clause.

```
watchedReduceTheory(Literal literal)
	If literal is positive (var=val)
		Add the literal to DECSTACK
		Set var=val to true and assign the required fields
		watchedFalsifyLiteral(var!=val)
		For every other domain value i of var (i!=val)
			If var=i is unassigned (VARLIST[var] -> ATOMASSIGN[i] == 0)
				Set var=i to false and assign the required fields
				watchedFalsifyLiteral(var=i)
	Else (literal is var!=val)
		Add the literal to DECSTACK
		Set var=val to false and assign the required fields
		watchedFalsifyLiteral(var=val)
		If exactly one domain value entailVal of var is unassigned
			UNITCLAUSE = -2
			watchedReduceTheory(var=entailVal)

watchedFalsifyLiteral(Literal literal)
	For every clause C that watches literal
		If C->WATCHED[0] is not satisfied
			If C->WATCHED[1] is satisfied
				Swap WATCHED[0] and WATCHED[1]
			Else
				If WATCHED[1]==literal
					Swap WATCHED[0] and WATCHED[1]
				// The literal in WATCHED[0] is falsified, so the solver needs to find a replacement
				SwapPointer(C)
				if CONFLICT is true
					break

SwapPointer(Clause C)
	unitClause = true
	If C has at least 2 literals and C->WATCHED[1] is unassigned
		For every literal lit in C
			If lit is not falsified and lit != C->WATCHED[1]
				Remove C from watched list of C->WATCHED[0]
				C->WATCHED[0] = lit
				Add C to watched list of lit
				unitClause = false
				break
	Else
		CONFLICT = true
		CONFLICTCLAUSE = C
	If unitClause is true
		Add C to UNITLIST
```

To set a literal `var=val` to true the following fields are set:
```
	VARLIST[var] -> ATOMASSIGN[val] = 1
	VARLIST[var] -> ATOMLEVEL[val] = LEVEL
	VARLIST[var] -> VAL = val
	VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
	VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
```

To set a literal `var=val` to false (`var!=val` is true) the following fields are set:
```
	VARLIST[var] -> ATOMASSIGN[val] = -1
	VARLIST[var] -> ATOMLEVEL[val] = LEVEL
	VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
	VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
```

CLAUSEID and ATOMINDEX are only used by [Non-chronological backtracking](https://github.com/akinanop/mvl-solver/wiki/Conflict-handling#non-chronological-backtracking) but the fields are always assigned. Every assigned literal is added to DECSTACK to keep track of the number of currently assigned literals. The size of DECSTACK at the time when a literal was assigned is stored in ATOMINDEX. This is used to determine the order in which the literals were assigned.

The watched list of a literal `var=val` is VARLIST[var] -> ATOMWATCHPOS[val]. The watched list of a literal `var!=val` is VARLIST[var] -> ATOMWATCHNEG[val].

