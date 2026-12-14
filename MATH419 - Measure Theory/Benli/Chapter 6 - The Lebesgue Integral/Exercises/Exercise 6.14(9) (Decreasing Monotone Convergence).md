
> [!ex] [Exercise 6.14(9) (Decreasing Monotone Convergence)](Exercise%206.14%289%29%20%28Decreasing%20Monotone%20Convergence%29.md): (A decreasing version of the MCT). Suppose $(f_n)$ is a sequence in $M^+(X,\mathcal{A})$ such that $f_{n+1}\le f_n$ and $\lim_{n\to\infty}f_n=f$. If $\int f_1\,d\mu<\infty$ show that $\lim_{n\to\infty}\int f_n\,d\mu=\int f\,d\mu$.

###### Proof.
> [!pf] *Proof.* **Key idea.** The differences $f_1-f_n$ increase wherever $f_1$ is finite, so the usual Monotone Convergence Theorem applies to them.
>
> Let $A=\{f_1<\infty\}$. By [Exercise 6.14(8)](Exercise%206.14%288%29%20%28Finite%20Integral%20Implies%20Finiteness%29.md), $\mu(X\setminus A)=0$. The limit $f=\inf_n f_n$ is measurable because $\{f<a\}=\bigcup_{n\ge1}\{f_n<a\}$ for every $a\in\mathbb{R}$. By [Integration over Null Sets](../Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md) and [additivity over disjoint sets](../Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md), the integrals of $f_n$ and $f$ over $A$ equal their integrals over $X$.
>
> On $A$ we have $0\le f\le f_n\le f_1<\infty$, so $h_n=f_1-f_n$ is nonnegative and measurable there, and $h_n\uparrow f_1-f$. Put $C=\int_A f_1\,d\mu<\infty$. All the integrals of $f_n$ and $f$ are bounded above by $C$. By [additivity of the nonnegative integral](../Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md) and the [Monotone Convergence Theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) on $A$,
>
> $$
> C-\int_A f_n\,d\mu
> =\int_A h_n\,d\mu
> \longrightarrow \int_A(f_1-f)\,d\mu
> =C-\int_A f\,d\mu.
> $$
>
> Cancelling the finite constant $C$ and using equality of the integrals over $A$ and $X$ gives $\lim_{n\to\infty}\int f_n\,d\mu=\int f\,d\mu$.$\blacksquare$

###### Dependencies.
- [Exercise 6.14(8) (Finite Integral Implies Finiteness)](Exercise%206.14%288%29%20%28Finite%20Integral%20Implies%20Finiteness%29.md)
- [Corollary CL13.01.01 (Integration over Null Sets)](../Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md)
- [Corollary L11.01 (Integral as A Measure)](../Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 50 (50)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 50 (50)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(9).

#mathematics #measure-theory #exercise
