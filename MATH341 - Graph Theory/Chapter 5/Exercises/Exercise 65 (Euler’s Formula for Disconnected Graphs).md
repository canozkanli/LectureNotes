
> [!ex] [Exercise 65 (Euler’s Formula for Disconnected Graphs)](Exercise%2065%20%28Euler%E2%80%99s%20Formula%20for%20Disconnected%20Graphs%29.md): Generalize Euler’s Polyhedron Formula to allow disconnected graphs.

###### Proof.
> [!pf] *Proof.* We show that $n-m+r=c+1$, where $n,m,r$ count vertices, edges, and regions, and $c$ counts connected components. Begin with any plane graph $G$.
>
> Then remove one edge on a cycle whenever a cycle exists. The rest of the cycle still connects the endpoints, so $c$ stays fixed. As in the proof of [Euler’s Polyhedron Formula](../Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md), the two regions on opposite sides of the edge merge. Thus $m$ and $r$ both decrease by $1$, while $n$ stays fixed. Hence $n-m+r$ is unchanged at each step.
>
> When no cycles remain, the resulting forest still has $n$ vertices and $c$ components. By [Corollary T05.01 (Size of a Forest)](../../Chapter%202/Corollary%20T05.01%20%28Size%20of%20a%20Forest%29.md), it has $n-c$ edges. It has one region because it encloses no bounded region. Hence the original graph satisfies
>
> $$
> n-m+r=n-(n-c)+1=c+1.
> $$
>
> This gives the desired formula for every plane graph. $\blacksquare$

###### Dependencies.
- [Corollary T05.01 (Size of a Forest)](../../Chapter%202/Corollary%20T05.01%20%28Size%20of%20a%20Forest%29.md)
- [Theorem 50 (Euler’s Polyhedron Formula)](../Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 158 (175)). Section 5.2, Exercise 4.

#mathematics #graph-theory #exercise
