# Chronological backtracking

Chronological backtracking is older and less efficient than non-chronological backtracking. When a conflict occurs the solver always goes back exactly one decision level. Then it propagates the opposite of the latest decision. The problem with that approach is that the solver might get the same conflict several times. The following example will demonstrate that.

Example:
```
Decisions: 1=0, 2=0

Formula:
2!=0 v 3=0
2!=0 v 3!=0
1!=0 v 2=0 v 3=0
1!=0 v 2=0 v 3!=0
```
In this example the solver first made the decisions 1=0 and 2=0. After the decision 2=0 3=0 gets propagated because of the first clause. That causes a conflict in the second clause, so the decision 2=0 is undone. The solver then propagates 2!=0 at decision level 1. The third clause becomes unit, the solver propagates 3=0 and there is a conflict in the fourth clause. The solver backtracks again and propagates 1!=0 at level 0. Then the solver again has to make a decision. If the solver chooses 2=0 it again gets a conflict in the second clause. With non-chronological backtracking the solver could have analyzed the conflict and learned a clause 2!=0 which would have prevented the solver from choosing the bad assignment 2=0 another time.

```
handleConflict:
	Clear UNITLIST
	CONFLICT = false
	undoTheory(LEVEL-1)
	LEVEL = LEVEL-1
	If LEVEL == -1 // If the conflict occurred at level 0
		return UNSAT
	propagateLiteral(neg(lastDecision))
```

# Non-chronological backtracking

With non-chronological backtracking not only the latest decision is undone but the conflict is analyzed to find a set of assignments that caused the conflict. The solver then ensures that this combination of assignments cannot happen again by learning a clause that forbids it. That new clause is derived from the conflicting clause and the reasons for the conflict. It needs to be subsumed by the original theory and it should have exactly one literal that was assigned on the current level. That way the clause becomes unit upon backtracking. With the learned clause the solver can to the decision level of the second last falsified literal in the clause. The solver calls undoTheory(level) where level is the decision level of the second last falsified literal. After undoTheory the learned clause is added to the unit list for the unit literal to be propagated. If the learned clause has only one literal the solver can backtrack to level 0.

## Additional datastructures

In Variable:
```
int * ATOMINDEX;
int * CLAUSEID;
```
VARLIST[var]->ATOMINDEX[val] contains the DECSTACK index at which the literal `var=val` was assigned true or false. If the literal is unassigned the value of this field does not matter.
VARLIST[var]->CLAUSEID[val] contains the reason for the assignment of `var=val`. That reason can be the id of some other clause if the literal was assigned during unit propagation, -1 if the literal was assigned because of a decision or -2 in the case of an entail reason. If the literal is unassigned the value of this field does not matter.

In Formula:
```
int CONFLICTINGCLAUSE;
int UNITCLAUSE;
```
CONFLICTINGCLAUSE and UNITCLAUSE are used to remember the clause id of the most recently occurred conflict or unit clause. When a conflict occurs the bool CONFLICT is set to true and CONFLICTINGCLAUSE is set to the id of the conflicting clause. That clause is then used to analyze the conflict and find a clause to learn.
The value of UNITCLAUSE contains the reason for the next assignment. It is stored in VARLIST[var]->CLAUSEID[val] for a literal `var=val` or `var!=val`.


```
handleConflict:
	If LEVEL == 0 // If the conflict occurred at level 0
		return UNSAT
	Clause learnedClause = analyzeConflict(CLAUSELIST[CONFLICTINGCLAUSE])
	LEVEL = backtrackLevel(learnedClause)
	CONFLICT = false
	undoTheory(LEVEL)
	Clear UNITLIST
	Add the learned clause to UNITLIST
```

## Clause learning

To compute the learned clause for every literal a reason is stored. There are three possibilities what the reason can contain.

* The id of some clause if the literal was assigned during unit propagation
* -1 if the literal is a decision literal `a=b` or a literal that is subsumed by a decision literal like `a!=c`
* -2 if for a variable var every domain value d except for one is forbidden, that is if `a!=d` is true for all but one domain value d' of `a`. Then `a=d'` needs to be true. That case is called entail reason in code and comments.

There are several ways to learn a new clause. The currently implemented method is generalized resolution with regard to a literal.

### Generalized resolution
Generalized resolution with regard to a literal is used by the solver FD solver. It takes all literals from the first clause that are satisfied by an interpretation that falsifies the literal and all literals from the second clause that are satisfied by an interpretation that also satisfies the literal. That means from the first clause all literals that do not entail the resolution literal are taken. From the second clause all literals that do not entail the negation of the resolution literal are taken. A positive resolution literal `var=val` is only entailed by `var=val`. A negative resolution literal `var!=i` is entailed by `var!=i` and by `var=j` for every j in the domain of var that is different from i. Since a literal can only entail literals for the same variable the resolution clause contains all literals from both clauses that regard a different variable than the resolution variable.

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

The following describes the algorithm used for computing the learned clause:

```
analyzeConflict(Clause C)
	If C has only one literal assigned on the current decision level
		Return C
	Find the latest falsified literal lastFalse of C
	r_id = CLAUSEID of lastFalse
	If r_id is -1
		Set dec to be the decision that caused lastFalse
		reason = {dec v neg(dec)}
	Else if r_id is -2
		reason = {var=val1 v var=val2 v ... v var=valn}    // val1, ..., valn are all domain values of the variable var
	Else
		reason = CLAUSELIST[r_id]
	resolvent = resolve(C,lastFalse,reason)     // Resolution is performed on C and reason with regard to the literal lastFalse
	
	Return analyzeConflict(resolvent)        // The solver recursively resolves until analyzeConflict gets a clause with only one literal assigned on the current decision level
```

```
resolve(Clause C, Literal lastFalse, Clause reason)
	Create a new empty clause resolvent
	For every literal lit in C
		If lit.VAR != lastFalse.VAR
			Add lit to resolvent
		Else if lit.VAL!=lastFalse.VAL and lit.EQUAL!=lastFalse.EQUAL
			Add lit to resolvent
		Else if lit falsifies lastFalse
			Add lit to resolvent
	For every literal lit in reason
		If lit does not falsify lastFalse and lit is not in resolvent
			Add lit to resolvent
	Return resolvent
```
