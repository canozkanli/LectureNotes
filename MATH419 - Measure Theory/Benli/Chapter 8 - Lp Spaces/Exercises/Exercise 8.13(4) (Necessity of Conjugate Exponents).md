
> [!ex] [Exercise 8.13(4) (Necessity of Conjugate Exponents)](Exercise%208.13%284%29%20%28Necessity%20of%20Conjugate%20Exponents%29.md): (Why one needs the condition $\frac{1}{p}+\frac{1}{q}=1$ in [Hölder’s inequality](../Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md))
>
> Consider $[0,\infty)$ with the Lebesgue measure. Suppose that $\frac{1}{p}+\frac{1}{q}\ne1$ and the [Hölder’s inequality](../Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md) holds.
>
> Let $f\in L_p([0,\infty)),g\in L_q([0,\infty))$ be continuous functions and suppose $fg\in L_1([0,\infty))$.
>
> For a constant $c>0$, let $f_c(x)=f(cx)$ and $g_c(x)=g(cx)$.
>
> (a) Find $\|f_c\|_p$ in terms of $\|f\|_p$, $\|g_c\|_q$ in terms of $\|g\|_q$ and $\|f_cg_c\|_1$ in terms of $\|fg\|_c$.
>
> (b) Write [Hölder’s inequality](../Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md) $\|f_cg_c\|_1\le\|f_c\|_p\|g_c\|_q$ explicitly. What is wrong with this inequality? (Hint: if $\frac{1}{p}+\frac{1}{q}<1$ let $c\to\infty$ and if $\frac{1}{p}+\frac{1}{q}>1$ let $c\to0$.

> [!rem] The product norm in part (a) is $\|fg\|_1$. For the stated dilation $f_c(x)=f(cx)$, the limits in part (b) are $c\downarrow 0$ when $1/p+1/q<1$ and $c\to\infty$ when $1/p+1/q>1$.

###### Proof.
> [!pf] *Proof.* **Key idea.** Under dilation, the product norm scales by $c^{-1}$, while the two factor norms together scale by $c^{-1/p-1/q}$.
>
> **(a)** Taking absolute values preserves all the norms in the exercise, so we may assume that $f,g:[0,\infty)\to[0,\infty)$ are continuous. Their positive powers and products are continuous and nonnegative. By [Exercise 7.12(13) (Nonnegative Continuous Improper Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Exercises/Exercise%207.12%2813%29%20%28Nonnegative%20Continuous%20Improper%20Integrals%29.md), we may write the Lebesgue integrals as limits of Riemann integrals. For finite $p$, substitute $y=cx$ on $[0,R]$, so $dx=dy/c$. Since $cR\to\infty$ as $R\to\infty$,
>
> $$
> \begin{aligned}
> \|f_c\|_p^p
> &=\int_{[0,\infty)} f(cx)^p\,dm(x)\\
> &=\lim_{R\to\infty}\int_0^R f(cx)^p\,dx\\
> &=\frac1c\lim_{R\to\infty}\int_0^{cR} f(y)^p\,dy\\
> &=\frac1c\int_{[0,\infty)} f(y)^p\,dm(y)
> =\frac1c\|f\|_p^p.
> \end{aligned}
> $$
>
> Taking the $p$th root and using the same argument for $g^q$ and $fg$ gives
>
> $$
> \|f_c\|_p=c^{-1/p}\|f\|_p,\qquad
> \|g_c\|_q=c^{-1/q}\|g\|_q,\qquad
> \|f_cg_c\|_1=c^{-1}\|fg\|_1.
> $$
>
> For an exponent $\infty$, the norm is unchanged since dilation preserves null sets. The same formulas apply with $1/\infty=0$.
>
> **(b)** Put $s=1/p+1/q$. If [Hölder’s inequality](../Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md) held for these exponents, part (a) would give
>
> $$
> c^{-1}\|fg\|_1\le c^{-s}\|f\|_p\|g\|_q,
> \qquad\text{hence}\qquad
> \|fg\|_1\le c^{1-s}\|f\|_p\|g\|_q
> \quad(c>0).
> $$
>
> Choose $f(x)=g(x)=e^{-x}$. The two norms are finite, while $\|fg\|_1=1/2$. If $s<1$, let $c\downarrow 0$. If $s>1$, let $c\to\infty$. In both cases the right-hand side tends to zero, a contradiction. Thus $1/p+1/q=1$ is necessary.$\blacksquare$

###### Dependencies.
- [Theorem 33 (Hölder’s Inequality)](../Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md)
- [Exercise 7.12(13) (Nonnegative Continuous Improper Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Exercises/Exercise%207.12%2813%29%20%28Nonnegative%20Continuous%20Improper%20Integrals%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(4).

#mathematics #measure-theory #exercise
