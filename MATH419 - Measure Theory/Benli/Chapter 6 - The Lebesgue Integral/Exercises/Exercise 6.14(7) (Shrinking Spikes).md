
> [!ex] [Exercise 6.14(7) (Shrinking Spikes)](Exercise%206.14%287%29%20%28Shrinking%20Spikes%29.md): In exercises 4,5,6 and 7 let $X=\mathbb{R}$, $\mathcal{A}=\mathcal{L}(\mathbb{R})$ and $\mu=m$ (Lebesgue measure on $\mathbb{R}$).
>
> Let $g_n=n\cdot\chi_{[\frac{1}{n},\frac{2}{n}]}$ and $g=0$.
>
> - Does $g_n$ converge uniformly to $g$?
> - Does the [Monotonce convergence theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) apply?
> - Does the [Fatou’s Lemma](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) apply?

###### Proof.
> [!pf] *Proof.* **Key idea.** To disprove uniform convergence, choose a point inside the interval where $g_n$ has height $n$. This point can depend on $n$.
>
> The negation of uniform convergence is
>
> $$
> \exists\varepsilon>0\ \forall N\in\mathbb{N}\ \exists n\ge N\ \exists x\in\mathbb{R}
> \quad |g_n(x)-g(x)|\ge\varepsilon.
> $$
>
> Fix $\varepsilon=\frac12$. For any $N\ge1$, take $n=N$ and $x=\frac{3}{2n}\in[1/n,2/n]$. Then $|g_n(x)-g(x)|=n\ge\varepsilon$, so $g_n$ does not converge uniformly to $g$.
>
> If $(g_n)$ were increasing, then $g_2(1)\le g_3(1)\le g_4(1)$. But $g_2(1)=2$ and $g_4(1)=0$. The increasing-sequence hypothesis of the [Monotone Convergence Theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) therefore fails.
>
> Each $g_n$ is nonnegative and measurable because it is a positive multiple of the indicator of a closed interval, so [Fatou’s lemma](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) applies. For $x\le0$, $g_n(x)=0$ for every $n$. For each fixed $x>0$, $g_n(x)=0$ once $2/n<x$. Thus $\liminf_{n\to\infty}g_n(x)=0$ for every $x$. By the [definition of the simple-function integral](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md),
>
> $$
> \int_{\mathbb{R}}g_n\,dm
> =n\,m([1/n,2/n])
> =n\left(\frac{2}{n}-\frac{1}{n}\right)=1.
> $$
>
> In this example, Fatou’s inequality is strict.
>
> $$
> \int_{\mathbb{R}}\liminf_{n\to\infty}g_n\,dm=0
> <1=\liminf_{n\to\infty}\int_{\mathbb{R}}g_n\,dm.
> $$
>
> This proves all three claims.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Exercise 9.11(3) (Shrinking Spikes)](../../Chapter%209%20-%20Modes%20of%20Convergence/Exercises/Exercise%209.11%283%29%20%28Shrinking%20Spikes%29.md)
- [Lemma 13 (Fatou’s Lemma)](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Definition 49 (Modes of Function Convergence)](../../Chapter%209%20-%20Modes%20of%20Convergence/Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)
- [Definition 50 (Convergence in Measure)](../../Chapter%209%20-%20Modes%20of%20Convergence/Definition%2050%20%28Convergence%20in%20Measure%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49), 70 (70)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49), 70 (70)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(7); Exercises 9.11(3).

#mathematics #measure-theory #exercise
