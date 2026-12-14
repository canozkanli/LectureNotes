
> [!ex] [Exercise 6.14(6) (Uniform Convergence with Expanding Support)](Exercise%206.14%286%29%20%28Uniform%20Convergence%20with%20Expanding%20Support%29.md): In exercises 4,5,6 and 7 let $X=\mathbb{R}$, $\mathcal{A}=\mathcal{L}(\mathbb{R})$ and $\mu=m$ (Lebesgue measure on $\mathbb{R}$).
>
> Let $f_n=\frac{1}{n}\cdot\chi_{[0,n]}$. Show that $f_n$ converges uniformly to $f=0$ but $\lim_{n\to\infty}\int f_n\,dm\ne\int f\,dm$. Why does this not contradict the [monotone convergence theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)?

###### Proof.
> [!pf] *Proof.* **Key idea.** The height $1/n$ tends to zero, while the interval length $n$ grows at the rate that keeps the integral equal to $1$.
>
> For every $n\ge1$ and $x\in\mathbb{R}$, $0\le f_n(x)\le 1/n$, with equality in the upper bound at $x=n$. Hence
>
> $$
> \sup_{x\in\mathbb{R}}|f_n(x)-0|=\frac{1}{n}\longrightarrow 0.
> $$
>
> Thus $f_n$ converges uniformly to zero. By [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md), for every $n\ge1$,
>
> $$
> \int_{\mathbb{R}} f_n\,dm=\frac{1}{n}\,m([0,n])=\frac{1}{n}\cdot n=1.
> $$
>
> Consequently, $\lim_{n\to\infty}\int_{\mathbb{R}} f_n\,dm=1$, while $\int_{\mathbb{R}}\lim_{n\to\infty}f_n\,dm=0$.
>
> At $x=1$, $f_1(1)=1>1/2=f_2(1)$, so the increasing-sequence hypothesis of [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) fails. The values also increase at newly included points, since $f_n(n+1)=0<1/(n+1)=f_{n+1}(n+1)$.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(6).

#mathematics #measure-theory #exercise
