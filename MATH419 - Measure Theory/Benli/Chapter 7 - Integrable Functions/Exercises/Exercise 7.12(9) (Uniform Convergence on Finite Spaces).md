
> [!ex] [Exercise 7.12(9) (Uniform Convergence on Finite Spaces)](Exercise%207.12%289%29%20%28Uniform%20Convergence%20on%20Finite%20Spaces%29.md): Show that if $(f_n)$ is a sequence in $L(X,\mathcal{A},\mu)$ which converges uniformly to $f$ and $\mu(X)<\infty$, then $f\in L(X,\mathcal{A},\mu)$ and $\lim_{n\to\infty}\int f_n\,d\mu=\int f\,d\mu$. (Compare with [exercise 5](Exercise%207.12%285%29%20%28Nonintegrable%20Uniform%20Limit%29.md)).

###### Proof.
> [!pf] *Proof.* **Key idea.** On a finite measure space, a uniform error of at most $\delta$ gives an integral error of at most $\delta\mu(X)$.
>
> The function $f$ is measurable as the pointwise limit of the measurable functions $f_n$ by [Corollary L9.1 (Measurability of Pointwise Limits)](../../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md). Given $\delta>0$, uniform convergence gives $N_\delta$ such that $|f(x)-f_n(x)|\le\delta$ for every $x\in X$ and $n\ge N_\delta$. By [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md), for all $n\ge N_\delta$,
>
> $$
> \int_X |f-f_n|\,d\mu\le \int_X \delta\,d\mu=\delta\mu(X).
> $$
>
> Take $N=N_1$. Since $|f|\le |f_N|+|f-f_N|$, monotonicity and [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md) give
>
> $$
> \int_X |f|\,d\mu\le \int_X |f_N|\,d\mu+\mu(X)<\infty.
> $$
>
> Thus $f\in L(X,\mathcal A,\mu)$ by [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md). By [Proposition 04 (Linearity of The Integral)](../Proposition%2004%20%28Linearity%20of%20The%20Integral%29.md) and [Theorem 28 (Absolute Integrability)](../Theorem%2028%20%28Absolute%20Integrability%29.md), for $n\ge N_\delta$,
>
> $$
> \left|\int_X f_n\,d\mu-\int_X f\,d\mu\right|
> =\left|\int_X(f_n-f)\,d\mu\right|
> \le\int_X|f_n-f|\,d\mu
> \le\delta\mu(X).
> $$
>
> Since $\delta>0$ is arbitrary and $\mu(X)<\infty$, the left-hand side tends to zero.$\blacksquare$

###### Dependencies.
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)
- [Exercise 7.12(5) (Nonintegrable Uniform Limit)](Exercise%207.12%285%29%20%28Nonintegrable%20Uniform%20Limit%29.md)
- [Corollary L9.1 (Measurability of Pointwise Limits)](../../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Proposition 04 (Linearity of The Integral)](../Proposition%2004%20%28Linearity%20of%20The%20Integral%29.md)
- [Theorem 28 (Absolute Integrability)](../Theorem%2028%20%28Absolute%20Integrability%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58), 69 (69)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58), 69 (69)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(9); Section 9: recalled uniform integral convergence.

#mathematics #measure-theory #exercise
