
> [!ex] [Exercise 62 (Criticality of Mycielskians)](Exercise%2062%20%28Criticality%20of%20Mycielskians%29.md): Show that if $G$ is $k$-critical, then $M(G)$ is $k$-critical.[^erratum]


###### Proof.
> [!pf] *Proof.* We prove the corrected statement. If $G$ is $k$-critical with $k\geq2$, then $M(G)$ is $(k+1)$-critical. By [Mycielski's Theorem](../Theorem%2038%20%28Mycielski%E2%80%99s%20Theorem%29.md), $\chi(M(G))=k+1$. Write $v_i$ for an original vertex, $u_i$ for its added copy, and $w$ for the vertex adjacent to all copies. Since $G$ has no isolated vertices, $M(G)$ has none either. Hence every proper subgraph is contained in a graph obtained by deleting one edge. It suffices to exhibit a proper $k$-coloring after each type of deletion.
>
> For a base edge $v_iv_j$, let $c$ be a proper $(k-1)$-coloring of $G-v_iv_j$. The endpoints must have the same color, say $a$, since otherwise $c$ would color $G$.
>
> (Case I, delete $v_iv_j$.) Keep $c$ on the original vertices and color $w$ with $a$. Give $u_\ell$ the color $c(v_\ell)$ unless it equals $a$, in which case give $u_\ell$ color $k$. The copies avoid $a$, and the only original edge whose endpoints shared a color in $c$ was $v_iv_j$. Both corresponding copies now have color $k$, so all copy-to-original edges are proper.
>
> (Case II, delete $v_i u_j$.) Start with $c$ on the originals and give every copy $u_\ell$ the color $c(v_\ell)$. Recolor $v_j$ with color $k$ and give $w$ color $k$. The original edge $v_iv_j$ is now proper. The recoloring fixes the edge $v_j u_i$, and the other potential conflict is the deleted edge $v_i u_j$.
>
> (Case III, delete $wu_i$.) Color $G-v_i$ with $k-1$ colors, give $v_i$ color $k$, and give every copy its original vertex's color. Give $w$ color $k$. The only copy of color $k$ is $u_i$, and $wu_i$ has been deleted.
>
> Thus every one-edge deletion is $k$-colorable, so $M(G)$ is $(k+1)$-critical. $\blacksquare$

###### Dependencies.
- [Definition 76 (Color-Critical Graphs)](../Definition%2076%20%28Color-Critical%20Graphs%29.md)
- [Definition 75 (Mycielskians)](../Definition%2075%20%28Mycielskians%29.md)
- [Theorem 38 (Mycielski’s Theorem)](../Theorem%2038%20%28Mycielski%E2%80%99s%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 125 (142)). Section 4.4, Exercise 4.

[^erratum]: The printed conclusion has the wrong index. Corrected statement. Show that if $G$ is $k$-critical with $k\geq2$, then $M(G)$ is $(k+1)$-critical. The restriction excludes $G=K_{1}$, whose Mycielskian has an isolated vertex and is not critical.

#mathematics #graph-theory #exercise
