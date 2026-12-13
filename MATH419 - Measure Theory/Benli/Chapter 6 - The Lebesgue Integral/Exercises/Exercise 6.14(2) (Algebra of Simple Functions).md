
> [!ex] [Exercise 6.14(2) (Algebra of Simple Functions)](Exercise%206.14%282%29%20%28Algebra%20of%20Simple%20Functions%29.md): Show that sums and products of simple functions are simple functions.

###### Proof.
> [!pf] *Proof.* Let $\varphi$ and $\psi$ be simple functions on $X$, with ranges $\varphi(X)=\{r_1,\ldots,r_n\}$ and $\psi(X)=\{s_1,\ldots,s_m\}$. For each $x\in X$, choose indices $i$ and $j$ such that $\varphi(x)=r_i$ and $\psi(x)=s_j$. Then $(\varphi+\psi)(x)=r_i+s_j$ and $(\varphi\psi)(x)=r_is_j$. Hence
>
> $$
> \begin{aligned}
> (\varphi+\psi)(X)&\subseteq \{r_i+s_j:1\le i\le n,\ 1\le j\le m\},\\
> (\varphi\psi)(X)&\subseteq \{r_is_j:1\le i\le n,\ 1\le j\le m\}.
> \end{aligned}
> $$
>
> Each set on the right is a subset of $\mathbb{R}$ with at most $nm$ elements. Thus $\varphi+\psi$ and $\varphi\psi$ are simple by [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md).$\blacksquare$

###### Dependencies.
- [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(2).

#mathematics #measure-theory #exercise
