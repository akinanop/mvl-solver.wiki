This is a list of other finite domain SAT solvers. The only publicly available solver among this list is FD solver.

# FD Solver
The mvl-solver project is based on the solver developed by Hemal A Lal. The original solver can perform chronological backtracking and non-chronological backtracking with clause learning. The available decision heuristic is a bookkeeping heuristic. The algorithms of the solver are very close to the algorithms for propositional logic. Many advantages of finite domain SAT are not used. Due to incorrect resolution the solver is unsound. The code of the solver can be found in the folder [original_solver](https://github.com/akinanop/mvl-solver/tree/master/original_solver).

Paper: Lal, Hemal A. A Finite Domain Satisfiability Solver with Clause Learning and Non-Chronological Backtracking. Diss. University of Minnesota, Duluth, 2005.

A thesis by Anurag Jain describes an extension of the solver by Hemal A Lal. It corrects the problem with resolution and adds the more modern algorithms watched literals and VSIDS. The solver is still very close to boolean SAT solvers, that means unit propagation does not happen as early as it could and learned clauses are slightly weaker than possible. The code of that extension is not available. The solver in [src](https://github.com/akinanop/mvl-solver/tree/master/src) is mostly based on this thesis.

Paper: Jain, Anurag. Watched literals in a finite domain sat solver. Diss. Thesis (MS) University of MinnesotaMajor: Computer science, 2008.

# CAMA
The finite domain solver CAMA uses a different approach for literal representation than the other solvers described here. Instead of storing literals as (var,equals,val) triplets, CAMA stores literals as (var, vals) pairs where vals is the set of all domain values that are allowed for that variable. With that representation every variable occurs at most once in a clause, that means the clauses are shorter. The learned clauses of CAMA are stronger than those of FD solver and due to the different literal representation unit propagation happens earlier. The solver in the [bitvec](https://github.com/akinanop/mvl-solver/tree/master/bitvec) folder uses a similar data structure as CAMA.

Paper: Liu, Cong, Andreas Kuehlmann, and Matthew W. Moskewicz. "Cama: A multi-valued satisfiability solver." Proceedings of the 2003 IEEE/ACM international conference on Computer-aided design. IEEE Computer Society, 2003.

# CMV-SAT-1
This solver uses a similar datastructure as FD Solver, but the algorithms are more advanced. Units are already propagated when a variable gets unit, not when a literal gets unit. The solver uses a stronger learning method than CAMA. Clauses are learned by finding a unique implication variable and not by resolution. There are also some other traits especially developed for finite domain SAT, for details see the paper. Currently no algorithms from this paper are implemented here.

Paper: Jain, Siddhartha, Eoin O’Mahony, and Meinolf Sellmann. "A complete multi-valued SAT solver." International Conference on Principles and Practice of Constraint Programming. Springer, Berlin, Heidelberg, 2010.