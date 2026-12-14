
> [!ex] [Exercise 8.13(5) (Metric Induced by A Norm)](Exercise%208.13%285%29%20%28Metric%20Induced%20by%20A%20Norm%29.md): let $X$ be a set. A function $d:X\times X\to[0,\infty)$ is a metric if
>
> - For all $x,y\in X$, $d(x,y)=0$ if and only if $x=y$,
> - For all $x,y\in X$, $d(x,y)=d(y,x)$.
> - For all $x,y,z\in X$, $d(x,y)\le d(x,z)+d(y,z)$.
>
> If $V$ is a normed linear space with norm $N$, then show that the function $d(u,v)=N(u-v)$ defines a metric on $V$.

###### Proof.
> [!pf] *Proof.* **Key idea.** Use the norm axioms on vector differences. For the triangle inequality, split $u-v=(u-w)+(w-v)$.
>
> Let $u,v,w\in V$. Since $N$ is a norm as in [Definition 44 (Norm and Seminorm)](../Definition%2044%20%28Norm%20and%20Seminorm%29.md), $d(u,v)=N(u-v)\ge 0$, and
>
> $$
> d(u,v)=0\iff N(u-v)=0\iff u-v=0\iff u=v.
> $$
>
> By absolute homogeneity,
>
> $$
> d(u,v)=N\bigl(-(v-u)\bigr)=|-1|N(v-u)=N(v-u)=d(v,u).
> $$
>
> By the triangle inequality for $N$ and the symmetry just proved,
>
> $$
> \begin{aligned}
> d(u,v)&=N\bigl((u-w)+(w-v)\bigr)\\
> &\le N(u-w)+N(w-v)\\
> &=d(u,w)+d(w,v)=d(u,w)+d(v,w).
> \end{aligned}
> $$
>
> Therefore $d$ is a metric on $V$.$\blacksquare$

###### Dependencies.
- [Definition 44 (Norm and Seminorm)](../Definition%2044%20%28Norm%20and%20Seminorm%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(5).

#mathematics #measure-theory #exercise
