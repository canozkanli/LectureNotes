
> [!ex] [Exercise 7.12(10) (Necessity of Domination)](Exercise%207.12%2810%29%20%28Necessity%20of%20Domination%29.md): Show that the condition $|f_n|\le g$ in the Dominated convergence theorem cannot be dropped.

###### Proof.
> [!pf] *Proof.* **Key idea.** Shift a unit interval to the right. Every fixed point eventually lies outside the interval, while its length stays $1$.
>
> On $\mathbb{R}$ with Lebesgue measure $m$, let $f_n=\chi_{[n,n+1)}$ for $n\ge 1$. By [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md) and [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md), each $f_n$ is measurable and integrable, with $\int_{\mathbb R} f_n\,dm=m([n,n+1))=1$. For each $x\in\mathbb{R}$, $f_n(x)=0$ whenever $n>x$, so $f_n\to 0$ pointwise. Yet
>
> $$
> \lim_{n\to\infty}\int_{\mathbb R} f_n\,dm=1
> \ne 0=\int_{\mathbb R}\lim_{n\to\infty}f_n\,dm.
> $$
>
> If $g$ dominated every $f_n$ almost everywhere, then $g\ge 1$ almost everywhere on $[1,\infty)$, since the intervals $[n,n+1)$ cover that set and the union of the exceptional null sets is null. By [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md), $\int_{\mathbb R}|g|\,dm\ge m([1,\infty))=\infty$. Hence the conclusion can fail without an integrable dominator.$\blacksquare$

###### Dependencies.
- [Theorem 29 (Lebesgue Dominated Convergence Theorem)](../Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(10).

#mathematics #measure-theory #exercise
