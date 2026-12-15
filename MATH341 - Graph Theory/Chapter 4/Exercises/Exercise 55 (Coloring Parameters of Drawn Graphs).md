
> [!ex] [Exercise 55 (Coloring Parameters of Drawn Graphs)](Exercise%2055%20%28Coloring%20Parameters%20of%20Drawn%20Graphs%29.md): Determine the clique number, independence number, and chromatic number of the following graphs.
>
> ![The four graphs labeled (a), (b), (c), and (d)](../../_attachments/bickle-ex-4-2-3.png)

###### Solution.
> [!pf] *Solution.* In order $(\omega,\alpha,\chi)$, the answers are $(3,2,3)$, $(3,2,3)$, $(3,4,3)$, and $(4,4,4)$. Every clique uses distinct colors, so a clique and a proper coloring of the same size determine both $\omega$ and $\chi$.
>
> **(a)** A triangle gives $\omega\geq3$. Give the common vertex one color and the two other vertices of each triangle the other two colors, giving $\chi\leq3$. For independence, a set containing the common vertex has size $1$. Otherwise it takes at most one vertex from each of the two outer edges. Taking one from each edge gives $\alpha=2$.
>
> **(b)** Give the top and middle vertices color $1$, the middle-left and bottom-right vertices color $2$, and the middle-right and bottom-left vertices color $3$. Each class is independent. The bottom triangle gives $\omega=\chi=3$. For independence, the outer cycle is $C_5$, so a set avoiding the middle vertex has size at most $2$. A set containing the middle vertex can add only the top vertex. The top and middle vertices attain $\alpha=2$.
>
> **(c)** A corner and its two neighboring side midpoints form a triangle. Alternate two colors around the four side midpoints and use the third for all four corners. This gives $\omega=\chi=3$. The corners are independent, and four alternating edges of the outer $C_8$ form a perfect matching. An independent set can take at most one vertex from each matching edge, so $\alpha=4$.
>
> **(d)** The four side midpoints form a $K_4$, including the two edges crossing at the center. Assign four distinct colors to the midpoints. Give the two left corners the color of the right midpoint, and the two right corners the color of the left midpoint. This gives $\omega=\chi=4$. The four corners are independent. An independent set containing a midpoint can contain no other midpoint and at most two corners, so $\alpha=4$. $\blacksquare$

###### Dependencies.
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)
- [Definition 73 (Clique Number)](../Definition%2073%20%28Clique%20Number%29.md)
- [Definition 74 (Independence Number)](../Definition%2074%20%28Independence%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 122 (139)). Section 4.2, Exercise 3.

#mathematics #graph-theory #exercise
