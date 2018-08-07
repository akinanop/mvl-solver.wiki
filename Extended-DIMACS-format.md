### Extended DIMACS format

The solver accepts the finite domain satisfiability problems formulated in extended DIMACS CNF format, which is an extension of the standard DIMACS CNF format commonly used for Boolean SAT problems. There are 4 possible lines in a DIMACS file:

1. Comment line: This line contains comments and can be ignored.

``` c This is a comment line  ```

2. Problem line: This line contains information about the problem. It begins with a p. There is exactly one such line for each problem.

```p cnf <NumVar> <NumClause>```

where NumVar is the total number of variables in the problem, and NumClause is the number of
clauses in the problem.

3. Domain line: This line contains information about the domain size of a variable. It begins with a d
and is followed by the variable and then by the domain size.

```d <VarName> <DomainSize>```

where VarName is the variable name, and DomainSize is the size of the domain of the variable.
There should be at most one domain line for each variable.

4. Clause line: Each literal is of the form ```<VarName>=<DomainValue>``` or ```<VarName>!=<DomainValue>```. The literals are separated by space. Each clause ends with a 0, which is used as an end-marker, and the variables are represented by numbers from 1 to N where N is the total number of variables in the theory. The range of domain values goes from 0 to `DomainSize - 1`.

### Examples

[Here](https://github.com/akinanop/mvl-solver/wiki/Pigeonhole) you can find the description of the pigeonhole problem and a script to automatically generate it for any *n*.

```
c This is a pigeonhole problem with 3 pigeons and 2 holes
p cnf 3 5
d 1 2
d 2 2
d 3 2
2!=0 1!=0 0
3!=0 1!=0 0
3!=0 2!=0 0
2!=1 1!=1 0
3!=1 1!=1 0
3!=1 2!=1 0
```
Another example is the [n-queens puzzle](https://github.com/akinanop/mvl-solver/wiki/Nqueens).
