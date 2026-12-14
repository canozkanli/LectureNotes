
> [!ex] [Exercise 7.12(13) (Nonnegative Continuous Improper Integrals)](Exercise%207.12%2813%29%20%28Nonnegative%20Continuous%20Improper%20Integrals%29.md): Consider the space $X=[0,\infty)$ with the Lebesgue measure. If $f:[0,\infty)\to[0,\infty)$ is a continuous function show that
>
> $$
> \int f\,dm=\lim_{R\to\infty}\int_0^R f(x)\,dx
> $$

###### Proof.
> [!pf] *Proof.* **Key idea.** Integrate over $[0,n]$ first, then let these intervals grow to cover $[0,\infty)$. Continuity gives agreement with the Riemann integral on each finite interval, and monotone convergence gives the integral over the half-line.
>
> For $n\ge 1$, set $f_n=f\chi_{[0,n]}$ on $X=[0,\infty)$. Each $f_n$ is measurable because $f$ is continuous and $[0,n]$ is measurable. Since $f\ge 0$ and $[0,n]\subseteq[0,n+1]$, we have $0\le f_n\le f_{n+1}$. For each $x\in X$, $f_n(x)=f(x)$ once $n\ge x$. Thus $f_n\uparrow f$ pointwise, and [Theorem 27 (Monotone Convergence Theorem)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) gives
>
> $$
> \int_X f\,dm
> =\int_X\lim_{n\to\infty} f_n\,dm
> =\lim_{n\to\infty}\int_X f_n\,dm.
> $$
>
> For each $n$, [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md) gives the integral over $[0,n]$. Since the restriction of $f$ to $[0,n]$ is continuous, it is bounded and Riemann integrable there by continuity on a compact interval and [Theorem 30 (Continuous Functions Are Riemann Integrable)](../Theorem%2030%20%28Continuous%20Functions%20Are%20Riemann%20Integrable%29.md). The last equality below follows from [Theorem 31 (Riemann and Lebesgue Integrals Agree)](../Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md).
>
> $$
> \int_X f_n\,dm
> =\int_X f\chi_{[0,n]}\,dm
> =\int_{[0,n]} f\,dm
> =\int_0^n f(x)\,dx.
> $$
>
> Combining the two displays gives $\int_X f\,dm=\lim_{n\to\infty}\int_0^n f(x)\,dx$. Finally, for $n\le R<n+1$, nonnegativity gives
>
> $$
> \int_0^n f(x)\,dx
> \le \int_0^R f(x)\,dx
> \le \int_0^{n+1} f(x)\,dx.
> $$
>
> Therefore $\lim_{R\to\infty}\int_0^R f(x)\,dx=\int_X f\,dm$, with $+\infty$ allowed.$\blacksquare$

###### Dependencies.
- [Theorem 31 (Riemann and Lebesgue Integrals Agree)](../Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Theorem 30 (Continuous Functions Are Riemann Integrable)](../Theorem%2030%20%28Continuous%20Functions%20Are%20Riemann%20Integrable%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(13).

#mathematics #measure-theory #exercise
