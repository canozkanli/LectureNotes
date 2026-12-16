
> [!ex] [Exercise 61 (Coloring After One Subdivision)](Exercise%2061%20%28Coloring%20After%20One%20Subdivision%29.md): Let $H$ be a graph formed by subdividing a single edge of a nonempty graph $G$. State and prove a result relating $\chi(G)$ and $\chi(H)$.

###### Proof.
> [!pf] *Proof.* We show that $\chi(G)-1\leq\chi(H)\leq\max\{3,\chi(G)\}$. In particular, a single subdivision changes $\chi$ by at most one. Let $uv$ be the [subdivided edge](../../Chapter%201/Definition%2021%20%28Subdivision%29.md), $x$ the new vertex, and $F=G-uv$. Then $F=H-x$, so $\chi(F)\leq\chi(H)$. Adding $uv$ to a minimum coloring of $F$ needs at most one new color, since we can give $u$ a fresh color if the endpoints match. Thus $\chi(G)\leq\chi(H)+1$. Conversely, color $G$ optimally, then give $x$ a color different from both endpoint colors, using a fresh color if needed. This gives $\chi(H)\leq\max\{3,\chi(G)\}$.
>
> If $\chi(G)\geq3$, in fact $\chi(H)=\chi(F)$. A minimum coloring of $F$ with at least three colors extends to $x$. If $\chi(F)=2$, the endpoints have the same color, since otherwise the coloring would also color $G$. Give $x$ the other color. These cases exhaust the possibilities since $\chi(G)\leq\chi(F)+1$.
>
> If $\chi(G)=2$, then $\chi(H)=2$ when $uv$ is a bridge and $\chi(H)=3$ otherwise. For a bridge, swap the two colors on the component of $F$ containing $v$ so $u$ and $v$ match, and give $x$ the other color. If $uv$ lies on a cycle, that cycle was even and becomes odd. Subdividing an edge of $K_3$, $K_2$, or $C_4$ gives a decrease, no change, or an increase, respectively. $\blacksquare$

###### Dependencies.
- [Definition 21 (Subdivision)](../../Chapter%201/Definition%2021%20%28Subdivision%29.md)
- [Definition 41 (Cut-Vertices Bridges and Blocks)](../../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 125 (142)). Section 4.3, Exercise 7.

#mathematics #graph-theory #exercise
