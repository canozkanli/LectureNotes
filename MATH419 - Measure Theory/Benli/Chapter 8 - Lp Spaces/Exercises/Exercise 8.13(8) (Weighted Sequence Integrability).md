
> [!ex] [Exercise 8.13(8) (Weighted Sequence Integrability)](Exercise%208.13%288%29%20%28Weighted%20Sequence%20Integrability%29.md): Consider the measure space $(\mathbb{N},\mathcal{P}(\mathbb{N}),\mu)$ where $\mu$ is defined by $\mu(E)=\sum_{n\in E}\frac{1}{n^2}$. Consider the function $f(n)=\sqrt{n}$. Show that $f\in L_p(X)$ if and only if $1\le p<2$.

###### Proof.
> [!pf] *Proof.* **Key idea.** In the integral of $f^p$, each point $n$ contributes $f(n)^p$ multiplied by its mass $\mu(\{n\})=n^{-2}$.
>
> Let $1\le p<\infty$. Since $f(n)=\sqrt n$, we have $|f(n)|^p=n^{p/2}$. For each $N\ge 1$, define the nonnegative simple function
>
> $$
> h_N=\sum_{n=1}^N n^{p/2}\chi_{\{n\}}.
> $$
>
> At each fixed $k\in\mathbb N$, $h_N(k)=0$ when $N<k$ and $h_N(k)=k^{p/2}$ when $N\ge k$. Thus $h_N\uparrow |f|^p$ pointwise. For each $N$, [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) gives
>
> $$
> \int_{\mathbb N}h_N\,d\mu
> =\sum_{n=1}^N n^{p/2}\mu(\{n\})
> =\sum_{n=1}^N n^{p/2}\frac{1}{n^2}
> =\sum_{n=1}^N\frac{1}{n^{2-p/2}}.
> $$
>
> Since $h_N\uparrow |f|^p$, [Theorem 27 (Monotone Convergence Theorem)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) gives
>
> $$
> \int_{\mathbb N}|f|^p\,d\mu
> =\lim_{N\to\infty}\int_{\mathbb N}h_N\,d\mu
> =\lim_{N\to\infty}\sum_{n=1}^N\frac{1}{n^{2-p/2}}
> =\sum_{n=1}^{\infty}\frac{1}{n^{2-p/2}}.
> $$
>
> By the series test for powers, the sum is finite exactly when $2-p/2>1$, equivalently $p<2$. At $p=2$, it is the harmonic series. Thus [Definition 46 (The Lp Spaces)](../Definition%2046%20%28The%20Lp%20Spaces%29.md) gives the stated range of finite exponents.
>
> For $p=\infty$, every singleton has positive measure. Hence the essential supremum in [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md) equals $\sup_{n\ge 1}\sqrt n=+\infty$. Therefore $f\in L^p$ exactly when $1\le p<2$.$\blacksquare$

###### Dependencies.
- [Definition 46 (The Lp Spaces)](../Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Exercise 3.1.1(10) (Weighted Measure on Natural Numbers)](../../Chapter%203%20-%20Measure%20Theory/Exercises/Exercise%203.1.1%2810%29%20%28Weighted%20Measure%20on%20Natural%20Numbers%29.md)
- [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(8).

#mathematics #measure-theory #exercise
