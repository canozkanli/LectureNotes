
> [!ex] [Exercise 9.11(6) (Metrizing Convergence in Measure)](Exercise%209.11%286%29%20%28Metrizing%20Convergence%20in%20Measure%29.md): $(X,\mathcal{A},\mu)$ is a finite measure space (i.e., $\mu(X)<\infty$). If $f,g:X\to\mathbb{R}$ are measurable functions, define
>
> $$
> \rho(f,g)=\int\frac{|f-g|}{1+|f-g|}\,d\mu
> $$
>
> (a) Show that $\rho$ is a metric on the space of real valued measurable functions (in which two functions equal almost everywhere are viewed as equal).
>
> (b) Show that $(f_n)\to f$ in measure $\Longleftrightarrow$ $(f_n)\to f$ with respect to the metric $\rho$ as above (This means $\rho(f_n,f)\to0$).

###### Proof.
> [!pf] *Proof.* **Key idea.** The function $\phi(t)=t/(1+t)$ keeps the integrand bounded and detects where the pointwise error exceeds a fixed threshold.
>
> **(a)** Put $\phi(t)=t/(1+t)$ for $t\ge 0$. Since $0\le\phi\le 1$ and $\mu(X)<\infty$, $\phi(|f-g|)$ is integrable. If the representatives $f,g$ are changed on null sets, then the integrands agree almost everywhere, so $\rho$ is well-defined on the equivalence classes by [Proposition 05 (Equality Almost Everywhere and Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md). Nonnegativity and symmetry are immediate. By [Corollary L13.01 (Zero Integral Criterion)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md), $\rho(f,g)=0$ exactly when $\phi(|f-g|)=0$ almost everywhere, equivalently $f=g$ almost everywhere.
>
> The function $\phi(t)=1-1/(1+t)$ is increasing. For $a,b\ge 0$,
>
> $$
> \phi(a+b)=\frac{a}{1+a+b}+\frac{b}{1+a+b}
> \le\frac{a}{1+a}+\frac{b}{1+b}=\phi(a)+\phi(b).
> $$
>
> Applying these two properties to $|f-h|\le|f-g|+|g-h|$ gives $\phi(|f-h|)\le\phi(|f-g|)+\phi(|g-h|)$. Integrating gives $\rho(f,h)\le\rho(f,g)+\rho(g,h)$, so $\rho$ is a metric on the equivalence classes.
>
> **(b)** For $\epsilon>0$, let $A_{n,\epsilon}=\{x:|f_n(x)-f(x)|\ge\epsilon\}$. The integrand $\phi(|f_n-f|)$ is at least $\phi(\epsilon)$ on $A_{n,\epsilon}$, at most $\phi(\epsilon)$ on $X\setminus A_{n,\epsilon}$, and at most $1$ on all of $X$. Therefore
>
> $$
> \phi(\epsilon)\mu(A_{n,\epsilon})
> \le\rho(f_n,f)
> \le\mu(A_{n,\epsilon})+\phi(\epsilon)\mu(X).
> $$
>
> If $\rho(f_n,f)\to 0$, the lower bound and $\phi(\epsilon)>0$ show that $\mu(A_{n,\epsilon})\to 0$ for each $\epsilon>0$. Thus $f_n\to f$ in measure by [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md). Conversely, if $f_n\to f$ in measure, the upper bound gives $\limsup_{n\to\infty}\rho(f_n,f)\le\phi(\epsilon)\mu(X)$ for every $\epsilon>0$. Since $\phi(\epsilon)\to 0$ as $\epsilon\downarrow0$ and $\mu(X)<\infty$, this implies $\rho(f_n,f)\to 0$.$\blacksquare$

###### Dependencies.
- [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Definition 12 (Finite and Sigma-Finite Measures)](../../Chapter%203%20-%20Measure%20Theory/Definition%2012%20%28Finite%20and%20Sigma-Finite%20Measures%29.md)
- [Exercise 8.13(5) (Metric Induced by A Norm)](../../Chapter%208%20-%20Lp%20Spaces/Exercises/Exercise%208.13%285%29%20%28Metric%20Induced%20by%20A%20Norm%29.md)
- [Proposition 05 (Equality Almost Everywhere and Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md)
- [Corollary L13.01 (Zero Integral Criterion)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 70 (70)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 70 (70)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 9.11(6).

#mathematics #measure-theory #exercise
