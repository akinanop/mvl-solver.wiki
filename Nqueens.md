N-queens problem is a generalization of [8-queens puzzle](https://en.wikipedia.org/wiki/Eight_queens_puzzle). It can be formalized as a FD SAT problem in the following way: each variable corresponds to a column of the board, each domain value - to a row. Then an assignment  1=0 means that there is a queen in the first column and first row. (Note we start variable names from 1 and domain from 0). Then for each unsuitable choice of placement of two queens (same row or same diagonal) add a corresponding clause, as in the [pigeonhole problem](https://github.com/akinanop/mvl-solver/wiki/Pigeonhole). [Here](https://github.com/akinanop/mvl-solver/blob/master/tests/Nqueens.cc) is the script to generate n-queen problem for any *n*.

Example:

```
c This is a 4-queens problem
d 1 4
d 2 4
d 3 4
d 4 4
c No two queens appear on the same row:
2!=0 1!=0 0
3!=0 1!=0 0
3!=0 2!=0 0
4!=0 1!=0 0
4!=0 2!=0 0
4!=0 3!=0 0
2!=1 1!=1 0
3!=1 1!=1 0
3!=1 2!=1 0
4!=1 1!=1 0
4!=1 2!=1 0
4!=1 3!=1 0
2!=2 1!=2 0
3!=2 1!=2 0
3!=2 2!=2 0
4!=2 1!=2 0
4!=2 2!=2 0
4!=2 3!=2 0
2!=3 1!=3 0
3!=3 1!=3 0
3!=3 2!=3 0
4!=3 1!=3 0
4!=3 2!=3 0
4!=3 3!=3 0
c No two queens appear on the same diagonals:
1!=0 2!=1 0
1!=0 3!=2 0
1!=0 4!=3 0
1!=1 2!=2 0
1!=1 3!=3 0
1!=2 2!=3 0
2!=0 1!=1 0
2!=0 3!=1 0
2!=0 4!=2 0
2!=1 1!=2 0
2!=1 3!=2 0
2!=1 4!=3 0
2!=2 1!=3 0
2!=2 3!=3 0
3!=0 1!=2 0
3!=0 2!=1 0
3!=0 4!=1 0
3!=1 1!=3 0
3!=1 2!=2 0
3!=1 4!=2 0
3!=2 4!=3 0
3!=2 2!=3 0
4!=0 1!=3 0
4!=0 2!=2 0
4!=0 3!=1 0
4!=1 2!=3 0
4!=1 3!=2 0
4!=2 3!=3 0

```

Below are results of solving the n-queens problems using mvl-solver with different number of [restarts](https://github.com/akinanop/mvl-solver/wiki/Restarts):

## N = 4...100

![all](https://github.com/akinanop/mvl-solver/blob/master/tests/nqueens/4_100queens_backtracks.png)
![restarts on 50 and 200](https://github.com/akinanop/mvl-solver/blob/master/tests/nqueens/4_100queens_wRestarts.png)

## N = 4...200

![restarts on 50 and 200](https://github.com/akinanop/mvl-solver/blob/master/tests/nqueens/4_200queens_wRestarts.png)