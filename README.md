# SAT-solver
Repository for logic SAT-project
## Graph partitioning problem description
The problem deals with a 2*n*-node, $n \in \mathbf{N}$ undirected graph G(*V*,*E*), where *V* is the vertices (nodes) and *E* is the edges on the graph. We are asked to determine whether it is possible to partition the graphs nodes into two disjoint sets of size *n*, *U* and *W*, where the total number of distinct edges *E* that connects node $u \in U$ to a node $w \in W$ is a most *k*. i.e. $k \leq|E|$

The variables used are *v* and *e*. *v* represents the vertices as a Boolean expression.

$$
x_v =
\begin{cases}
1, & \text{if } v \in U (v=u) \\
0, & \text{if } v \in W (v=w)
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

## User documentation

## Instances

## Experiments
