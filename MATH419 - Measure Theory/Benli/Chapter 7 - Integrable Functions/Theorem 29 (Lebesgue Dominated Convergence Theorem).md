
> [!thm] [Theorem 29 (Lebesgue Dominated Convergence Theorem)](Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md): Let $(f_n)$ in $L(X,\mathcal{A},\mu)$ converge almost everywhere to a measurable $f$. If there is an integrable $g$ such that $|f_n|\le g$ for every $n$, then $f$ is integrable and $\lim_n\int f_n\,d\mu=\int f\,d\mu$.

###### Motivation.
A pointwise limit of integrable functions need not be integrable, even under uniform convergence. An *integrable dominating function* ensures integrability of the limit and interchange of limit and integral. The lecture contrasts this with limitations of the Riemann integral.

###### Examples.
> [!eg] Ex. 1: The indicators $\chi_{[n,n+1)}$ converge pointwise to zero, but their Lebesgue integrals are all $1$ (see [Exercise 7.12(10) (Necessity of Domination)](Exercises/Exercise%207.12%2810%29%20%28Necessity%20of%20Domination%29.md)).

###### Proof.
> [!pf] *Proof.* Alter $f_n$ and $f$ to zero on a measurable null set to assume convergence everywhere. Then $|f|\le g$, so [Corollary T28.01 (Comparison for Integrable Functions)](Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md) gives integrability. Since $g+f_n\ge0$, [Lemma 13 (Fatou’s Lemma)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) and linearity give $\int g+\int f=\int(g+f)\le\liminf_n\int(g+f_n)=\int g+\liminf_n\int f_n$, hence $\int f\le\liminf_n\int f_n$. Similarly $g-f_n\ge0$ gives $\int g-\int f\le\int g-\limsup_n\int f_n$, hence $\limsup_n\int f_n\le\int f$. Combining yields $\limsup_n\int f_n\le\int f\le\liminf_n\int f_n$, proving convergence.$\blacksquare$

###### Dependencies.
- [Corollary T28.01 (Comparison for Integrable Functions)](Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md)
- [Lemma 13 (Fatou’s Lemma)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)
- [Proposition 04 (Linearity of The Integral)](Proposition%2004%20%28Linearity%20of%20The%20Integral%29.md)
- [Definition 42 (Almost Everywhere)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Corollary CL13.01.01 (Integration over Null Sets)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 52 (52), 53 (53)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 52 (52), 53 (53)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 7.6.

#mathematics #measure-theory #theorem
