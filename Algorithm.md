The solver uses an extension of the DPLL algorithm that is used for SAT solving. The algorithm only requires a few changes to work with finite domain SAT. The main procedure looks as follows:

```
Repeat until there is a result
	If there is a conflict
		If there are no active guesses
			return UNSAT
		Else
			Do some conflict handling (undo one or more guesses and continue the search in a different direction)
	While there are unit clauses and there is no conflict
		Propagate the unassigned literal of some unit clause
	If there is no conflict
		If all literals are assigned
			return SAT
		Else
			Choose a decision literal and propagate it (make a guess)
```

If there is a conflict and there are no active guesses the formula has to be unsatisfiable and the solver can return UNSAT. If there are active guesses the solver needs to undo one or more guesses such that the conflict is removed and continue the search in another direction. To undo a decision is called backtracking. The number of active guesses is stored in a global variable `LEVEL`.

Unit propagation is a way to simplify the formula. A unit clause is a clause where one literal is unassigned and all other literals are falsified. In such a case for the clause to be true the unassigned literal of the clause has to be set to true. An example would be the clause `1=0 v 1=1 v 2=0 v 2=2 v 3!=0` with the partial assignment `2=1, 3=0, 1!=1`. One literal of the clause needs to be true, all literals except for `1=0` are false, so the assignment can be extended to `2=1, 3=0, 1=0`.

If all literals are assigned and there is no conflict the current assignment satisfies the formula and the solver can return that the formula is satisfiable.

If the formula cannot be simplified any further with unit propagation the solver makes a guess. It chooses some unassigned literal and sets it to true. Which literal is guessed can have a big impact on search time. A satisfiable problem with one solution is solved in linear time if the solver always guesses the correct literal while it will need exponential time if the solver always chooses the wrong literal. To choose a good literal a decision heuristic is used.

## Datastructures

Below is a list of the datastructures used by the algorithm.

### Formula

The Formula class contains the solver algorithms and stores the information necessary to solve the formula.

In VARLIST all variables are stored, for details about the variable information see the Variable class.
```
  vector<Variable *> VARLIST;
```

CLAUSELIST stores all clauses with Clause objects.
```
  vector<Clause *> CLAUSELIST;
```

TIMELIMIT contains the time limit if a time limit is used, TIME_S the start time and TIME_E the end time of the solving part.
```
  int TIMELIMIT;
  double TIME_S;
  double TIME_E;
```
  
LEVEL stores the current decision level, that is the number of active guesses.
```
  int LEVEL;
```
  
BACKTRACKS, DECISIONS, UNITS and ENTAILS are counters for those events. They are only for analysis purposes and not used by the solver.
```
  int BACKTRACKS;
  int DECISIONS;
  int UNITS;
  int ENTAILS;
```

UNITLIST contains the clause indices of all clauses that are currently unit. Clauses that become unit during literal propagation are added to that list.
```
  list <int> UNITLIST;
```
  
UNITCLAUSE contains the index of the last propagated unit clause, this is used with non-chronological backtracking to set the reason for a literal.
```
  int UNITCLAUSE;
```
  
CONFLICT is set to true when a conflict is detected.
```
  bool CONFLICT;
```
  
When a conflict occurs in some clause CONFLICTINGCLAUSE is set to the clause id of that clause. That information is used during conflict analysis with non-chronological backtracking.
```
int CONFLICTINGCLAUSE;
```
  
DECSTACK is a list of all propagated decisions and unit literals. When a literal gets assigned the current length of DECSTACK is stored in VARLIST[var]->ATOMINDEX[val]. This is used with non-chronological backtracking to determine the order of the assignments.
```
  vector <Literal> DECSTACK;
```
  
RESTARTS, LOG, WATCH and heuristic are set according to the options the user chooses. RESTARTS is set with the restarts option, LOG is set to true with the -verbose option, WATCH is set to true with -wl and the heuristic can be set for example with -vsids. For a list of available options see [mvl-solver].
Heuristic is an enum that contains the possible choices for a decision heuristic. It is defined in the file Global.h.
```
  int RESTARTS;
  bool LOG; // verbose
  bool WATCH; //watched literals option
  Heuristic heuristic;
```


### Variable

The Variable class is used to store information per variable. It stores the variable number, the domain size and if the variable is completely assigned the value of the variable. It also stores information for every variable value with arrays. 

It contains the fields that are listed below.

VAR and domain size are the number of the variable and the initial domain size. VAL contains the value that is assigned to the variable or -1 if no value was assigned so far.
```
  int VAR;
  int VAL;
  int DOMAINSIZE;
```

  To store information per literal arrays are used. Every array entry contains information about a different domain value.
  
  ATOMINDEX is used to determine the order at which the literals got assigned. Whenever a new literal gets assigned the number of currently assigned literals is stored in ATOMINDEX. The assignment order of the literals is used for non-chronological backtracking.
```
  int * ATOMINDEX;
```
  
  ATOMLEVEL contains the decision level where the atom got assigned. It is used in undoTheory to determine which assignments need to be undone.
```
  int * ATOMLEVEL;
```
  
  ATOMASSIGN stores the current literal assignment. It contains 1 if the value is set to true, -1 if the value is set to false or 0 if the value is unassigned.
```
  int * ATOMASSIGN;
```
  
  ATOMCNTPOS and ATOMCNTNEG are used by the implemented bookkeeping decision heuristic.
```
  int * ATOMCNTPOS;
  int * ATOMCNTNEG;
```
  
  VSIDS_SCORE and VSIDS_SCORE_NEG are needed for the VSIDS decision heuristic.
```
  double * VSIDS_SCORE;
  double * VSIDS_SCORE_NEG;
```
  
  CLAUSEID stores the reason why a clause was falsified. That reason is used for non-chronological backtracking.
```
  int * CLAUSEID;
```
  
  ATOMWATCHPOS and ATOMWATCHNEG store the clause ids of all clauses that watch the corresponding literal. They are only used with watched literals.
```
  VARRECORD ** ATOMWATCHPOS;
  VARRECORD ** ATOMWATCHNEG;
```
  
  ATOMRECPOS and ATOMRECNEG are used when watched literals are not used. Those fields then contain the clause ids of all clauses where the literal occurs. 
```
  vector<int> * ATOMRECPOS;
  vector<int> * ATOMRECNEG;
```
  
  VARRECORD is a struct to create a double linked list of clause numbers. Every node contains a clause number and a pointer to the next and previous VARRECORD. If there is no next or previous element the pointer is set to NULL.
```
  struct VARRECORD
{
  //c_num = clause number
  int c_num;
  //next = link to next element
  VARRECORD * next;
  VARRECORD * prev;
};
```


### Clause
The clause class stores information per clause.

The vector ATOM_LIST stores the literals of the clause.
```
  vector <Literal> ATOM_LIST;
```

NumUnAss and LEVEL are used by the bookkeeping approach for unit and conflict detection. NumUnAss stores the number of unassigned atoms in the clause with regard to the current assignment and LEVEL contains the decision level at which the clause got satisfied or -1 if the clause is not satisfied yet.
```
  int NumUnAss;
  int LEVEL;
```

With watched literals two literals of every clause are watched, those literals are stored in a Literal array of length two.  
```
  Literal WATCHED[2];
```

  
### Literal
A literal has a variable and a value. If EQUAL is true the literal is `VAR=VAL`, otherwise the literal is `VAR!=VAL`.

```
  int VAR;
  int VAL;
  bool EQUAL;
```



