# Lazy heuristic
The implemented lazy heuristic chooses some literal that occurs in a clause and is not yet assigned. For that it goes through all clauses until it finds an unassigned literal.

```
chooseLiteral()
	For every clause C
		For every literal lit in C
			If lit is unassigned
				return lit
```

# Bookkeeping heuristic
A bookkeeping heuristic chooses the next branching literal based on the state of the solver. The implemented bookkeeping heuristic chooses the literal `var=val` with the highest `POS_OCC - NEG_OCC` value where POS_OCC is the number of clauses that contain `var=val` and NEG_OCC is the number of clauses that contain `var!=val`. The POS_OCC and NEG_OCC counters need to be updated whenever a literal assignment changes. For that all clauses that get satisfied by the new assignment or are not satisfied anymore when an assignment is undone need to be visited. The bookkeeping approach for unit and conflict detection needs to visit these clauses anyway to update the clause fields when an assignment changes, so this decision heuristic does not require much additional effort, but for the watched literals approach where only clauses that watch the assigned literal need to be visited this decision heuristic is not suitable.

## Additional datastructures

In Variable:
```
  int * ATOMCNTPOS;
  int * ATOMCNTNEG;
```
ATOMCNTPOS and ATOMCNTNEG contain the number of literal occurrences with respect to the current assignment. VARLIST[var]->ATOMCNTPOS[val] contains the number of occurrences of var=val, VARLIST[var]->ATOMCNTPOS[val] is the counter for var!=val.

## Algorithm
```
In undoTheory(level)
	For every literal `var=val` that was assigned at a higher decision level than level
		For every clause that is not satisfied that contains `var=val`
			VARLIST[var]->ATOMCNTPOS[val]++
		For every clause that is not satisfied that contains `var!=val`
			VARLIST[var]->ATOMCNTNEG[val]++
			
	For every clause that got satisfied at a higher decision level than level
		For every literal lit in the clause with a higher decision level than level
			If the literal is positive (var=val)
				VARLIST[var]->ATOMCNTPOS[val]++
			Else									// the literal is negative, var!=val
				VARLIST[var]->ATOMCNTNEG[val]++
			
In reduceTheory(literal)
	For every clause that gets satisfied by the literal
		For every unassigned literal lit in the clause
			If lit is positive decrement the corresponding ATOMCNTPOS counter
			Else decrement the corresponding ATOMCNTNEG counter
	Set ATOMCNTPOS and ATOMCNTNEG for literal to 0

chooseLiteral()
	Return the literal `var=val` where VARLIST[var]->ATOMCNTPOS[val] - VARLIST[var]->ATOMCNTNEG[val] is highest
```

# VSIDS heuristic
The VSIDS heuristic was designed for non-chronological backtracking. It speeds up the search by focusing on literals that occurred in recently learned clauses. The heuristic maintains a score for every literal. In the beginning the counters are set to the number of literal occurrences. Whenever a clause is learned the counters of all literals that occur in the learned clause are incremented. Afterwards all counters are divided by 2. That way the focus lies on literals that occurred in recently learned clauses. A big advantage of the VSIDS heuristic is that it does not need to visit any clauses during propagation and when undoing decisions, that means it can be used with watched literals without requiring much additional effort.

## Additional datastructures

In Variable:
```
  double * VSIDS_SCORE;
  double * VSIDS_SCORE_NEG;
```
VSIDS_SCORE and VSIDS_SCORE_NEG contain the VSIDS scores as described above.  VARLIST[var]->VSIDS_SCORE[val] contains the score of var=val, VARLIST[var]->VSIDS_SCORE_NEG[val] is the score for var!=val. VSIDS_SCORE and VSIDS_SCORE_NEG need to be arrays of floating point values because of the division by 2.

##Algorithm
```
In analyzeConflict when a clause is learned
	For every literal lit in the learned clause
		If lit is positive
			VARLIST[lit.VAR]->VSIDS_SCORE[lit.VAL]++
		Else
			VARLIST[lit.VAR]->VSIDS_SCORE_NEG[lit.VAL]++
	For every pair (var,val) where var is a variable and val is in domain of var
		VARLIST[var]->VSIDS_SCORE[val] /= 2
		VARLIST[var]->VSIDS_SCORE_NEG[val] /= 2

chooseLiteral()
	Find var, val where VARLIST[var]->VSIDS_SCORE[val] or VARLIST[var]->VSIDS_SCORE_NEG[val] is highest
	If VARLIST[var]->VSIDS_SCORE[val] is higher
		return var=val
	Else
		return var!=val

```