### Decision heuristic
The solver is currently able to use a lazy heuristic that always returns the first unassigned literal it finds, a bookkeeping heuristic that counts literal occurrences and a VSIDS heuristic. None of these heuristics take the domain size of variables into account.The solver [CMV-SAT-1](https://github.com/akinanop/mvl-solver/wiki/Other-solvers#cmv-sat-1) uses an impact-based decision heuristic.

### Literal sorting in clauses
Sorting the literals in clauses by variable would allow to take actions per variable, for example earlier unit propagation and stronger clause learning. The solver [CMV-SAT-1](https://github.com/akinanop/mvl-solver/wiki/Other-solvers#cmv-sat-1) used this technique for clause representation.

### Clause forgetting
Non-chronological backtracking is a newer technique than chronological backtracking and used by all modern SAT solvers because it is more efficient. However, for this technique to be more efficient, clause forgetting is required. So far the solver only learns clauses and never forgets.