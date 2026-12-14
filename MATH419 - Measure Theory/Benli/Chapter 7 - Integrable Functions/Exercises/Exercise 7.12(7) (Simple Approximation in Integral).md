
> [!ex] [Exercise 7.12(7) (Simple Approximation in Integral)](Exercise%207.12%287%29%20%28Simple%20Approximation%20in%20Integral%29.md): Let $f\in L(X,\mathcal{A},\mu)$ and $\epsilon>0$. Then there is a measurable simple function $\varphi$ such that
>
> $$
> \int|f-\varphi|\,d\mu<\epsilon.
> $$

###### Proof.
> [!pf] *Proof.* Since $f$ is integrable, $S=\int_X|f|\,d\mu<\infty$ by [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md). By [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md),
>
> $$
> S=\sup\left\{\int_X\psi\,d\mu:\psi\text{ is measurable and simple},\ 0\le\psi\le |f|\right\}.
> $$
>
> Since $S-\epsilon<S$, choose a measurable simple function $\psi$ with $0\le\psi\le |f|$ and $\int_X\psi\,d\mu>S-\epsilon$. Set $\varphi=\operatorname{sgn}(f)\psi$, where $\operatorname{sgn}(f)=\chi_{\{f>0\}}-\chi_{\{f<0\}}$. The sets $\{f>0\}$ and $\{f<0\}$ are measurable, so $\operatorname{sgn}(f)$ is measurable and simple. Its product with $\psi$ is measurable by [Theorem 25 (Algebra of Real Measurable Functions)](../../Chapter%205%20-%20Measurable%20Functions/Theorem%2025%20%28Algebra%20of%20Real%20Measurable%20Functions%29.md) and takes only finitely many values.
>
> Where $f\ne 0$, the functions $f$ and $\varphi$ satisfy $|f-\varphi|=|f|-\psi$ because both use the same sign and $\psi\le |f|$. Where $f=0$, both sides are zero since $\psi=0$ there. Thus $|f|=\psi+|f-\varphi|$. By [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md),
>
> $$
> \int_X|f-\varphi|\,d\mu
> =S-\int_X\psi\,d\mu
> <\epsilon.
> $$
>
> Thus $\varphi$ has the required approximation property.$\blacksquare$

###### Dependencies.
- [Exercise 7.12(1) (The Absolute-Integral Criterion)](Exercise%207.12%281%29%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Theorem 25 (Algebra of Real Measurable Functions)](../../Chapter%205%20-%20Measurable%20Functions/Theorem%2025%20%28Algebra%20of%20Real%20Measurable%20Functions%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Definition 39 (Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2039%20%28Simple%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(7).

#mathematics #measure-theory #exercise
