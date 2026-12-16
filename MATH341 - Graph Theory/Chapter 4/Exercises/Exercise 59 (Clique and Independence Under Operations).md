
> [!ex] [Exercise 59 (Clique and Independence Under Operations)](Exercise%2059%20%28Clique%20and%20Independence%20Under%20Operations%29.md): State and prove results analogous to [Proposition 4.15](../Proposition%2022%20%28Coloring%20Joins%29.md) for $\omega$ and $\alpha$ for a disjoint union and the join.

###### Proof.
> [!pf] *Proof.* We show how the [disjoint union](../../Chapter%201/Definition%2023%20%28Union%20And%20Disjoint%20Union%29.md) and [join](../../Chapter%201/Definition%2024%20%28Join%20And%20Wheel%29.md) affect the two parameters:
>
> $$
> \begin{aligned}
> \omega(G\cup H)&=\max\{\omega(G),\omega(H)\},&
> \alpha(G\cup H)&=\alpha(G)+\alpha(H),\\
> \omega(G+H)&=\omega(G)+\omega(H),&
> \alpha(G+H)&=\max\{\alpha(G),\alpha(H)\}.
> \end{aligned}
> $$
>
> In the disjoint union, every clique lies in one factor. An independent set restricts to an independent set in each factor, and the union of two maximum independent sets is independent.
>
> In the join, every cross pair is adjacent. A clique restricts to a clique in each factor, and the union of two maximum cliques is a clique. Every independent set lies in one factor. $\blacksquare$

###### Dependencies.
- [Definition 23 (Union And Disjoint Union)](../../Chapter%201/Definition%2023%20%28Union%20And%20Disjoint%20Union%29.md)
- [Definition 24 (Join And Wheel)](../../Chapter%201/Definition%2024%20%28Join%20And%20Wheel%29.md)
- [Proposition 22 (Coloring Joins)](../Proposition%2022%20%28Coloring%20Joins%29.md)
- [Definition 73 (Clique Number)](../Definition%2073%20%28Clique%20Number%29.md)
- [Definition 74 (Independence Number)](../Definition%2074%20%28Independence%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 124 (141)). Section 4.3, Exercise 1.

#mathematics #graph-theory #exercise
