
> [!ex] [Exercise 8.13(7) (Power Sequences in Lp)](Exercise%208.13%287%29%20%28Power%20Sequences%20in%20Lp%29.md): Consider the measure space $(\mathbb{N},\mathcal{P}(\mathbb{N}),\mu)$ where $\mu$ is the counting measure. Let $f(n)=\frac{1}{n^a}$. For which $\infty\ge p>1$ is $f\in L_p(X)$?

###### Proof.
> [!pf] *Proof.* **Key idea.** For finite $p$, apply the series test to $\sum_n n^{-ap}$. For $p=\infty$, check whether the sequence is bounded.
>
> Let $1<p<\infty$. By [Exercise 6.14(3)(b) (Integration with Counting Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md),
>
> $$
> \int_{\mathbb N}|f|^p\,d\mu=\sum_{n=1}^{\infty}n^{-ap}.
> $$
>
> By the series test for powers, this is finite exactly when $ap>1$. At $ap=1$, the series is harmonic. Thus [Definition 46 (The Lp Spaces)](../Definition%2046%20%28The%20Lp%20Spaces%29.md) gives $f\in L^p$ exactly when $ap>1$ for finite $p$ in the stated range.
>
> For $p=\infty$, the only counting-measure null set is $\varnothing$, so the essential supremum in [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md) equals the ordinary supremum. If $a\ge 0$, then $n^{-a}\le 1$ for all $n$, with equality at $n=1$, giving $\|f\|_{\infty}=1$. If $a<0$, then $n^{-a}\to+\infty$.
>
> The admissible exponents are therefore $(\max\{1,1/a\},\infty]$ when $a>0$, only $p=\infty$ when $a=0$, and none when $a<0$.$\blacksquare$

###### Dependencies.
- [Definition 46 (The Lp Spaces)](../Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)
- [Exercise 6.14(3) (Integration with Counting Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(7).

#mathematics #measure-theory #exercise
