
> [!ex] [Exercise 56 (Chromatic Number One Below Order)](Exercise%2056%20%28Chromatic%20Number%20One%20Below%20Order%29.md): Characterize all graphs $G$ with $\chi(G)=n-1$.

###### Proof.
> [!pf] *Proof.* We show that $\chi(G)=n-1$ if and only if $G$ is obtained from $K_n$ by deleting a nonempty set of edges incident with one vertex.
>
> ($\Rightarrow$) Let $H=\overline{G}$ be the [complement](../../Chapter%201/Definition%2022%20%28Complement%20And%20Decomposition%29.md) of $G$. Since $\chi(G)<n$, $H$ has an edge. Two disjoint edges in $H$ would give two disjoint pairs that can each share a color in $G$. A triangle in $H$ would give three vertices that can share one color in $G$. In either case, assigning fresh colors to all other vertices gives $\chi(G)\leq n-2$, a contradiction. If $H$ has just one edge, its edges have a common endpoint. Otherwise choose two edges $uv$ and $uw$ of $H$. Any edge avoiding $u$ must meet both edges, so it must be $vw$. This would form a triangle. Thus every edge of $H$ is incident with $u$.
>
> ($\Leftarrow$) Suppose all deleted edges are incident with $u$, and some edge $uv$ was deleted. The vertices other than $u$ form a clique, so $\chi(G)\geq n-1$. Color those vertices distinctly and give $u$ the color of $v$. This is a proper coloring with $n-1$ colors. Hence $\chi(G)=n-1$. $\blacksquare$

###### Dependencies.
- [Definition 22 (Complement And Decomposition)](../../Chapter%201/Definition%2022%20%28Complement%20And%20Decomposition%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 123 (140)). Section 4.2, Exercise 9.

#mathematics #graph-theory #exercise
