
> [!ex] [Exercise 7.12(4) (Prove The Integrable Comparison)](Exercise%207.12%284%29%20%28Prove%20The%20Integrable%20Comparison%29.md): Prove [Corollary 7.5](../Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md).

###### Proof.
> [!pf] *Proof.* **Key idea.** Apply monotonicity to the nonnegative functions $|f|$ and $|g|$ to obtain the finite upper bound required for integrability.
>
> Let $f$ be measurable and $g$ integrable, with $|f|\le |g|$. By [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md), $\int |g|\,d\mu<\infty$. Since $|f|$ and $|g|$ are nonnegative and measurable, their integrals are defined in $[0,+\infty]$. By [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md),
>
> $$
> 0\le\int |f|\,d\mu\le\int |g|\,d\mu<\infty.
> $$
>
> The absolute-integral criterion now gives that $f$ is integrable, and the displayed inequality proves the comparison.$\blacksquare$

> [!pf] *Proof.* Let $f:X\to\mathbb{R}$ be measurable and let $g:X\to\mathbb{R}$ be integrable. Suppose $|f(x)|\le |g(x)|$ for every $x\in X$. By the absolute-integral criterion in [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md), $\int_X |g|\,d\mu<\infty$.
>
> Let $\varphi$ be any nonnegative measurable simple function with $\varphi\le |f|$. Then $\varphi\le |g|$, so [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md) gives $\int_X\varphi\,d\mu\le\int_X |g|\,d\mu$. Taking the supremum over all such $\varphi$ gives
>
> $$
> \int_X|f|\,d\mu\le\int_X|g|\,d\mu<\infty.
> $$
>
> Hence $f$ is integrable by the absolute-integral criterion.$\blacksquare$

###### Dependencies.
- [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Corollary T28.01 (Comparison for Integrable Functions)](../Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 52 (52), 57 (57)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 52 (52), 57 (57)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 7.5: proof exercise; Exercises 7.12(4).

#mathematics #measure-theory #exercise
