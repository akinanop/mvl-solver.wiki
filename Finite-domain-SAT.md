### Definitions

We have a finite set V of **variables**. Each variable v ∈ V has an associated finite set of symbols, the **domain of v**, denoted by dom(v).

A **literal** is an expression of the form v = x or v != x, where v ∈ V and x ∈ dom(v). A literal of the form v = x is called positive; a negative literal on the other hand is of the form  v != x.

A **clause** is a finite set of literals. A **theory** is a finite set of clauses.


An **interpretation** is a function mapping each variable v ∈ V to a value from dom(v).
An interpretation I satisfies a positive literal v = x if I(v) = x, and satisfies a negative literal
v != x if I(v) != x. An interpretation satisfies a clause if it satisfies at least one of the literals from the clause and it satisfies a theory if it satisfies each of the clauses in the theory. An
interpretation that satisfies a theory is called a **model** of the theory. It is often convenient
to represent an interpretation by the set of positive literals it satisfies.

To solve **the finite satisfiability problem** is to determine whether a given theory has a model. If there exists a model then the theory is satisfiable; otherwise it is unsatisfiable.


### Examples
 
Take V = {A,B,C}, with dom(A) = {0, 1, 2}, dom(B) = {0, 1, 2, 3}, and
dom(C) = {0, 1, 2, 3, 4}. Consider the following *satisfiable* theory:

``` 
{ {A = 0},
{A = 2, B = 2},
{A != 1,C = 2},
{B = 1,C != 1},
{A = 1, B = 1,C != 2} } 
```

Interpretation ```{A = 0, B = 2, C = 0}``` satisfies the given theory and is therefore a model of the theory.

*Unsatisfiable* Theory:
``` 
{ {A = 0},
{A = 1, B = 2},
{A = 2, B = 1} } 
```

To solve the FD SAT problem using the mvl-solver you first need to formulate it using [Extended DIMACS format](https://github.com/akinanop/mvl-solver/wiki/Extended-DIMACS-format).