
> [!ex] [Exercise 47 (Uniqueness of Cores)](Exercise%2047%20%28Uniqueness%20of%20Cores%29.md): Show that the $k$-core of a graph is well defined (that is, unique).

###### Proof.
> [!pf] *Proof.* By [Definition 62 (Cores and Core Numbers)](../Definition%2062%20%28Cores%20and%20Core%20Numbers%29.md), a $k$-core is a maximal induced subgraph with minimum degree at least $k$.
>
> **Key idea.** Taking the union of the vertex sets can only add neighbors inside the induced subgraph.
>
> Let $H_{1}$ and $H_{2}$ be two $k$-cores, and let $H=G[V(H_{1})\cup V(H_{2})]$. Each vertex of $H$ belongs to at least one $H_{i}$, and all its neighbors in that $H_{i}$ are still present in $H$. Hence $\delta(H)\geq k$. Since $H$ contains both $H_{1}$ and $H_{2}$ as induced subgraphs, maximality gives $H_{1}=H=H_{2}$. $\blacksquare$
>
> **Exam trap.** Degrees are measured inside the induced subgraph. A tree can have vertices of degree at least $2$, yet every nonempty induced subgraph is a forest with a vertex of degree at most $1$. So a tree has no $2$-core.

###### Dependencies.
- [Definition 62 (Cores and Core Numbers)](../Definition%2062%20%28Cores%20and%20Core%20Numbers%29.md)
- [Theorem 26 (Correctness of Core Peeling)](../Theorem%2026%20%28Correctness%20of%20Core%20Peeling%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 95 (112)). Section 3.4, Exercise 1.

#mathematics #graph-theory #exercise
