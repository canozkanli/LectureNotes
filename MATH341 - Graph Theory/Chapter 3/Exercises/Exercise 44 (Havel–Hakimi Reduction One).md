
> [!ex] [Exercise 44 (Havel–Hakimi Reduction One)](Exercise%2044%20%28Havel%E2%80%93Hakimi%20Reduction%20One%29.md): Use the Havel-Hakimi Theorem to determine whether the following sequences are graphic. If so, construct a graph realizing the sequence.
> (a) $3331$  
> (b) $555333$  
> (c) $666333111$  
> (d) $77655432111$  

Sort after every reduction.
###### Solution.
> [!pf] *Solution.* By the [Havel–Hakimi Theorem](../Theorem%2023%20%28Havel%E2%80%93Hakimi%20Theorem%29.md), a nonincreasing sequence with $d_1\leq n-1$ is graphic if and only if the sequence obtained by deleting $d_1$ and subtracting $1$ from the next $d_1$ entries is graphic.
>
> **Key idea.** Re-sort after every reduction. To construct a realization, keep vertex labels attached to their residual degrees and record an edge from the deleted vertex to each vertex whose degree is decreased.
>
> **(a)** $3331\to220$. This is nongraphic because a vertex of degree $2$ would have to meet the vertex of degree $0$.
>
> **(b)** $555333\to44222\to3111\to000$, so the sequence is graphic. Make a triangle on the three degree-$5$ vertices and join each of them to all three remaining vertices.
>
> **(c)** $666333111\to55222110\to4111100\to000000$, so the sequence is graphic. In the first reduction the unsorted list is $55222011$. Sort it so that a $1$ is decreased in the next step. To realize the sequence, start with the graph from (b) and attach one leaf to each of its three degree-$5$ vertices.
>
> **(d)** $77655432111\to6544321111\to433211110\to22111100\to1111000$. The last list is realized by two disjoint edges and three isolated vertices, so the original sequence is graphic. Label the original vertices $a,\ldots,k$ in degree order. Add edges from $a$ to $b,c,d,e,f,g,h$, from $b$ to $c,d,e,f,g,h$, from $c$ to $d,e,f,g$, and from $d$ to $e,f$. Add $ei$ and $jk$ to pair the four vertices with residual degree $1$.
>
> **Exam shortcut.** A sequence of $0$s and $1$s is graphic exactly when the number of $1$s is even, including zero. Pair the degree-$1$ vertices and leave the degree-$0$ vertices isolated. $\blacksquare$

###### Dependencies.
- [Theorem 23 (Havel–Hakimi Theorem)](../Theorem%2023%20%28Havel%E2%80%93Hakimi%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 93 (110)). Section 3.3, Exercise 1.

#mathematics #graph-theory #exercise
