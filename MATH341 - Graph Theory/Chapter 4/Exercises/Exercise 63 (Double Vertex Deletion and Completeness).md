
> [!ex] [Exercise 63 (Double Vertex Deletion and Completeness)](Exercise%2063%20%28Double%20Vertex%20Deletion%20and%20Completeness%29.md): Show that if $\chi(G-u-v)=\chi(G)-2$ for all vertices $u$ and $v$ of $G$, then $G$ is complete.

###### Proof.
> [!pf] *Proof.* We show that every pair of distinct vertices is adjacent. Suppose $u$ and $v$ are nonadjacent. By hypothesis, $G-u-v$ has a proper coloring with $\chi(G)-2$ colors. Give both $u$ and $v$ one new color. Since they are nonadjacent, this extends to a proper coloring of $G$ using $\chi(G)-1$ colors, a contradiction. Therefore $G$ is complete. $\blacksquare$

###### Dependencies.
- [Definition 72 (Chromatic Number and Color Classes)](../Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*. Suggested exercise.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 125 (142)). Section 4.4, Exercise 5.

#mathematics #graph-theory #exercise
