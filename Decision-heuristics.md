# Lazy heuristic
The implemented lazy heuristic chooses some literal that occurs in a clause and is not yet assigned. To find such a literal, it goes through all clauses until it finds an unassigned literal. If there is no unassigned literal, the solver returns the invalid literal `-1!=-1`.

```
lazyChooseLiteral()
	For every clause C
		For every literal lit in C
			If lit is unassigned
				Return lit
	Return -1!=-1
```
When watched literals are used, the lazy heuristic only looks at the first watched literal of every clause.

```
lazyWatchedChooseLiteral()
	For every clause C
		If C->WATCHED[0] is unassigned
			return C->WATCHED[0]
	Return -1!=-1
```

# Bookkeeping heuristic
A bookkeeping heuristic chooses the next branching literal based on the state of the solver. The implemented bookkeeping heuristic chooses the literal `var=val` with the highest `POS_OCC - NEG_OCC` value where POS_OCC is the number of clauses that contain `var=val` and NEG_OCC is the number of clauses that contain `var!=val`. Only occurrences in clauses that are not satisfied are counted, that means the counters need to be updated whenever a literal assignment changes. All clauses that get satisfied by the new assignment or are not satisfied anymore when an assignment is undone have to be visited. The bookkeeping approach for unit and conflict detection needs to visit these clauses anyway to update the clause fields when an assignment changes, so this decision heuristic does not require much additional effort. For the watched literals approach where only clauses that watch a newly assigned literal are visited, this decision heuristic is not suitable.

## Additional data structures

In Variable:
```
  int * ATOMCNTPOS;
  int * ATOMCNTNEG;
```
ATOMCNTPOS and ATOMCNTNEG contain the number of literal occurrences with respect to the current assignment. VARLIST[var]->ATOMCNTPOS[val] contains the number of occurrences of var=val and VARLIST[var]->ATOMCNTNEG[val] is the counter for var!=val.

The fields have to be updated at the following algorithm parts:

When a clause C is added (in `BuildFormula` during initialization or with non-chronological backtracking in `learnClause`):
```
	For every literal lit of C
		If lit is of the form `var=val`
			VARLIST[var]->ATOMCNTPOS[val]++
		If lit is of the form `var!=val`
			VARLIST[var]->ATOMCNTNEG[val]++
```

In `undoTheory(level)`:
```
	For every literal `var=val` that was assigned at a higher decision level than level
		For every clause that is not satisfied and contains `var=val`
			VARLIST[var]->ATOMCNTPOS[val]++
		For every clause that is not satisfied and contains `var!=val`
			VARLIST[var]->ATOMCNTNEG[val]++
			
	For every clause that got satisfied at a higher decision level than level
		For every literal lit in the clause with a higher decision level than level
			If lit is positive (var=val)
				VARLIST[var]->ATOMCNTPOS[val]++
			Else									// lit is negative (var!=val)
				VARLIST[var]->ATOMCNTNEG[val]++
```

In `reduceTheory(literal)`:
```
	For every clause that gets satisfied by the literal
		For every unassigned literal lit in the clause
			If lit is positive decrement the corresponding ATOMCNTPOS counter
			Else decrement the corresponding ATOMCNTNEG counter
	Set ATOMCNTPOS and ATOMCNTNEG for literal to 0
```

The `chooseLiteral` function returns the literal for the next guess:
```
chooseLiteral()
	Find unassigned var=val where VARLIST[var]->ATOMCNTPOS[val] - VARLIST[var]->ATOMCNTNEG[val] is highest
	If all literals are assigned
		Return -1!=-1
	Return var=val
```

# VSIDS heuristic
The VSIDS heuristic was designed for non-chronological backtracking. It speeds up the search by focusing on literals that occurred in recently learned clauses. The heuristic maintains a score for every literal. In the beginning, the counters are set to the number of literal occurrences. Whenever a clause is learned, the counters of all literals that occur in the learned clause are incremented. Afterwards all counters are divided by 2. That way the focus lies on literals that occurred in recently learned clauses. A big advantage of the VSIDS heuristic is that it does not need to visit any clauses during propagation and when undoing decisions, that means it can be used with watched literals without requiring much additional effort.
The VSIDS heuristic is implemented as described in [Watched literals in a finite domain sat solver](https://github.com/akinanop/mvl-solver/blob/master/literature/Jain_thesis.pdf). The achieved performance of this implementation regarding the Pigeonhole problem is worse than the results described in the thesis mentioned above. An earlier faulty implementation worked much better for the Pigeonhole problem, the numbers of used decisions and backtracks were similar to the ones reported for VSIDS in the thesis. That implementation used integer scores instead of floating point values. The score then became 0 after a while due to division by 2 and the heuristic behaved like a lazy heuristic.

## Additional data structures

In Variable:
```
  double * VSIDS_SCORE;
  double * VSIDS_SCORE_NEG;
```
VSIDS_SCORE and VSIDS_SCORE_NEG contain the VSIDS scores as described above.  VARLIST[var]->VSIDS_SCORE[val] contains the score of `var=val`, VARLIST[var]->VSIDS_SCORE_NEG[val] is the score for `var!=val`. VSIDS_SCORE and VSIDS_SCORE_NEG need to be arrays of floating point values because of the division by 2.

The fields have to be updated at the following algorithm parts:

In `BuildFormula(CommandLine* cline)` for every parsed clause C:
```
	For every literal lit in C
		If lit is positive
			VARLIST[lit.VAR]->VSIDS_SCORE[lit.VAL]++
		Else
			VARLIST[lit.VAR]->VSIDS_SCORE_NEG[lit.VAL]++
```

In `learnClause(Clause clause)`:
```
	For every literal lit in clause
		If lit is positive
			VARLIST[lit.VAR]->VSIDS_SCORE[lit.VAL]++
		Else
			VARLIST[lit.VAR]->VSIDS_SCORE_NEG[lit.VAL]++
	For every pair (var,val) where var is a variable and val is a possible value of var
		VARLIST[var]->VSIDS_SCORE[val] /= 2
		VARLIST[var]->VSIDS_SCORE_NEG[val] /= 2
```
The `chooseLiteralVSIDS` function returns the literal for the next guess:
```
chooseLiteralVSIDS()
	Find unassigned var=val where VARLIST[var]->VSIDS_SCORE[val] or VARLIST[var]->VSIDS_SCORE_NEG[val] is highest
	If all literals are assigned
		Return -1!=-1
	If VARLIST[var]->VSIDS_SCORE[val] is higher
		Return var=val
	Else
		Return var!=val

```