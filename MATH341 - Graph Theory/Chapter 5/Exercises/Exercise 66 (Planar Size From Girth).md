
> [!ex] [Exercise 66 (Planar Size From Girth)](Exercise%2066%20%28Planar%20Size%20From%20Girth%29.md): Let $G$ be a planar graph with girth $g$. Show that $m\leq\frac{g}{g-2}(n-2)$.

###### Proof.
> [!pf] *Proof.* We show the bound for finite girth $g$. Begin with a plane drawing of $G$. If $G$ is disconnected, draw its components side by side and join consecutive components by bridges. This increases the edge count and preserves $n$ and $g$, so it suffices to prove the bound for a connected graph.
>
> Then count the region boundaries. Start with a [spanning tree](../../Chapter%202/Definition%2037%20%28Spanning%20Trees%20and%20Unicyclic%20Graphs%29.md) in the drawing and insert the remaining edges one by one. Each inserted edge lies on a cycle and splits a region into two. It occurs once in each new boundary walk, so the rest of the walk connects its endpoints without using that edge. Each new boundary therefore contains a cycle. After the first insertion, every region has this property, and later insertions preserve it.
>
> Thus each region has length at least $g$. By the boundary count used in the [planar edge bounds](../Theorem%2051%20%28Planar%20Edge%20Bounds%29.md), the total boundary length is $2m$, counting both sides of every edge. Hence $gr\leq 2m$. By [Euler’s Polyhedron Formula](../Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md), $r=2-n+m$, so
>
> $$
> g(2-n+m)\leq 2m
> \quad\Longrightarrow\quad
> (g-2)m\leq g(n-2).
> $$
>
> Since $g\geq3$, division by $g-2$ gives the desired bound. $\blacksquare$

###### Dependencies.
- [Definition 37 (Spanning Trees and Unicyclic Graphs)](../../Chapter%202/Definition%2037%20%28Spanning%20Trees%20and%20Unicyclic%20Graphs%29.md)
- [Theorem 50 (Euler’s Polyhedron Formula)](../Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md)
- [Theorem 51 (Planar Edge Bounds)](../Theorem%2051%20%28Planar%20Edge%20Bounds%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 158 (175)). Section 5.2, Exercise 7.

#mathematics #graph-theory #exercise
