
> [!ex] [Exercise 53 (Coloring Parameters of Graph Classes)](Exercise%2053%20%28Coloring%20Parameters%20of%20Graph%20Classes%29.md): Determine the clique number, independence number, and chromatic number of the graphs in the following classes.
> (a) $Q_{r}$  
> (b) double wheels  
> (c) triangular grids  
> (d) irregular graphs $I_{n}$  

###### Solution.
> [!pf] *Solution.* A [clique](../Definition%2073%20%28Clique%20Number%29.md) uses a different color at each vertex, so $\omega(G)\leq\chi(G)$. To find the largest clique, exhibit one and bound its size from above using a proper coloring or the adjacency restrictions.
>
> **(a)** In the [hypercube](../../Chapter%201/Definition%2028%20%28Hypercube%29.md) $Q_r$ with $r\geq1$, parity of the number of ones in a binary vertex label gives a proper $2$-coloring. An edge gives $\omega(Q_r)=\chi(Q_r)=2$. Pair each label with the label obtained by flipping its first bit. This partitions the vertices into $2^{r-1}$ disjoint edges, so an independent set has at most $2^{r-1}$ vertices. Either parity class has that size, giving $\alpha(Q_r)=2^{r-1}$. If $Q_0=K_1$ is included, all three parameters are $1$.
>
> **(b)** Write the double wheel as $C_m+2K_1$, where the rim has $m\geq3$ vertices and the two hubs are nonadjacent. A clique uses at most one hub and can otherwise use a maximum clique of the rim. Thus $\omega=4$ for $m=3$ and $\omega=3$ for $m\geq4$. An independent set lies entirely in the rim or entirely among the hubs, so $\alpha=\max\{2,\lfloor m/2\rfloor\}$. Both hubs may share a color, and that color is unavailable on the rim. By [Proposition 22 (Coloring Joins)](../Proposition%2022%20%28Coloring%20Joins%29.md), $\chi=1+\chi(C_m)$, giving $3$ for even $m$ and $4$ for odd $m$.
>
> **(c)** Use the [triangular grid coordinates](../../Chapter%202/Exercises/Exercise%2029%20%28Line%20Graphs%20of%20Grids%29.md) $(i,j,k)$ with $i+j+k=\ell$. Each edge transfers one unit between two coordinates, so $i-j$ changes by $\pm1$ or $\pm2$. Thus $i-j\pmod{3}$ is a proper $3$-coloring. For $\ell\geq1$, a unit triangle gives $\omega(T_\ell)=\chi(T_\ell)=3$. If $\ell=0$, both are $1$.
>
> The triangular-grid independence theorem of Geramita, Gregory, and Roberts, as stated by Machacek, gives $\alpha(T_\ell)=\lceil(\ell+1)(\ell+2)/6\rceil$ for $\ell\notin\{2,4\}$. For $T_2$, the three corners are independent and three disjoint edges cover all six vertices, so $\alpha(T_2)=3$. For $T_4$, the six triples with all coordinates even form an independent set. The vertices with a coordinate at least $3$ form three disjoint corner triangles, and the remaining vertices induce a copy of $T_2$ under $(i,j,k)\mapsto(2-i,2-j,2-k)$. This bounds the size of an independent set by $3+3=6$, so $\alpha(T_4)=6$.
>
> **(d)** By [Definition 61 (Irregular Graphs)](../../Chapter%203/Definition%2061%20%28Irregular%20Graphs%29.md), $I_n=(I_{n-2}\cup K_1)+K_1$ for $n\geq4$. Adding the isolated vertex increases $\alpha$ by $1$. Adding the universal vertex increases $\omega$ and $\chi$ by $1$, and the independent set can still attain its size without using that vertex. The starting triples $(\omega,\alpha,\chi)$ are $(2,1,2)$ for $I_2=K_2$ and $(2,2,2)$ for $I_3=P_3$. Hence $\omega(I_n)=\chi(I_n)=\lfloor n/2\rfloor+1$ and $\alpha(I_n)=\lceil n/2\rceil$. $\blacksquare$

###### Dependencies.
- [Definition 28 (Hypercube)](../../Chapter%201/Definition%2028%20%28Hypercube%29.md)
- [Exercise 29 (Line Graphs of Grids)](../../Chapter%202/Exercises/Exercise%2029%20%28Line%20Graphs%20of%20Grids%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)
- [Definition 73 (Clique Number)](../Definition%2073%20%28Clique%20Number%29.md)
- [Definition 74 (Independence Number)](../Definition%2074%20%28Independence%20Number%29.md)
- [Definition 61 (Irregular Graphs)](../../Chapter%203/Definition%2061%20%28Irregular%20Graphs%29.md)
- [Proposition 22 (Coloring Joins)](../Proposition%2022%20%28Coloring%20Joins%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 28 (45), 122 (139)). The double wheel is defined in Chapter 1. The problem is Section 4.2, Exercise 1.
[3] Machacek, J. (2021). *Unique maximum independent sets in graphs on monomials of a fixed degree*. arXiv. [Section 2](https://arxiv.org/pdf/2010.11112#page=3), citing Geramita, Gregory, and Roberts, Theorem 5.4(2).

#mathematics #graph-theory #exercise
