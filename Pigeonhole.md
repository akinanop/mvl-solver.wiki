The pigeonhole principle says: it is impossible to fit *n+1* pigeons into *n* holes, such that each hole contains exactly one pigeon. This principle translates into an unsatisfiable FD SAT problem with *n+1* variables of domain *n*: domain declaration express the condition that each pigeon should be placed in some hole, and the clauses express the condition that no two pigeons should be placed in the same hole. The pigeonhole problem for any *n* can be generated with [this script](https://github.com/akinanop/mvl-solver/blob/master/benchmarks/Pigeonhole/pigeon_script.cc).

Here is an example for *n=2*:

```
c This is a pigeonhole problem with 3 pigeons and 2 holes
p cnf 3 5
d 1 2
d 2 2
d 3 2
2!=0 1!=0 0 c read as: "if the pigeon 2 is in the hole 0, then the pigeon 1 is not in the hole 0"
3!=0 1!=0 0
3!=0 2!=0 0
2!=1 1!=1 0
3!=1 1!=1 0
3!=1 2!=1 0
```