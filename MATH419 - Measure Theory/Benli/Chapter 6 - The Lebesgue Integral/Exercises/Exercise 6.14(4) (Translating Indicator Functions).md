
> [!ex] [Exercise 6.14(4) (Translating Indicator Functions)](Exercise%206.14%284%29%20%28Translating%20Indicator%20Functions%29.md): In exercises 4,5,6 and 7 let $X=\mathbb{R}$, $\mathcal{A}=\mathcal{L}(\mathbb{R})$ and $\mu=m$ (Lebesgue measure on $\mathbb{R}$).
>
> Let $f_n=\chi_{(n,n+1)}$. Show that $\lim_{n\to\infty}\int f_n\,dm\ne\int\lim_{n\to\infty}f_n\,dm$.

###### Proof.
> [!pf] *Proof.* **Key idea.** The interval $(n,n+1)$ eventually lies to the right of any fixed point and has length $1$ for every $n$.
>
> Fix $x\in\mathbb{R}$ and choose $N\in\mathbb{N}$ with $N>x$. For every $n\ge N$, we have $x<n$, so $f_n(x)=0$. Thus $f_n\to0$ pointwise and $\int_{\mathbb{R}}\lim_{n\to\infty} f_n\,dm=0$.
>
> By [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md), for every $n\ge1$,
>
> $$
> \int_{\mathbb{R}} f_n\,dm=m((n,n+1))=(n+1)-n=1.
> $$
>
> Hence $\lim_{n\to\infty}\int_{\mathbb{R}} f_n\,dm=1\ne0=\int_{\mathbb{R}}\lim_{n\to\infty}f_n\,dm$. The increasing-sequence hypothesis of [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) fails because $f_1(3/2)=1>0=f_2(3/2)$.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49), 66 (66)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49), 66 (66)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(4); Example 9.1(1).

#mathematics #measure-theory #exercise
