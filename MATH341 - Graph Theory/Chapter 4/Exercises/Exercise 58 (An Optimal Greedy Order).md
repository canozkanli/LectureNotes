
> [!ex] [Exercise 58 (An Optimal Greedy Order)](Exercise%2058%20%28An%20Optimal%20Greedy%20Order%29.md): Show that for any graph, there is a vertex order for which greedy coloring produces a minimum coloring.

###### Proof.
> [!pf] *Proof.* We show that ordering vertices by the color classes of a minimum coloring makes greedy coloring optimal. Let $V_1,\ldots,V_k$ be those classes, with $k=\chi(G)$, and process $V_1$ first, then $V_2$, and so on. Inductively, when a vertex of $V_i$ is processed, it has no neighbors in $V_i$. Its earlier neighbors lie in $V_1,\ldots,V_{i-1}$ and have greedy colors at most $i-1$. Thus color $i$ is available and the [greedy algorithm](../Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md) assigns a color at most $i$. The resulting proper coloring uses at most $k$ colors and therefore exactly $k$. $\blacksquare$

###### Dependencies.
- [Theorem 35 (Degeneracy Coloring Bound)](../Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 123 (140)). Section 4.2, Exercise 17.

#mathematics #graph-theory #exercise
