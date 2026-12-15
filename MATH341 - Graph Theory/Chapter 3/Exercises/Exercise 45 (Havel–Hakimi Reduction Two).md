
> [!ex] [Exercise 45 (Havel–Hakimi Reduction Two)](Exercise%2045%20%28Havel%E2%80%93Hakimi%20Reduction%20Two%29.md): Use the Havel-Hakimi Theorem to determine whether the following sequences are graphic. If so, construct a graph realizing the sequence.
> (a) $6442211$  
> (b) $44111111$  
> (c) $9866443211$  
> (d) $88555443222$  

###### Solution.
> [!pf] *Solution.* By the [Havel–Hakimi Theorem](../Theorem%2023%20%28Havel%E2%80%93Hakimi%20Theorem%29.md), a nonincreasing sequence with largest degree $r\leq n-1$ is graphic exactly when deleting $r$ and subtracting $1$ from the next $r$ entries gives a graphic sequence.
>
> **Key idea.** Re-sort after each reduction. Keep the vertex labels attached to their residual degrees and record an edge for every subtraction.
>
> **(a)** $6442211\to331100\to20000$. Only one positive entry remains, so degree $2$ is impossible. The sequence is nongraphic.
>
> **(b)** $44111111\to3111000\to000000$. The sequence is graphic. Join the two degree-$4$ vertices and attach three distinct leaves to each.
>
> **(c)** $9866443211\to755332100$. There are only six other positive degrees, so the degree-$7$ vertex cannot have seven neighbors. The sequence is nongraphic.
>
> **(d)** $88555443222\to7444332221\to333222111\to22221111\to2111111\to111100$. The last sequence is realized by two disjoint edges and two isolated vertices, so the original sequence is graphic. Label the original vertices $a,\ldots,k$ in degree order. Add edges from $a$ to $b,c,d,e,f,g,h,i$, from $b$ to $c,d,e,f,g,h,j$, from $c$ to $d,e,f$, from $d$ to $e,g$, and from $k$ to $e,f$. Add $gh$ and $ij$ to pair the four remaining vertices of residual degree $1$.
>
> **Exam shortcut.** With $p>0$ positive entries, the largest degree can be at most $p-1$, since a vertex of degree $0$ has no neighbors. If $p=0$, the sequence is graphic and the graph has no edges. $\blacksquare$

###### Dependencies.
- [Theorem 23 (Havel–Hakimi Theorem)](../Theorem%2023%20%28Havel%E2%80%93Hakimi%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 93 (110)). Section 3.3, Exercise 2.

#mathematics #graph-theory #exercise
