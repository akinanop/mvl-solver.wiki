N-coloring of a graph is finding a way of coloring with N colors the vertices of a graph (assigning a color to each vertex) such that no two adjacent vertices share the same color. 


Here is an example of encoding of a 3-coloring problem for an undirected graph G with vertices V = {1,2,3,4,5} and edges E = {(1,2),(2,3),(2,4),(3,4),(4,5)}. 

![](https://github.com/akinanop/mvl-solver/blob/master/tests/Graph%20Coloring/graph.png)

Each vertex is represented by a variable, the domain size corresponds to the number of colors (here 3). E.g., literal 1=0 means that the vertex 1 is assigned the color 0.

```
p cnf 5 15
d 1 3
d 2 3
d 3 3
d 4 3
d 5 3
c As clauses we describe the cases that we want to exclude
c i.e, adjacent edges having the same color:
1!=0 2!=0 0
2!=0 3!=0 0
2!=0 4!=0 0
3!=0 4!=0 0
4!=0 5!=0 0
1!=1 2!=1 0
2!=1 3!=1 0
2!=1 4!=1 0
3!=1 4!=1 0
4!=1 5!=1 0
1!=2 2!=2 0
2!=2 3!=2 0
2!=2 4!=2 0
3!=2 4!=2 0
4!=2 5!=2 0

```

The output of the solver (model of this problem) gives you the coloring of the graph:

```
./Solver -solvenc -var 5 -clause 15 -file ../tests/Graph\ Coloring/3col.example 

************************************************************************

Finite Domain Sat Solver

************************************************************************
../tests/Graph Coloring/3col.example 	0.0001	0.0000	 0.0001	

SAT

The model: 
1=0
3=0
5=0
2=1
4=2

```

One can find some real-world graph coloring instances in DIMACS format for graphs [here](http://mat.gsia.cmu.edu/COLOR/instances.html) (files with .col extension). We translate them into N-coloring problems in [Extended DIMACS format](https://github.com/akinanop/mvl-solver/wiki/Extended-DIMACS-format) as shown above.

Example of a file in in DIMACS format for graphs:

```
c SOURCE: Michael Trick (trick@cmu.edu)
p edge 11 20
e 1 2 c this means there is an edge between verteces 1 and 2
e 1 4
e 1 7
e 1 9
e 2 3
e 2 6
e 2 8
e 3 5
e 3 7
e 3 10
e 4 5
e 4 6
e 4 10
e 5 8
e 5 9
e 6 11
e 7 11
e 8 11
e 9 11
e 10 11
```

