
> [!ex] [Exercise 54 (Coloring Parameters of Further Classes)](Exercise%2054%20%28Coloring%20Parameters%20of%20Further%20Classes%29.md): Determine the clique number, independence number, and chromatic number of the graphs in the following classes.
> (a) $G_{r,s}$  
> (b) fans  
> (c) theta graphs $\theta_{i,j,k}$  
> (d) Mobius ladders $M_{n}$  

###### Solution.
> [!pf] *Solution.* A clique requires a different color at each vertex, so $\omega(G)\leq\chi(G)$. An independent set takes at most one endpoint of each edge in a matching.
>
> **(a)** In the [grid](../../Chapter%201/Definition%2027%20%28Grid%29.md) $G_{r,s}$, color the vertex in row $i$ and column $j$ by the parity of $i+j$. If $rs>1$, this proper $2$-coloring and the presence of an edge give $\omega=\chi=2$. The larger parity class has $\lceil rs/2\rceil$ vertices. Visit the vertices row by row, reversing direction in each new row. This is a path through all vertices, and pairing consecutive vertices along it bounds any independent set by $\lceil rs/2\rceil$. Hence $\alpha=\lceil rs/2\rceil$. The singleton grid has all three parameters equal to $1$.
>
> **(b)** A fan on $n$ vertices is $P_{n-1}+K_1$. For $n\geq3$, a path edge and the hub give a triangle. The path needs two colors and its hub needs one more, so $\omega=\chi=3$ by [Proposition 22 (Coloring Joins)](../Proposition%2022%20%28Coloring%20Joins%29.md). Alternating vertices along the path give $\alpha=\lceil(n-1)/2\rceil$, which is optimal by pairing consecutive path vertices. An independent set containing the hub has size $1$. For $n=2$, the fan is $K_2$ and $(\omega,\alpha,\chi)=(2,1,2)$.
>
> **(c)** The theta graph consists of three internally disjoint paths of lengths $i,j,k$ between the same two endpoints. Every cycle is formed by a pair of paths, so a triangle exists exactly when a pair of lengths sums to $3$. A $K_4$ would require four vertices of degree at least $3$, whereas only the two common endpoints have degree $3$. Thus $\omega=3$ if a triangle exists and $\omega=2$ otherwise.
>
> By the [odd-cycle criterion for bipartiteness](../../Chapter%201/Theorem%203%20%28Konig%27s%20Thorem%29.md), $\chi=2$ precisely when $i,j,k$ have the same parity. Otherwise a pair of paths forms an odd cycle. For a proper $3$-coloring, give the two common endpoints distinct colors. On each path, alternate the first two colors through the internal vertices and use the third on the last internal vertex if its color conflicts with the final endpoint. Thus $\chi=3$ in the mixed-parity case.
>
> Let $S=\lfloor i/2\rfloor+\lfloor j/2\rfloor+\lfloor k/2\rfloor$ and let $e$ count the even path lengths. With neither common endpoint selected, the three internal paths give $S$ vertices in a largest independent set. With exactly one selected, a path of length $L$ contributes $\lfloor(L-1)/2\rfloor$ internal vertices, so the total is $1+S-e$. With both selected, if the endpoints are nonadjacent, each path contributes one fewer internal vertex than in the first case, so the total is $S-1$. These counts follow by alternating vertices along each remaining path. Therefore $\alpha=S+1$ if all three lengths are odd, and $\alpha=S$ otherwise.
>
> **(d)** By [Definition 45 (Graph Powers and Harary Graphs)](../../Chapter%202/Definition%2045%20%28Graph%20Powers%20and%20Harary%20Graphs%29.md), $M_{2h}$ is a cycle on labels $0,\ldots,2h-1$ with an added matching joining labels that differ by $h$. For $h=2$, $M_4=K_4$, so $(\omega,\alpha,\chi)=(4,1,4)$. For $h\geq3$, a triangle could use at most one added edge because those edges form a matching. Its other two edges cannot connect antipodal vertices at cycle distance $h$. Hence $\omega=2$.
>
> If $h$ is odd, parity gives a proper $2$-coloring and an independent set of size $h$. The added matching gives the upper bound $h$, so $(\alpha,\chi)=(h,2)$.
>
> If $h\geq4$ is even, a chord and a rim path of length $h$ form an odd cycle. To get three colors, alternate colors $1,2$ on labels $0,\ldots,h-1$ and alternate $2,1$ on labels $h,\ldots,2h-1$. Recolor $0$ and $h-1$ with color $3$ to fix the two rim edges between the halves. This gives $\chi=3$. The only independent sets of size $h$ on the rim are its alternating sets, and each contains antipodal pairs when $h$ is even. Taking the even labels of the first half and the odd labels of the second half except $2h-1$ gives $h-1$ independent vertices. Thus $\alpha=h-1$. $\blacksquare$

###### Dependencies.
- [Definition 27 (Grid)](../../Chapter%201/Definition%2027%20%28Grid%29.md)
- [Definition 34 (Bipartite Graphs And Matchings)](../../Chapter%201/Definition%2034%20%28Bipartite%20Graphs%20And%20Matchings%29.md)
- [Theorem 3 (Konig's Theorem)](../../Chapter%201/Theorem%203%20%28Konig%27s%20Thorem%29.md)
- [Definition 45 (Graph Powers and Harary Graphs)](../../Chapter%202/Definition%2045%20%28Graph%20Powers%20and%20Harary%20Graphs%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)
- [Definition 73 (Clique Number)](../Definition%2073%20%28Clique%20Number%29.md)
- [Definition 74 (Independence Number)](../Definition%2074%20%28Independence%20Number%29.md)
- [Proposition 22 (Coloring Joins)](../Proposition%2022%20%28Coloring%20Joins%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 26 (43), 28 (45), 45 (62), 122 (139)). The problem is Section 4.2, Exercise 2.

#mathematics #graph-theory #exercise
