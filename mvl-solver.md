There are currently three solver versions available in this github repository. This project is based on a finite domain sat solver developed by [Hemal A Lal (2005)](https://github.com/akinanop/mvl-solver/blob/master/literature/Lal_thesis.pdf). The aim was to extend that original solver to a complete state-of-the-art finite domain SAT solver.

# Original solver
The original solver can be found in the folder [original_solver](https://github.com/akinanop/mvl-solver/tree/master/original_solver). The incompleteness of the original solver was pointed out by Anurag Jain (see [here](https://github.com/akinanop/mvl-solver/blob/master/literature/Jain_thesis.pdf)). In addition this version does not use newer SAT solving techniques like watched literals and VSIDS heuristic.

# mvl-solver
The developed solver is available in the [src](https://github.com/akinanop/mvl-solver/tree/master/src) directory. The currently implemented algorithms are chronological backtracking, non-chronological backtracking with bookkeeping and non-chronological backtracking with watched literals. A detailed description of the algorithms can be found in the [Algorithm](https://github.com/akinanop/mvl-solver/wiki/Algorithm) section.  
The solver in src can also be used to generate random benchmark problems, to convert finite domain problems to boolean problems with different encodings and to convert boolean sat problems to finite domain problems. Boolean sat problems are converted to finite domain problems where all variables have the domain {0,1}. The program does not perform any detection of finite domain variables encoded in propositional logic. These additional functions of the solver were taken over from the original solver and are not maintained here.

## Build

The solver is built using the makefile in the project root directory. 
There are two ways to build it:
* For runtime experiments use `make` in the root directory. It builds the solver with the gcc optimization flag `-O3`. 
* For debugging use `make debug` in the root directory. This does not optimize and adds debug information to the compiled code.

## Usage

Non-chronological backtracking:

`path_to_solver/Solver -solvenc -file <string>`

The `-file <string>` parameter is used to set the input file. The solver accepts problems in [extended DIMACS format](https://github.com/akinanop/mvl-solver/wiki/Extended-DIMACS-format).

Additional options:
```
-wl			Use watched literals
-vsids 			Use the vsids decision heuristic
-lazy 			Use the lazy decision heuristic
-verbose		More output
-restart num		num is the number of backtracks before a restart, see the Restarts page for more information
-time num		num is the number of seconds before the solver runs into a timeout
```
The default heuristic for watched literals is VSIDS, without watched literals the bookkeeping heuristic is used.

Chronological backtracking:

`path_to_solver/Solver -solvech -file <string>`

Additional options:
```
-verbose		More output
-time num		num is the number of seconds before the solver runs into a timeout
-lazy 			Use the lazy decision heuristic
```

# Bitvec solver
The [bitvec](https://github.com/akinanop/mvl-solver/tree/master/bitvec) folder contains another version of the solver. It is a reduced version of the solver in src and uses a different data structure for storing literals. The solver in src stores literals as `var = val` or `var != val` where var and val are `int` values and a `bool` value stores whether the literal is positive or negative. The solver in bitvec stores literals as `var = vals` where vals is a bitvector. A literal `3 = 11010` is satisfied if the variable 3 takes on the value 4, 3 or 1. The least significant bit stands for the domain value 0. A 1 in vals means that the corresponding domain value is allowed by the literal. The solver in bitvec is an experimental implementation to compare the data structures and currently only supports non-chronological backtracking with watched literals. The implemented heuristics are a lazy heuristic and VSIDS. The solver is built with the makefile in the bitvec folder.
The default heuristic is the lazy heuristic.

## Build

The makefile for the bitvec solver is in the bitvec folder. The compilation works the same as with the other solver. For runtime experiments use `make`, for debugging use `make debug` in the bitvec folder.

## Usage

Non-chronological backtracking with watched literals:

`path_to_bitvec_solver/Solver -solvenc -file <string>`

Additional options:
```
-vsids 			Use the vsids decision heuristic
-verbose		More output
-time num		num is the number of seconds before the solver runs into a timeout
```
