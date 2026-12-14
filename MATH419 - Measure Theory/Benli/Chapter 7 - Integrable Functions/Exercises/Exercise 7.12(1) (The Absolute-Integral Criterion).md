
> [!ex] [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md): Show that a measurable function $f:X\to\mathbb{R}$ is integrable if and only if $\int|f|\,d\mu$ is finite.

###### Proof.
> [!pf] *Proof.* **Key idea.** The absolute value adds the two nonnegative parts of $f$, so finiteness of the absolute integral is equivalent to finiteness of both part integrals.
>
> Since $f$ is measurable, its positive and negative parts are nonnegative measurable functions and satisfy $|f|=f^++f^-$. These properties follow from [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md). By [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md), additivity applies to these two parts even if their integrals are infinite.
>
> $$
> \int |f|\,d\mu
> =\int(f^++f^-)\,d\mu
> =\int f^+\,d\mu+\int f^-\,d\mu.
> $$
>
> If $f$ is integrable, both terms on the right are finite by [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md), so $\int|f|\,d\mu<\infty$. Conversely, if $\int|f|\,d\mu<\infty$, each term on the right is bounded above by their finite sum, since both terms are nonnegative. Hence both are finite, and $f$ is integrable by the same definition.$\blacksquare$

###### Dependencies.
- [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 51 (51), 57 (57)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 51 (51), 57 (57)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 7.1: absolute-integrability exercise; Exercises 7.12(1).

#mathematics #measure-theory #exercise
