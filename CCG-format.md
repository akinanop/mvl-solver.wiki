### CCG format

There are 3 possible lines in a CCG file:

* Comment line: This line contains comments and can be ignored.

``` c This is a comment line  ```

* Problem line: This line contains information about the problem. It begins with a p. There is exactly one such line for each problem.

```p cnf <NumVertexes> <NumEdges>```

where NumVertexes is the total number of vertexes in the graph, and NumEdges is the number of
edges in the graph.

* Edge line: ```e <VertexName1> <VertexName2>``` 
where VertexName1 and VertexName2 are vertexes. It means that the graph contains an edge between VertexName1 and VertexName2.

### Example

```
c FILE: myciel3.col
c SOURCE: Michael Trick (trick@cmu.edu)
c DESCRIPTION: Graph based on Mycielski transformation. 
c              Triangle free (clique number 2) but increasing
c              coloring number
p edge 11 20
e 1 2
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

