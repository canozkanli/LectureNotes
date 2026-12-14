
> [!ex] [Exercise 7.12(8) (Integrable Sequences and Absolute Convergence)](Exercise%207.12%288%29%20%28Integrable%20Sequences%20and%20Absolute%20Convergence%29.md): Let $X=\mathbb{N}$, $\mathcal{A}=\mathcal{P}(\mathbb{N})$ and let $\mu$ be the counting measure. Show that $f:\mathbb{N}\to\mathbb{R}$ is in $L(\mathbb{N},\mathcal{P}(\mathbb{N}),\mu)$ if and only if the series $\sum_{n=1}^{\infty}f(n)$ is absolutely convergent. Also show that in this case
>
> $$
> \int f\,d\mu=\sum_{n=1}^{\infty}f(n).
> $$

> [!rem] The counting-measure formula for nonnegative functions also follows from monotone convergence. Let $h:\mathbb{N}\to[0,\infty)$ and put $h_N=\sum_{n=1}^{N}h(n)\chi_{\{n\}}$. For each fixed $k$, $h_N(k)$ is zero for $N<k$ and equals $h(k)$ for $N\ge k$. Hence $h_N\uparrow h$ pointwise. By [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Lemma 11 (Properties of Simple-Function Integrals)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md),
>
> $$
> \int_{\mathbb{N}} h_N\,d\mu
> =\sum_{n=1}^{N}h(n)\mu(\{n\})
> =\sum_{n=1}^{N}h(n),
> $$
>
> since $\mu(\{n\})=1$. By the [Monotone Convergence Theorem](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md), $\int_{\mathbb{N}} h\,d\mu=\lim_{N\to\infty}\sum_{n=1}^{N}h(n)=\sum_{n=1}^{\infty}h(n)$, with $+\infty$ allowed.
>
###### Proof.
> [!pf] *Proof.* **Key idea.** Apply the counting-measure formula to $|f|$ to test integrability, then to $f^+$ and $f^-$ to compute the signed integral.
>
> Every function on $\mathbb{N}$ is measurable with respect to $\mathcal{P}(\mathbb{N})$. By [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md) and the counting-measure formula for nonnegative functions from [Exercise 6.14(3)(b)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md),
>
> $$
> f\in L(\mathbb{N},\mathcal{P}(\mathbb{N}),\mu)
> \quad\Longleftrightarrow\quad
> \int_{\mathbb{N}} |f|\,d\mu<\infty
> \quad\Longleftrightarrow\quad
> \sum_{n=1}^{\infty}|f(n)|<\infty.
> $$
>
> The last condition is exactly absolute convergence of $\sum_{n=1}^{\infty}f(n)$.
>
> Now suppose $f$ is integrable. By [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md), its positive and negative parts both have finite integrals. Applying the counting-measure formula to the two parts gives two finite series sums, so their difference is the limit of the differences of their partial sums. Using $f=f^+-f^-$ from [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md), we obtain
>
> $$
> \begin{aligned}
> \int_{\mathbb{N}} f\,d\mu
> &=\int_{\mathbb{N}} f^+\,d\mu-\int_{\mathbb{N}} f^-\,d\mu\\
> &=\sum_{n=1}^{\infty}f^+(n)-\sum_{n=1}^{\infty}f^-(n)\\
> &=\lim_{N\to\infty}\sum_{n=1}^{N}\bigl(f^+(n)-f^-(n)\bigr)
> =\sum_{n=1}^{\infty}f(n).
> \end{aligned}
> $$
>
> This gives the claimed formula.$\blacksquare$

###### Dependencies.
- [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)
- [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Lemma 11 (Properties of Simple-Function Integrals)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)
- [Exercise 6.14(3) (Integration with Counting Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(8).

#mathematics #measure-theory #exercise
