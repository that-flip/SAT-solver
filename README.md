# SAT-solver
Repository for logic SAT-project
## Graph partitioning problem description
The problem deals with a 2*n*-node, $n \in \mathbf{N}$ undirected graph G(*V*,*E*), where *V* is the vertices (nodes) and *E* is the edges on the graph. We are asked to determine whether it is possible to partition the graphs nodes into two disjoint sets of size *n*, *U* and *W*, where the total number of distinct edges *E* that connects node $u \in U$ to a node $w \in W$ is a most *k*. i.e. $k \leq|E|$

The variables used are *v* and *e*. *i* represents a vertex.

$$
x_i =
\begin{cases}
1, & \text{if } i \in U (i=u) \\
0, & \text{if } i \in W (i=w)
\end{cases}
$$

*e* represents the edges that connect *uw*.

$$
y_e=\begin{cases}
1, &\text{if } e=uw \\
0, &\text{otherwise }
\end{cases}
$$

## CNF encoding
The constraints of the problem are:

(1) there must be exactly *n*-nodes in each set *U*, *W*
This means that $\sum_{i=1}^{2n} x_i = n$. To represent this in Python, define the variable

$$
s_{i,j}=\begin{cases}
1, &\text{if for the first i vertices } x_i, j \text{ vertices are true} \\
0, &\text{otherwise }
\end{cases}
$$

Therefore, the sum is true $\iff S_{2n,n}=1 \text{ and } S_{2n,n+1}=0$ with the relation $s_{i,j} \iff (s_{i-1,j} \lor (x_i \land s_{i-1,j-1})$. This relation is a tautology that means there is j true variables in the previous i-1 variables or the current variable is true and there is j-1 true variables in the previous variables. This becomes the CNF: $(s_{i,j} \lor \neg s_{i-1,j}) \land (s_{i,j} \lor \neg x_i \lor \neg s_{i-1,j-1}) \land (\neg s_{i,j} \lor s_{i-1,j} \lor x_i) \land (\neg s_{i,j} \lor s_{i-1,j} \lor s_{i-1,j-1})$.

(2) the number of edges that connect $u \in U$ and $w \in W$ is at most *k*, i.e. $k \leq|E|$.
This is represented by the CNF:
$(\neg x_{i} \lor \neg x_{j} \lor \neg y_e) \land (x_{i} \lor x_{j} \lor \neg y_e) \land (x_{i} \lor \neg x_{j} \lor y_e) \land (\neg x_{i} \lor x_{j} \lor y_e)$.

To represent an edge that connects the two sets *U* and *V*, define 

## User documentation
Input: The user inputs *V*, the set of vertices, *E*, the set of all possible edges as ordered pairs, and *k*, the max number of edges connecting the sets *U* and *W*.

Output: The code should output whether the case they gave is satisfiable or unsatisfiable.

## Instances
Human-analyzable satisfiable case: (this should return satisfiable if I was able to figure out how to do the code sorry)

*V* = {1,2,3,4,5,6}

*U* = {1,2,3}

*W* = {4,5,6}

*E* = {(1,2), (1,3), (2,3), (3,4), (4,5), (4,6), (5,6)}

*k* = 2

Then, only the edge *e* = (2,3) connects *U* and *W* so the problem is satisfiable because $1 \leq 2=k$.

Human-analyzable unsatisfiable case:

Using the same set of vertices *V* = {1,2,3,4,5,6}

*U* = {1,4,5}

*W* = {2,3,6}

*E* = {(1,2), (1,3), (2,3), (3,4), (4,5), (4,6), (5,6)}

*k* = 2

Then, the edges that connect the two sets are {(1,2), (1,3), (3,4), (4,6), (5,6)}. This set of connecting edges has size 5 and $5 \nleq 2$ and therefore, this case is unsatisfiable.

Quick satisfiable case
## Experiments
