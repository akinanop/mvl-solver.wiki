
Sometimes the search gets into the wrong direction, so it might be more efficient to restart solving. This technique is implemented in all SAT solvers and will be useful here as well. The reasons for its success are quite interesting from a theoretical point of view:  cf. Carla Gomes, Ryan Williams and Bart Selman: *On the connections between backdoors, restarts, and heavy-tailedness in combinatorial search*, 2003.

Running the mvl-solver with a restart after every 50 or 200 backtracks improved search (wrt number of backtracks) on some [*N*-queens](https://github.com/akinanop/mvl-solver/wiki/Nqueens) problems, as you can see below:

![*N*-queens](https://github.com/akinanop/mvl-solver/blob/master/benchmarks/Nqueens/results/4_100queens_backtracks.png)

There is no significant difference between 50 and 200 restarts:

![restarts on 50 and 200](https://github.com/akinanop/mvl-solver/blob/master/benchmarks/Nqueens/results/4_100queens_wRestarts.png)



