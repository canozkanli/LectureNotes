
> [!ex] [Exercise 7.12(6) (Integrability of Almost-Everywhere Zero Functions)](Exercise%207.12%286%29%20%28Integrability%20of%20Almost-Everywhere%20Zero%20Functions%29.md): Let $f:X\to\mathbb{R}$ be a measurable function such that $f=0$, $\mu$-almost everywhere. Show that $f\in L(X,\mathcal{A},\mu)$ and $\int f\,d\mu=0$.

###### Proof.
> [!pf] *Proof.* Let $N=\{x\in X:f(x)\ne 0\}$. Since $f$ is measurable and $f=0$ almost everywhere, $N$ is measurable and $\mu(N)=0$ by [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md). By [Corollary L11.01 (Integral as A Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md),
>
> $$
> \int_X |f|\,d\mu=\int_{X\setminus N}|f|\,d\mu+\int_N|f|\,d\mu=0.
> $$
>
> The first term vanishes because $f=0$ on $X\setminus N$. The second vanishes by [Corollary CL13.01.01 (Integration over Null Sets)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md). Since $\int_X|f|\,d\mu=0<\infty$, [Theorem 28 (Absolute Integrability)](../Theorem%2028%20%28Absolute%20Integrability%29.md) gives $f\in L(X,\mathcal{A},\mu)$ and
>
> $$
> 0\le \left|\int_Xf\,d\mu\right|\le \int_X|f|\,d\mu=0.
> $$
>
> Thus $\int_X f\,d\mu=0$.$\blacksquare$

###### Dependencies.
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)
- [Corollary L13.01 (Zero Integral Criterion)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md)
- [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Corollary L11.01 (Integral as A Measure)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md)
- [Corollary CL13.01.01 (Integration over Null Sets)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md)
- [Theorem 28 (Absolute Integrability)](../Theorem%2028%20%28Absolute%20Integrability%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(6).

#mathematics #measure-theory #exercise
