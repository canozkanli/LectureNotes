
> [!ex] [Exercise 57 (Bipartite Independence Number)](Exercise%2057%20%28Bipartite%20Independence%20Number%29.md): Prove or disprove: The independence number of a bipartite graph is the size of its largest partite set.

###### Proof.
> [!pf] *Proof.* We disprove the statement with a connected bipartite graph. Start with an edge $uv$, attach leaves $a_1,a_2$ to $u$, and attach leaves $b_1,b_2$ to $v$. Its [partite sets](../../Chapter%201/Definition%2034%20%28Bipartite%20Graphs%20And%20Matchings%29.md) are $\{u,b_1,b_2\}$ and $\{v,a_1,a_2\}$, each of size $3$. All four leaves form an independent set. The disjoint edges $ua_1$ and $vb_1$ each contribute at most one vertex to any independent set, and only two vertices lie outside these edges. Thus $\alpha(G)=4$. $\blacksquare$

###### Dependencies.
- [Definition 34 (Bipartite Graphs And Matchings)](../../Chapter%201/Definition%2034%20%28Bipartite%20Graphs%20And%20Matchings%29.md)
- [Definition 74 (Independence Number)](../Definition%2074%20%28Independence%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 123 (140)). Section 4.2, Exercise 14.

#mathematics #graph-theory #exercise
