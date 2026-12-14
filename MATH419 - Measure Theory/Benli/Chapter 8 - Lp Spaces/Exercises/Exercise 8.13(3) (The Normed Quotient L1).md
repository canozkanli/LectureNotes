
> [!ex] [Exercise 8.13(3) (The Normed Quotient L1)](Exercise%208.13%283%29%20%28The%20Normed%20Quotient%20L1%29.md): Show that $L_1(X,\mathcal{A},\mu)$ is a vector space with $c[f]=[cf]$ and $[f]+[g]=[f+g]$. Also $\|[f]\|_1=\int|f|\,d\mu$ is a norm on $L_1(X,\mathcal{A},\mu)$.

###### Proof.
> [!pf] *Proof.* **Key idea.** Check that changing representatives leaves the operations and the norm value unchanged. The integral seminorm becomes a norm on the equivalence classes because all functions that vanish almost everywhere represent $[0]$.
>
> Write $L=L(X,\mathcal{A},\mu)$ for the vector space of integrable functions from [Proposition 06 (The Integral Seminorm)](../Proposition%2006%20%28The%20Integral%20Seminorm%29.md). By [Definition 45 (The L1 Space)](../Definition%2045%20%28The%20L1%20Space%29.md), $L_1=L/{\sim}$, where $f\sim g$ means $f=g$ almost everywhere.
>
> **Vector space.** Suppose $[f]=[f']$ and $[g]=[g']$, and let $c\in\mathbb{R}$. Outside the union of the two exceptional null sets, we have $f+g=f'+g'$ and $cf=cf'$. Thus
>
> $$
> [f+g]=[f'+g'],\qquad [cf]=[cf'].
> $$
>
> Therefore the operations are well-defined. The vector-space identities follow from the corresponding identities on representatives in $L$. The zero vector is $[0]$, and the additive inverse of $[f]$ is $[-f]$.
>
> **Norm.** If $[f]=[f']$, then $|f|=|f'|$ almost everywhere. Both absolute values are integrable, so [Proposition 05 (Equality Almost Everywhere and Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md) gives $\int_X|f|\,d\mu=\int_X|f'|\,d\mu$. Hence $\|[f]\|_1$ is well-defined. Nonnegativity, absolute homogeneity, and the triangle inequality follow from Proposition 06. For the remaining axiom, [Corollary L13.01 (Zero Integral Criterion)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md) gives
>
> $$
> \|[f]\|_1=0
> \iff \int_X |f|\,d\mu=0
> \iff f=0\text{ almost everywhere}
> \iff [f]=[0].
> $$
>
> Therefore $\|\cdot\|_1$ is a norm on $L_1$.$\blacksquare$

###### Dependencies.
- [Definition 45 (The L1 Space)](../Definition%2045%20%28The%20L1%20Space%29.md)
- [Proposition 06 (The Integral Seminorm)](../Proposition%2006%20%28The%20Integral%20Seminorm%29.md)
- [Proposition 05 (Equality Almost Everywhere and Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md)
- [Corollary L13.01 (Zero Integral Criterion)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(3).

#mathematics #measure-theory #exercise
