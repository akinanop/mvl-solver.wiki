### CCG format

There are 3 possible lines in a CCG file:

* Comment line: This line contains comments and can be ignored.

``` c This is a comment line  ```

* Problem line: This line contains information about the problem. It begins with a p. There is exactly one such line for each problem.

```p edge <NumVertexes> <NumEdges>```

where NumVertexes is the total number of vertexes in the graph, and NumEdges is the number of
edges in the graph.

* Edge line: 

```e <VertexName1> <VertexName2>``` 

where VertexName1 and VertexName2 are vertexes. It means that the graph contains an edge between VertexName1 and VertexName2.

### Example

 ![](https://github.com/akinanop/mvl-solver/blob/master/tests/Graph%20Coloring/graph.png)

This graph is represented in the CCG format in the following way:

```
c this is the graph with vertices {1,2,3,4,5} and edges {(1,2),(2,3),(2,4),(3,4),(4,5)}
p edge 5 5
e 1 2
e 2 3
e 2 4
e 3 4
e 4 5
```
