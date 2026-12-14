
> [!ex] [Exercise 7.12(5) (Nonintegrable Uniform Limit)](Exercise%207.12%285%29%20%28Nonintegrable%20Uniform%20Limit%29.md): Find a sequence of functions $(f_n)$ in $L(X,\mathcal{A},\mu)$ which converges uniformly to a function $f$ which is not in $L(X,\mathcal{A},\mu)$.

> [!rem] Existing class-note hint: the harmonic series diverges. Existing class annotation: “exercise'ları çözecekmişsiz, ikinci mt'de çıkabilirmiş.” The class note places this prompt immediately before the dominated convergence theorem.

###### Proof.
> [!pf] *Proof.* **Key idea.** The terms of the harmonic series tend to zero, so cutting off its tail gives a small uniform error. The series diverges, so the limit has infinite integral under counting measure.
>
> Take $X=\mathbb{N}=\{1,2,\ldots\}$, $\mathcal{A}=\mathcal{P}(\mathbb{N})$, and let $\mu$ be counting measure. Define $f(k)=1/k$ and $f_n=f\chi_{\{1,\ldots,n\}}$.
>
> By [Exercise 6.14(3) (Integration with Counting Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md), $\int_X |f_n|\,d\mu=\sum_{k=1}^n 1/k<\infty$ for each $n$. Thus every $f_n$ is integrable by [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md).
>
> The error is zero for $k\le n$ and equals $1/k$ for $k>n$. Therefore
>
> $$
> \sup_{k\in\mathbb{N}}|f_n(k)-f(k)|=\frac{1}{n+1}\longrightarrow0,
> $$
>
> so $f_n\to f$ uniformly. However, $\int_X|f|\,d\mu=\sum_{k=1}^{\infty}1/k=\infty$ because the harmonic series diverges. Hence $f\notin L(X,\mathcal{A},\mu)$.
>
> The same sequence satisfies
>
> $$
> \|f_{2n}-f_n\|_1
> =\sum_{k=n+1}^{2n}\frac1k
> \ge n\cdot\frac{1}{2n}=\frac12.
> $$
>
> Thus $(f_n)$ is not Cauchy in the $L^1$ norm.$\blacksquare$

###### Dependencies.
- [Exercise 6.14(3) (Integration with Counting Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md)
- [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 52 (52), 57 (57)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 52 (52), 57 (57)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Section 7: uniform nonintegrable limit; Exercises 7.12(5).

#mathematics #measure-theory #exercise
