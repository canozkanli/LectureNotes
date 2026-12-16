
> [!ex] [Exercise 60 (Clique Number Through Blocks)](Exercise%2060%20%28Clique%20Number%20Through%20Blocks%29.md): State and prove a result analogous to [Proposition 4.14](../Proposition%2021%20%28Coloring%20Through%20Blocks%29.md) for $\omega$ over the blocks of a graph.

###### Proof.
> [!pf] *Proof.* We show that $\omega(G)=\max_i\omega(B_i)$, where the $B_i$ are the [blocks](../../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md) of a nonempty graph $G$. Each block is a subgraph of $G$, so $\max_i\omega(B_i)\leq\omega(G)$. Conversely, a clique induces a complete subgraph and hence has no cut-vertex of its own. It lies in a maximal subgraph with this property, which is a block. Taking a maximum clique gives $\omega(G)\leq\max_i\omega(B_i)$. $\blacksquare$

###### Dependencies.
- [Definition 41 (Cut-Vertices Bridges and Blocks)](../../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md)
- [Proposition 21 (Coloring Through Blocks)](../Proposition%2021%20%28Coloring%20Through%20Blocks%29.md)
- [Definition 73 (Clique Number)](../Definition%2073%20%28Clique%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 125 (142)). Section 4.3, Exercise 2.

#mathematics #graph-theory #exercise
