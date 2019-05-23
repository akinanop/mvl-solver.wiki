Unit clauses are clauses where one literal is unassigned and all other literals are falsified. Conflict clauses are clauses where all literals are falsified. Unit clauses can be used to simplify the formula and therefore speed up the search. A conflict clause means that the current assignment cannot lead to an assignment that satisfies the formula, so if there is a conflict clause the solver needs to do some conflict handling. It would be possible to go through all clauses and check every clause on being unit or conflicting, but that would be inefficient. In mvl-solver two methods for unit/conflict detection are implemented. The older method is called Bookkeeping, the state-of-the-art method is called Watched Literals.  Both methods detect conflicts and units immediately during propagation where they occur. In this section the algorithm parts that depend on the unit/conflict detection method are described. These parts are literal propagation, undoing of assignments and in the case of non-chronological backtracking also learning a new clause.

# Bookkeeping

The bookkeeping approach is the older one of the implemented methods and less efficient. The solver keeps track of the number of unassigned literals in every clause. For a not yet satisfied clause the solver knows that if that number is 1 the clause is unit, if the number is 0 the clause is a conflict clause. To keep that counter up to date the solver needs to visit every clause that contains the literal whenever a literal is changed. The solver also stores the decision level at which a clause got satisfied or -1 if the clause is not yet satisfied.

## Additional datastructures

In Clause:
```
int NumUnAss;
int LEVEL;
```
NumUnAss contains the number of unassigned literals in the clause, LEVEL is the decision level at which the clause got satisfied or -1 if the clause is not satisfied yet.

In Variable:
```
  vector<int> * ATOMRECPOS;
  vector<int> * ATOMRECNEG;
```
ATOMRECPOS and ATOMRECNEG are occurrence lists of the literals. VARLIST[var]->ATOMRECPOS[i] contains the ids of all clauses that contain var=i and VARLIST[var]->ATOMRECNEG[i] contains the ids of all clauses that contain var!=i. 

## Conflict handling

Conflict handling is described in the section [Conflict handling]. In this section only undoing decisions and adding a clause to the clause database are described because these parts depend on the clause management method.

### Undo decisions
The undoTheory function unassigns all atoms that were assigned at a higher decision level than level. When updating the assignments all clause counters must be updated as well. 

```
undoTheory(int level)
	For every literal
		If the literal is true and was assigned at a higher decision level than level
			For every clause C that contains neg(literal) with C->LEVEL == -1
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

### Learn a clause

When using non-chronological backtracking the solver learns a new clause on every conflict. That clause needs to be added to the clause database. The learned clause is created in such a way that only one literal in the clause was assigned at the current decision level. That way the clause becomes unit after backtracking. When the clause is added to the clause database there are no unassigned literals and the clause is not satisfied, so clause->NumUnAss is set to 0 and clause->LEVEL is set to -1.

```
addClause(Clause clause)
	clause->NumUnAss = 0
	clause->LEVEL = -1
	Add clause to CLAUSELIST
	
	For every literal in clause
		Add the literal to the corresponding occurrence list
```

## Unit propagation

There is a list that contains all clauses that might be unit. Whenever a clause becomes unit during propagation it is added to UNITLIST. If a clause is in UNITLIST all literals but one have been falsified. That means the clause can be a unit clause or it can be satisfied or a conflict clause. While UNITLIST is non-empty the unit propagation function takes the first element from that list and if that clause is unit the unit literal gets propagated. Unit propagation stops if a conflict occurs. Below is the algorithm for unit propagation.

```
While UNITLIST is not empty and CONFLICT is false
	Take a clause c from UNITLIST
	If c is not yet satisfied (c->LEVEL==-1)
		For every literal lit in c
			If lit is unassigned
				reduceTheory(lit)
				break
```

## Propagate a literal

In this step a single literal is propagated in the formula. This is the step that is called most often by the solver. It is called for every decision and for every unit literal that needs to be propagated. With the bookkeeping approach for every propagated literal all clauses that contain that literal need to be visited to update `NumUnAss` and `LEVEL`. If a negative literal is propagated it is also necessary to check whether there is exactly one domain value of that variable left because when all but one domain value are falsified the variable needs to take on the remaining value. That is called entailment. When a clause gets unit during propagation it is added to UNITLIST, when a conflict occurs propagation stops.

```
reduceTheory(literal)
	If literal is positive (var=val)
		Add the literal to DECSTACK
		Set var=val to true and assign the required fields:
			VARLIST[var] -> ATOMASSIGN[val] = 1
			VARLIST[var] -> ATOMLEVEL[val] = LEVEL
			VARLIST[var] -> VAL = val
			VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
			VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
		updateClauses(var=val)
		For every domain value i of var
			If i!=val and var=i is unassigned (VARLIST[var] -> ATOMASSIGN[i] == 0)
				Set var=i to false and assign the required fields:
					VARLIST[var] -> ATOMASSIGN[i] = -1
					VARLIST[var] -> ATOMLEVEL[i] = LEVEL
					VARLIST[var] -> CLAUSEID[i] = UNITCLAUSE
					VARLIST[var] -> ATOMINDEX[i] = DECSTACK.size() - 1
				updateClauses(var!=i)
	Else
		Add the literal to DECSTACK
		Set var=val to false and assign the required fields:
			VARLIST[var] -> ATOMASSIGN[val] = -1
			VARLIST[var] -> ATOMLEVEL[val] = LEVEL
			VARLIST[var] -> VAL = val
			VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
			VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
		updateClauses(var!=val)
		If exactly one domain value entailVal of var is unassigned
			UNITCLAUSE = -2
			reduceTheory(var=entailVal)

updateClauses(literal)
	For every clause C that contains literal
		If C is not marked as satisfied (C->LEVEL == -1)
			C->LEVEL = LEVEL
			C->NumUnAss = 0
	For every clause C that contains neg(literal) {
		If C is not marked as satisfied (C->LEVEL == -1)
			C->NumUnAss--
			If C->NumUnAss == 1
				Add C to UNITLIST
			If C->NumUnAss == 0
				CONFLICT = true
				CONFLICTCLAUSE = C
```


# Watched literals

Watched literals is a state-of-the-art technique for boolean SAT solving. It speeds up the search by reducing the effort of unit propagation and backtracking.

With watched literals the solver does not care about the status of the clauses anymore. Every clause gets two pointers that point to two different literals of the clause. To check whether a clause is conflict or unit the solver only looks at these two so-called watched literals. The watched literals are maintained such that there is a conflict exactly then when both watched literals are falsified. A clause is unit if and only if one watched literal is unassigned and one watched literal is falsified.

With watched literals literal propagation does not require anymore to visit all clauses that contain a literal, but only those clauses that watch the literal. UndoTheory gets simpler as well because no clause fields need to be updated.

The rules for the watched pointers are as follows:
* In the beginning both watched literals point to unassigned literals.
* When a watched literal gets falsified and the other watched literal of the clause is unassigned the solver looks for a replacement.
  * If the solver finds a satisfied literal that literal becomes the new watched literal.
  * If the solver finds an unassigned literal that literal becomes the new watched literal.
  * If there is no other unassigned/satisfied literal and the second watched literal is unassigned the clause is unit.
* When a watched literal gets falsified and the other watched literal of the clause is falsified there is a conflict.
  
The two watched literals of a clause need to be two different literals. These rules ensure that if the watched literals of a clause point to falsified literals they always point to the most recently falsified literals. The most recently falsified literals are also the literals that will first become unassigned after a backtrack, so when the solver backtracks it is not necessary to update any watched literals.


## Additional datastructures

To store the watched literals every clause has a literal array `WATCHED` of length 2. Since only clauses that watch the literal need to be visited on propagation the solver also stores watched lists for every literal. Such a watched list contains all clauses where one of the watched literals is the literal.

In Clause:
```
Literal WATCHED[2];
```

In Variable:
```
  VARRECORD ** ATOMWATCHPOS;
  VARRECORD ** ATOMWATCHNEG;
```

VARRECORD is a struct that is used to create a linked list. ATOMWATCHPOS and ATOMWATCHNEG are arrays of pointers to objects of type VARRECORD. The VARRECORD at every array position is the start of the linked list that contains the ids of the watching clauses. Every VARRECORD points to the next and the previous VARRECORD in the list or NULL, c_num contains the clause id of the record.
VARLIST[var]->ATOMWATCHPOS[i] contains the ids of all clauses where var=i is a watched literal, VARLIST[var]->ATOMWATCHNEG[i] contains the ids of all clauses where var!=i is a watched literal.

```
struct VARRECORD
{
  int c_num;
  VARRECORD * next;
  VARRECORD * prev;
};
```



## Conflict handling


### Undo decisions
undoTheory unassigns all atoms that were assigned at a higher decision level than level. With the watched literals approach it is not necessary to update anything else besides the variable assignments and the decision stack.

```
undoTheory(int level)
	For every literal that was assigned at a higher decision level than level
		Unassign the literal
		Take the literal from the decision stack
```

### Learn a clause

When the new clause is added to the clause database the watched literals must be set to the two most recently falsified literals. The last falsified literal is the only literal in the clause that was assigned on the current level and will become unit after backtracking. The second last falsified literal is the first literal that will become unassigned when there is another backtrack. The level of the second last literal is the minimum level to which the solver can backtrack.

```
learnClause(Clause C)
	Set C->WATCHED[0] to the literal with the highest decision index
	Set C->WATCHED[1] to the literal with the second highest decision index
	Add the id of C to the watched lists (ATOMRECPOS or ATOMRECNEG) of C->WATCHED[0] and C->WATCHED[1]
	
	Add C to CLAUSELIST
```


## Unit propagation

The unit propagation algorithm with watched literals works essentially the same as the algorithm with the bookkeeping approach except that it is not necessary to go through the literals of the clause to find the unit literal. The unit literal needs to be one of the watched literals.

```
While UNITLIST is not empty and CONFLICT is false
	Take a clause c from UNITLIST
	If c is not marked as satisfied (c->WATCHED[0] is not satisfied)
		If c->WATCHED[0] is unassigned
			reduceTheory(c->WATCHED[0])
		Else if c->WATCHED[1] is unassigned
			reduceTheory(c->WATCHED[1])
```


## Propagate a literal

As mentioned above literal propagation is the step that is called most often by the solver. With the watched literals approach only clauses where the negation of the propagated literal is watched need to be visited. With negative literals the solver needs to check for entailment. When a clause gets unit during propagation it is added to UNITLIST, when a conflict occurs propagation stops.

With watched literals fewer clauses need to be visited but visiting a clause is more effort because the solver needs to iterate over the literals in the clause to find a replacement for the watched pointer.

```
reduceTheory(literal)
	If literal is positive (var=val)
		Add the literal to DECSTACK
		Set var=val to true and assign the required fields:
			VARLIST[var] -> ATOMASSIGN[val] = 1
			VARLIST[var] -> ATOMLEVEL[val] = LEVEL
			VARLIST[var] -> VAL = val
			VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
			VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
		updateClauses(var=val)
		For every domain value i of var
			If i!=val and var=i is unassigned (VARLIST[var] -> ATOMASSIGN[i] == 0)
				Set var=i to false and assign the required fields:
					VARLIST[var] -> ATOMASSIGN[i] = -1
					VARLIST[var] -> ATOMLEVEL[i] = LEVEL
					VARLIST[var] -> CLAUSEID[i] = UNITCLAUSE
					VARLIST[var] -> ATOMINDEX[i] = DECSTACK.size() - 1
				updateClauses(var!=i)
	Else
		Add the literal to DECSTACK
		Set var=val to false and assign the required fields:
			VARLIST[var] -> ATOMASSIGN[val] = -1
			VARLIST[var] -> ATOMLEVEL[val] = LEVEL
			VARLIST[var] -> VAL = val
			VARLIST[var] -> CLAUSEID[val] = UNITCLAUSE
			VARLIST[var] -> ATOMINDEX[val] = DECSTACK.size() - 1
		updateClauses(var!=val)
		If exactly one domain value entailVal of var is unassigned
			UNITCLAUSE = -2
			reduceTheory(var=entailVal)

updateClauses(literal)
	For every clause C that watches neg(literal)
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

SwapPointer(C)
	unitClause = true
	If C->WATCHED[1] is unassigned
		For every literal lit in C
			If lit is satisfied
				Remove C from watched list of C->WATCHED[0]
				C->WATCHED[0] = lit
				Add C to watched list of C->WATCHED[0]
				unitClause = false
				break
			Else if lit is unassigned and lit != C->WATCHED[1]
				Remove C from watched list of C->WATCHED[0]
				C->WATCHED[0] = lit
				Add C to watched list of C->WATCHED[0]
				unitClause = false
				break
	Else
		CONFLICT = true
		CONFLICTCLAUSE = C
	If unitClause is true
		Add C to UNITLIST
```

