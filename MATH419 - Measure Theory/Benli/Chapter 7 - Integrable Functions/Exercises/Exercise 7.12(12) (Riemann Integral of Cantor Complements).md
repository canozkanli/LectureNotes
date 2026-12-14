
> [!ex] [Exercise 7.12(12) (Riemann Integral of Cantor Complements)](Exercise%207.12%2812%29%20%28Riemann%20Integral%20of%20Cantor%20Complements%29.md): Let $C\subseteq[0,1]$ be the Cantor set and define $f:\mathbb{R}\to\mathbb{R}$ by
>
> $$
> f(x)=\begin{cases}0&\text{if }x\in C\\1&\text{if }x\notin C\end{cases}
> $$
>
> Show that $f$ is Riemann integrable and find $\int_0^1 f(x)\,dx$.

###### Proof.
> [!pf] *Proof.* **Key idea.** Closedness of $C$ gives continuity off $C$, and $m(C)=0$ then gives Riemann integrability by the Lebesgue criterion.
>
> Let $C_n$ be the set remaining after stage $n$ of the Cantor construction in [Definition 24 (Cantor Set - Middle-Thirds)](../../Chapter%203%20-%20Measure%20Theory/Definition%2024%20%28Cantor%20Set%20-%20Middle-Thirds%29.md). Each $C_n$ is a finite union of closed intervals, so it is closed. Since $C=\bigcap_{n=0}^{\infty}C_n$, its complement is a union of open sets. Hence $C$ is closed.
>
> For each $x\in\mathbb{R}\setminus C$, there is an open interval about $x$ contained in $\mathbb{R}\setminus C$. On that interval $f\equiv 1$, so $f$ is continuous at $x$. Thus all discontinuities lie in $C$, and $m(C)=0$ by [Theorem 19 (Cantor Set)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2019%20%28Cantor%20Set%29.md). Since $0\le f\le 1$, [Theorem 32 (Lebesgue Criterion for Riemann Integrability)](../Theorem%2032%20%28Lebesgue%20Criterion%20for%20Riemann%20Integrability%29.md) gives Riemann integrability on $[0,1]$. By [Theorem 31 (Riemann and Lebesgue Integrals Agree)](../Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md) and [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md),
>
> $$
> \int_0^1 f(x)\,dx
> =\int_{[0,1]}\chi_{[0,1]\setminus C}\,dm
> =m([0,1]\setminus C)
> =1-m(C)=1.
> $$
>
> This gives the required Riemann integral.$\blacksquare$

###### Dependencies.
- [Theorem 32 (Lebesgue Criterion for Riemann Integrability)](../Theorem%2032%20%28Lebesgue%20Criterion%20for%20Riemann%20Integrability%29.md)
- [Definition 24 (Cantor Set - Middle-Thirds)](../../Chapter%203%20-%20Measure%20Theory/Definition%2024%20%28Cantor%20Set%20-%20Middle-Thirds%29.md)
- [Theorem 19 (Cantor Set)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2019%20%28Cantor%20Set%29.md)
- [Theorem 31 (Riemann and Lebesgue Integrals Agree)](../Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md)
- [Definition 40 (Integral of A Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(12).

#mathematics #measure-theory #exercise
