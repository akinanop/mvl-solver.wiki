
Sometimes the search gets into the wrong direction, so it might be more efficient to restart solving. This technique implemented in all SAT solvers and will be useful here as well. The reasons for its success are quite interesting from a theoretical point of view:  cf. Carla Gomes, Ryan Williams and Bart Selman: *On the connections between backdoors, restarts, and heavy-tailedness in combinatorial search*, 2003.

 **nqueens**: In the n-queens problem the # of backtracks and solving times are not related to the number of clauses, which grows progressively (and quite excessively - each clause expresses two inequalities, see [Examples](https://github.com/akinanop/mvl-solver/blob/master/EXAMPLES.md)). 

Some preliminary numbers, for n = 4...100 with restarts on 200:

![N-queens](https://github.com/akinanop/mvl-solver/blob/master/tests/results_nqueens.jpg.png)

for n=4...200 (37/100 timeouts of 1hour not represented on this graph)
![N-queens](https://github.com/akinanop/mvl-solver/blob/master/tests/nqueens.png)

Queens | Backtracks (no restarts)| Time (nr) (sec)| Backtracks (w/ # restarts on # conflicts)| Time (wr)
-----------|---------------|--------|---|----
60 | - | timeout 1 hour 
57 | - | segfault on ~1700 backtack:( |  299 (1 on 200) | 80 
55| 91 | 23
50 | 0 | 0
 40 | 73 | 3
30 | 40 | 1
26| 2 | 0
 25| 315 | 6
24| 1796 | 12 | 781 (1 on 700), 497 (2 on 200) | 3
23 | 0 | 0
22 | 127 |1
21 | 115 | 0
 20 | 0 | 0 
19 | 956 | 3

