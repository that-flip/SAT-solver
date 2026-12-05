# SAT-solver
Repository for logic SAT-project
## Problem description
The problem deals with a 2*n*-node, $n \in \mathbf{N}$ undirected graph G(*V*,*E*), where *V* is the vertices (nodes) and *E* is the edges on the graph. We are asked to determine whether it is possible to partition the graphs nodes into two disjoint sets of size *n*, *U* and *W*, where the total number of distinct edges *E* that connects node $u \in U$ to a node $w \in W$ is a most *k*. i.e. $k \leq |E|$
<!--add question in math terms. add the decision variables and stuff--> The variables used are *v* and *e*. *v* represents the vertices as a Boolean expression.
$\begin{equation*}
v=\begin{cases}
          1 \quad &\text{if} \, v \in U (v=u) \\
          0 \quad &\text{if} \, v \notin U (v=w) \\
     \end{cases}
\end{equation*}$
*e* represents the edges that connect *uw*.
$\begin{equation*}
e=\begin{cases}
          1 \quad &\text{if} \, e=uw (the edge connects the two sets) \\
          0 \quad &\text{if} \, otherwise \\
     \end{cases}
\end{equation*}$
