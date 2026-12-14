
> [!ex] [Exercise 6.14(8) (Finite Integral Implies Finiteness)](Exercise%206.14%288%29%20%28Finite%20Integral%20Implies%20Finiteness%29.md): Let $f\in M^+(X,\mathcal{A})$ and suppose the integral $\int f\,d\mu<\infty$. Then show that the set $f^{-1}(\infty)=\{x\in X\mid f(x)=\infty\}$ is a null set.

###### Proof.
> [!pf] *Proof.* **Key idea.** On the set where $f=+\infty$, a simple function lying below $f$ can take an arbitrarily large finite value.
>
> Let $E=\{x\in X:f(x)=+\infty\}$. By [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md), $E=\bigcap_{k=1}^{\infty}\{f>k\}$ is measurable.
>
> For every integer $k\ge1$, the nonnegative simple function $\varphi_k=k\chi_E$ lies below $f$, since $f=+\infty$ on $E$ and $f\ge0$ elsewhere. By [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Definition 41 (Integral of A Nonnegative Function)](../Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md),
>
> $$
> k\mu(E)=\int\varphi_k\,d\mu\le\int f\,d\mu<\infty.
> $$
>
> It follows that $0\le\mu(E)\le\frac{1}{k}\int f\,d\mu$ for every $k\ge1$. Letting $k\to\infty$ gives $\mu(E)=0$.$\blacksquare$

###### Dependencies.
- [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md)
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Definition 42 (Almost Everywhere)](../Definition%2042%20%28Almost%20Everywhere%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(8).

#mathematics #measure-theory #exercise
