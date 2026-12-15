
> [!ex] [Exercise 48 (Degeneracy and Monocore Classes One)](Exercise%2048%20%28Degeneracy%20and%20Monocore%20Classes%20One%29.md): Determine the degeneracy of the graphs in the following classes. State whether they are monocore.
> (a) forests  
> (b) $K_{r,s}$, $r\leq s$  
> (c) $W_{n}$  
> (d) $G_{r,s}$  

###### Solution.
> [!pf] *Solution.* By [Definition 63 (Degeneracy and Deletion Sequences)](../Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md), $D(G)$ is the smallest bound on the current degree of deleted vertices in some order. By [Definition 64 (Monocore Graphs)](../Definition%2064%20%28Monocore%20Graphs%29.md), $G$ is $k$-monocore when $D(G)=\delta(G)=k$.
>
> **Key idea.** A deletion order gives an upper bound on $D(G)$. A subgraph of minimum degree $k$ gives $D(G)\geq k$, because the first of its vertices to be deleted still has all its neighbors in that subgraph.
>
> **(a)** In a forest, repeatedly delete a leaf or an isolated vertex, giving $D(G)\leq 1$. If there is an edge, its endpoints give $D(G)\geq 1$. In this case the forest is $1$-monocore exactly when there are no isolated vertices. A nonempty edgeless forest is $0$-monocore.
>
> **(b)** In $K_{r,s}$ with $r\leq s$, the minimum degree is $r$. Delete the vertices in the part of size $s$ first, then delete the remaining isolated vertices. This gives $D(K_{r,s})=r$, so the graph is $r$-monocore.
>
> **(c)** For the [wheel](../../Chapter%201/Definition%2024%20%28Join%20And%20Wheel%29.md) $W_n$, the rim vertices have degree $3$ and the hub has degree $n-1$. Thus $\delta(W_n)=3$. Delete all rim vertices first and the hub last, giving $D(W_n)\leq 3$. Hence $W_n$ is $3$-monocore, including $W_4=K_4$.
>
> **(d)** For $r,s\geq 2$, the grid $G_{r,s}$ has minimum degree $2$ at its corners. Delete vertices row by row, from top to bottom and from left to right within each row. At deletion, only the right and lower neighbors can remain. Thus $D(G_{r,s})=2$ and the grid is $2$-monocore. If one dimension is $1$, the grid is a path and is $1$-monocore for at least two vertices and $0$-monocore for one vertex. $\blacksquare$

###### Dependencies.
- [Definition 24 (Join And Wheel)](../../Chapter%201/Definition%2024%20%28Join%20And%20Wheel%29.md)
- [Definition 63 (Degeneracy and Deletion Sequences)](../Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md)
- [Definition 64 (Monocore Graphs)](../Definition%2064%20%28Monocore%20Graphs%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 95 (112)). Section 3.4, Exercise 3.

#mathematics #graph-theory #exercise
