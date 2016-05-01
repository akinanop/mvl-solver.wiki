A pebbling graph is a finite acyclic directed graph whose nodes are clauses – with no variables in common between clauses – such that each node has indegree 0 or 2 and outdegree 0 or 1. A pebbling of a pebbling graph G is an interpretation I s.t. for all nodes C of G, if I satisfies every predecessor of C, then I satisfies the clause C.

For a pebbling graph G, the corresponding pebbling problem is constructed from G as follows. Nodes with indegree 0 are called source nodes. Nodes with outdegree 0 are called target nodes. We construct a theory that will be satisfied only by a pebbling that satisfies no target nodes. Since no such pebbling exists, the theory will be unsatisfiable (and in general this will be "hard" to prove). More precisely,

* For every source node C, we include the clause C.
* For every target node { L<sub>1</sub>,...,L<sub>n </sub> } we include the clauses { ~L <sub>1</sub> , ..., ~L<sub>n</sub> }, where ~L is the complement of the literal.
* For every node C of indegree 2, where the predecessors of C are { L<sub>1</sub>,...,L<sub>m </sub> }  and
{ L<sub>1</sub>,...,L<sub>n </sub> } , we include all clauses { ~L<sub>i</sub> , ~L<sub>j</sub> }∪C, where i ∈ { 1, ..., m} and j ∈ { 1, ..., n }.
The pebbling problem given below is constructed from a pebbling graph having three
nodes. Two source nodes and one target node. The source nodes contribute the first two
clauses. The target node { 3 = 1, 4 = 1 } accounts for the next two clauses. The remaining
clauses are included owing to the target node with indegree 2 having the source nodes as
predecessors.

``` 
1 = 0 1 = 1 1 = 2
2 = 0 2 = 1 2 = 2
3 != 1
4 != 1
1 != 0 2 != 0 3 = 1 4 = 1
1 != 0 2 != 1 3 = 1 4 = 1
1 != 0 2 != 2 3 = 1 4 = 1
1 != 1 2 != 0 3 = 1 4 = 1
1 != 1 2 != 1 3 = 1 4 = 1
1 != 1 2 != 2 3 = 1 4 = 1
1 != 2 2 != 0 3 = 1 4 = 1
1 != 2 2 != 1 3 = 1 4 = 1
1 != 2 2 != 2 3 = 1 4 = 1
```
