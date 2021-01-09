# Chronological backtracking

Chronological backtracking is older and less efficient than non-chronological backtracking. When a conflict occurs, the solver always goes back exactly one decision level. Then it propagates the opposite of the latest decision. `undoTheory` resets the assignments to a state where no conflict or unit clauses were available, that means UNITLIST has to be emptied. If a conflict occurs at level 0, the solver returns UNSAT. 

```
handleConflict:
	Clear UNITLIST
	CONFLICT = false
	undoTheory(LEVEL-1)
	LEVEL = LEVEL-1
	If LEVEL == -1 // If the conflict occurred at level 0
		return UNSAT
	propagateLiteral(negation of last decision)
```

The problem with this approach is that the solver might get the same conflict several times. The following example will demonstrate that.

Example:
```
Decisions: 1=0, 2=0

Formula:
2!=0 v 3=0
2!=0 v 3!=0
1!=0 v 2=0 v 3=0
1!=0 v 2=0 v 3!=0
```
In this example the solver first made the decisions 1=0 and 2=0. After the decision 2=0, 3=0 gets propagated because of the first clause. That causes a conflict in the second clause, so the decision 2=0 is undone. The solver then propagates 2!=0 at decision level 1. The third clause becomes unit, the solver propagates 3=0 and there is a conflict in the fourth clause. The solver backtracks again and propagates 1!=0 at level 0. Then the solver again has to make a decision. If the solver chooses 2=0 there is another conflict in the second clause. With non-chronological backtracking the solver could have analyzed the conflict and learned a clause 2!=0 which would have prevented the solver from choosing the bad assignment 2=0 another time.



# Non-chronological backtracking

With non-chronological backtracking not only the latest decision is undone but the conflict is analyzed to find a set of assignments that caused the conflict. The solver then ensures that this combination of assignments cannot happen again by learning a clause that forbids it. That new clause is derived from the conflicting clause and the reasons for the conflict. It needs to be subsumed by the original theory and it should have exactly one literal that was assigned on the current level. That way the clause becomes unit upon backtracking. The solver backtracks to the decision level of the second last falsified literal in the clause. If the learned clause has only one literal, the solver can backtrack to level 0. After undoing all decisions that were assigned at a higher level than the backtrack level, the learned clause is added to UNITLIST and the unit literal is propagated.


```
handleConflict:
	If LEVEL == 0 // If the conflict occurred at level 0
		return UNSAT
	Clause learnedClause = analyzeConflict(CLAUSELIST[CONFLICTINGCLAUSE])
	LEVEL = backtrackLevel(learnedClause)
	CONFLICT = false
	undoTheory(LEVEL)
	Clear UNITLIST
	Add learnedClause to UNITLIST
```

The function `backtrackLevel` looks at the ATOMLEVEL fields for all literals of the clause and returns the highest level that is less than the decision level (LEVEL) before the conflict. The level where a literal `var=val` or `var!=val` was assigned is stored in VARLIST[var]->ATOMLEVEL[val].
With watched literals this is not necessary. The solver backtracks to ATOMLEVEL of the second watched literal. The watched literals are assigned in `analyzeConflict` such that the most recently and the second most recently falsified literal are watched.


## Additional data structures

In Variable:
```
int * ATOMINDEX;
int * CLAUSEID;
```
VARLIST[var]->ATOMINDEX[val] contains the DECSTACK index at which the literal `var=val` was assigned true or false. It is used to determine the order in which the literals of a conflicting clause were falsified. If the literal is unassigned, the value of this field does not matter.
To compute the learned clause, for every literal a reason is stored in VARLIST[var]->CLAUSEID[val]. There are three possibilities what the reason can contain.
* The id of the unit clause that caused the assignment if the literal was assigned during unit propagation.
* -1 if the literal is a decision literal `a=b` or a literal that is subsumed by a decision literal like `a!=c`.
* -2 if for a variable var every domain value d except for one is forbidden, that is if `a!=d` is true for all but one domain value `d'` of `a`. Then `a=d'` needs to be true and -2 is stored as reason for `a=d'`. That case is called entail reason in code and comments.
The value of CLAUSEID does not matter for unassigned literals.


In Formula:
```
int CONFLICTINGCLAUSE;
int UNITCLAUSE;
vector <Literal> DECSTACK;
```
When a conflict occurs, the bool CONFLICT is set to true and CONFLICTINGCLAUSE is set to the id of the conflicting clause. That clause is then used to analyze the conflict and find a clause to learn.
The value of UNITCLAUSE contains the reason for the next assignment. When a decision is made, UNITCLAUSE is set to -1. In the case of an entailment it gets the value -2 and whenever a unit literal is propagated, UNITCLAUSE is set to the value of the respective unit clause. When a literal gets assigned, the reason (the value of UNITCLAUSE) is stored in VARLIST[var]->CLAUSEID[val] for a literal `var=val` or `var!=val`.
Every literal that is propagated with `reduceTheory` or `watchedReduceTheory` is added to DECSTACK and the DECSTACK index of every assigned literal is stored in ATOMINDEX as described above. DECSTACK is also used during conflict analysis to find the decision that caused an assignment in the case of a reason -1. The decision that caused a literal `var=val` or `var!=val` with reason -1 can be found in DECSTACK[VARLIST[var]->ATOMINDEX[val]].

## Clause learning


There are several ways to learn a new clause. The currently implemented method is generalized resolution with regard to a literal. The solvers [CAMA](https://github.com/akinanop/mvl-solver/wiki/Other-solvers#cama) and [CMV-SAT-1](https://github.com/akinanop/mvl-solver/wiki/Other-solvers#cmv-sat-1) use other clause learning methods that derive stronger clauses.

Generalized resolution with regard to a literal is described in the paper of the solver [FD solver](https://github.com/akinanop/mvl-solver/blob/master/literature/Jain_thesis.pdf). It takes all literals from the first clause that are satisfied by an interpretation that falsifies the literal and all literals from the second clause that are satisfied by an interpretation that also satisfies the literal. That means from the first clause all literals that do not entail the resolution literal are taken. From the second clause all literals that do not entail the negation of the resolution literal are taken. A positive resolution literal `var=val` is only entailed by `var=val`. A negative resolution literal `var!=i` is entailed by `var!=i` and by `var=j` for every j in the domain of var that is different from i. Since a literal can only entail literals for the same variable, the resolution clause contains all literals from both clauses that regard a different variable than the resolution variable.

Examples:

```
Resolution literal: 3=0
C_1: 1=1 v 2=2 v 2=3 v 3=0 v 3=1
C_2: 1=0 v 2=2 v 2=4 v 3!=0

Resolved clause: 1=0 v 1=1 v 2=2 v 2=3 v 2=4 v 3=1
```

```
Resolution literal: 3=0
C_1: 1=1 v 2=2 v 2=3 v 3=0 v 3=1 v 3=3
C_2: 1=0 v 2=2 v 2=4 v 3=1 v 3=2

Resolved clause: 1=0 v 1=1 v 2=2 v 2=3 v 2=4 v 3=1 v 3=3
```

To learn a clause, the solver recursively resolves using the conflict clause as first clause, the last falsified literal of the clause as resolution literal and the reason clause of the last falsified literal as second clause. The resolution yields a new conflict clause with a different last falsified literal. The recursion stops when the resolved clause only has one literal that was falsified at the current decision level.

The following describes the algorithm used for computing the learned clause:

```
analyzeConflict(Clause C)
	If C has only one literal assigned on the current decision level
		learnClause(C)
		Return C
	Find the latest falsified literal lastFalse of C
	r_id = CLAUSEID of lastFalse
	If r_id is -1
		Set dec to be the decision that caused lastFalse (stored in DECSTACK at index stored in ATOMINDEX of lastFalse)
		Set neg_dec as negation of dec
		reason = {dec v neg_dec}
	Else if r_id is -2
		// val_1, ..., val_n are all domain values of the variable lastFalse.VAR
		reason = {var=val_1 v var=val_2 v ... v var=val_n}
	Else
		reason = CLAUSELIST[r_id]
	// Resolution is performed on C and reason with regard to the literal lastFalse
	resolvent = resolve(C,lastFalse,reason)
	
	// The solver recursively resolves until analyzeConflict gets a clause with only one literal assigned on the current decision level
	Return analyzeConflict(resolvent)
```

```
resolve(Clause C, Literal lastFalse, Clause reason)
	Create a new empty clause resolvent
	For every literal lit in C
		If lit does not falsify negation of lastFalse
			Add lit to resolvent
	For every literal lit in reason
		If lit does not falsify lastFalse and lit is not in resolvent
			Add lit to resolvent
	Return resolvent
```

A literal falsifies another if no interpretation exists where both of them are true. The function `falsifies` is used to test if two literals contradict.
```
falsifies ( Literal lit1, Literal lit2 ) {

	// true if lit1 falsifies lit2

	If ( lit1 . VAR != lit2 . VAR ) 
		Return false
	Else if ( lit1 . VAL != lit2 . VAL and (!lit1 . EQUAL or !lit2 . EQUAL) ) 
		Return false
	Else if ( lit1 . VAL == lit2 . VAL and lit1 . EQUAL == lit2 . EQUAL ) 
		Return false
	Else 
		Return true;
}
```

`learnClause`is described in [Unit and conflict detection](https://github.com/akinanop/mvl-solver/wiki/Unit-and-conflict-detection).

If the watched literals algorithm is used, the solver iterates over the literals of resolvent and sets the watched pointers to the two most recently falsified literals. To check if a clause can be learned (exactly one literal falsified at current level) and to find the latest falsified literal the solver then looks at the watched literals.
If the bookkeeping approach for unit and conflict detection is used, the solver just iterates over the clause literals to find the literals that were assigned at the current level and the latest falsified literal.