GT<sub>N</sub> problems are unsatisfiable theories based on the fact that every strict partial order on a set {1, 2, ..., N} has a maximal element (recall that an element k is maximal if there is no other element j such that k < j). A GT<sub>N</sub> problem is satisfiable iff a strict partial order on some N-element set has no maximal element. This is false, thus each GT<sub>N</sub> problem is unsatisfiable.

Variables of a GT<sub>N</sub> theory are *x*<sub>*i*, *j*</sub> such that i, j ∈ { 1, 2, ..., N } and i != j. These are
Boolean variables having domain { 0, 1 }. Thus we are encoding a Boolean logic problem as a Finite domain problem. Intuitively, *x*<sub>*i*, *j*</sub> encodes the proposition i ≺ j. 

We need to encode that ≺ is a strict partial order:

**Irreflexivity** is taken care of by the fact that we only have  *x*<sub>*i*, *j*</sub> for i!=j. Clauses { *x*<sub>*i*, *j*</sub> = 0, *x*<sub>*j*, *i*</sub> = 0 }, with i, j ∈ { 1, ..., N } and i < j, ensure **anti-symmetry**, and clauses { *x*<sub>*i*, *j*</sub> = 0, *x*<sub>*j*, *k*</sub> = 0, *x*<sub>*i*, *k*</sub> = 1 }, with i, j, k ∈ { 1, ..., N } and i, j, k all distinct, ensure **transitivity**.

Then we state that there is no maximal element: using the clauses { *x*<sub>*k*, *j*</sub> = 1 | k != j and j ∈ {1, ..., N} } where k ∈ {1, ..., N}. Intuitively it says that every element k has a successor.

We show the GT<sub>N = 3</sub> instance below. There are 6 Boolean variables *x*<sub>*i*, *j*</sub> such that i != j
and i, j ∈ {1, 2, 3}. In the clauses given below, the first three clauses ensure anti-symmetry,
the next six ensure transitivity and the last three are successor clauses providing contradiction.

x<sub>1,2 </sub>= 0 x<sub>2,1 </sub>= 0

x<sub>1,3 </sub>= 0 x<sub>3,1</sub> = 0

x<sub>2,3 </sub>= 0 x<sub>3,2 </sub>= 0

x<sub>1,2 </sub>= 0 x<sub>2,3 </sub>= 0 x<sub>1,3</sub>= 1

x<sub>1,3 </sub>= 0 x<sub>3,2</sub> = 0 x<sub>1,2 </sub>= 1

x<sub>2,1</sub> = 0 x<sub>1,3 </sub>= 0 x<sub>2,3 </sub>= 1

x<sub>2,3 </sub>= 0 x<sub>3,1 </sub>= 0 x<sub>2,1 </sub>= 1

x<sub>3,1</sub> = 0 x<sub>1,2</sub> = 0 x<sub>3,2 </sub>= 1

x<sub>3,2 </sub>= 0 x<sub>2,1 </sub>= 0 x<sub>3,1 </sub>= 1

x<sub>1,2 </sub>= 1 x<sub>1,3</sub> = 1

x<sub>2,1 </sub>= 1 x<sub>2,3 </sub>= 1

x<sub>3,1 </sub>= 1 x<sub>3,2</sub> = 1

Reference: Jain A. *Watched Literals in a Finite Domain SAT Solver*, Master Thesis, 2008 (pp.60-61).