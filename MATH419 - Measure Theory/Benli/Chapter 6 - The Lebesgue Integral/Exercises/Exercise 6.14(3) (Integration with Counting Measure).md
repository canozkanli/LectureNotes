
> [!ex] [Exercise 6.14(3) (Integration with Counting Measure)](Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md): Let $X=\mathbb{N}$, $\mathcal{A}=\mathcal{P}(\mathbb{N})$ and let $\mu$ be the counting measure (See [Example 3.8](../../Chapter%203%20-%20Measure%20Theory/Definition%2010%20%28Measure%29.md)).
>
> (a) Show that every function $f:\mathbb{N}\to[0,\infty]$ is measurable.
>
> (b) Find an explicit formula for $\int f\,d\mu$.
>
> (c) Interpret the [Monotone Convergence Theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) and the [Fatou’s Lemma](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) in this setting.

###### Proof.
> [!pf] *Proof.* **Key idea.** Partition $\mathbb{N}$ into singletons. Each singleton contributes one term to the sum because its counting measure is $1$.
>
> **(a)** Let $f:\mathbb{N}\to[0,\infty]$. For every $a\in\mathbb{R}$, the set $\{n\in\mathbb{N}:f(n)>a\}$ belongs to $\mathcal{P}(\mathbb{N})$. Hence $f$ is measurable by [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md).
>
> **(b)** By [Corollary L11.01 (Integral as A Measure)](../Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md), $\lambda(E)=\int_E f\,d\mu$ defines a measure. If $f(n)<\infty$, then $\lambda(\{n\})=f(n)\mu(\{n\})=f(n)$ by [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md). If $f(n)=+\infty$, then $t\chi_{\{n\}}\le f\chi_{\{n\}}$ for every finite $t\ge0$, so $\lambda(\{n\})\ge t\mu(\{n\})=t$ by [Definition 41 (Integral of A Nonnegative Function)](../Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md). Thus $\lambda(\{n\})=+\infty$ in this case. By countable additivity,
>
> $$
> \int f\,d\mu
> =\lambda(\mathbb{N})
> =\sum_{n=1}^{\infty}\lambda(\{n\})
> =\sum_{n=1}^{\infty}f(n).
> $$
>
> **(c)** Let $f_k:\mathbb{N}\to[0,\infty]$. If $f_k(n)\uparrow f(n)$ for every $n$, then [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) together with part (b) gives
>
> $$
> \lim_{k\to\infty}\sum_{n=1}^{\infty}f_k(n)
> =\sum_{n=1}^{\infty}f(n).
> $$
>
> For any sequence of such functions, [Lemma 13 (Fatou’s Lemma)](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) together with part (b) gives
>
> $$
> \sum_{n=1}^{\infty}\liminf_{k\to\infty}f_k(n)
> \le\liminf_{k\to\infty}\sum_{n=1}^{\infty}f_k(n).
> $$
>
> The series and limits are interpreted in $[0,\infty]$.$\blacksquare$

###### Dependencies.
- [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md)
- [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md)
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Corollary L11.01 (Integral as A Measure)](../Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Definition 10 (Measure)](../../Chapter%203%20-%20Measure%20Theory/Definition%2010%20%28Measure%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Lemma 13 (Fatou’s Lemma)](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(3).

#mathematics #measure-theory #exercise
