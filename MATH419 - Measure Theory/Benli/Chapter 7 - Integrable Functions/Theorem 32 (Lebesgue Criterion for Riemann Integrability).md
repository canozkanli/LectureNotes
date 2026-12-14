
> [!thm] [Theorem 32 (Lebesgue Criterion for Riemann Integrability)](Theorem%2032%20%28Lebesgue%20Criterion%20for%20Riemann%20Integrability%29.md): A bounded $f:[a,b]\to\mathbb{R}$ is Riemann integrable if and only if it is continuous almost everywhere: its set of discontinuities has Lebesgue measure zero.

###### Examples.
> [!eg] Ex. 1: The indicator of the complement of the Cantor set in $[0,1]$ is Riemann integrable, with integral $1$ (see [Exercise 7.12(12) (Riemann Integral of Cantor Complements)](Exercises/Exercise%207.12%2812%29%20%28Riemann%20Integral%20of%20Cantor%20Complements%29.md)).

###### Proof.
> [!pf] *Proof.* Set $G_n(x)=\sup\{f(y):|y-x|\le1/n,\ y\in[a,b]\}$ and $H_n(x)=\inf\{f(y):|y-x|\le1/n,\ y\in[a,b]\}$. Then $G_n$ decreases to $G$ and $H_n$ increases to $H$, with $H_n\le H\le f\le G\le G_n$. The source proves that $G(x)=H(x)$ if and only if $f$ is continuous at $x$. If $f$ is continuous, choose $n$ so that all values within $1/n$ of $x$ lie within $\epsilon$ of $f(x)$. Then $G(x)\le f(x)+\epsilon$ and $H(x)\ge f(x)-\epsilon$, so their difference tends to zero. Conversely, the source asks for $n$ with $1/n<\epsilon$ and $G_n(x)-H_n(x)<1/n$ {unresolved: convergence of this difference to zero does not justify this particular rate}. It then places $f(y)$, for $|y-x|<1/n$, between $f(x)-1/n$ and $f(x)+1/n$, concluding continuity.
>
> Choose refining partitions $P_k$ with mesh tending to zero and $U(f,P_k)\to U(f)$; let $g_{P_k}$ be the upper step functions and $g$ their decreasing limit. Put $S=\bigcup_kP_k$, which is countable and null. For $x\notin S$ and fixed $k$, sufficiently small neighborhoods of $x$ lie within its partition cell, so $G_n(x)\le g_{P_k}(x)$ for sufficiently large $n$. Conversely, for fixed $n$, the partition cell containing $x$ lies within the radius-$1/n$ neighborhood for all large $k$, so $g_{P_k}(x)\le G_n(x)$. Hence $g=G$ off $S$. A corresponding refining sequence $Q_k$ for lower sums gives $h=H$ almost everywhere. {The source prints $L(f,P_k)$ in this list for $Q_k$.} The previous step-function argument yields $\int_{[a,b]}G\,dm=U(f)$ and $\int_{[a,b]}H\,dm=L(f)$. ($\Leftarrow$) Continuity almost everywhere gives $G=H$ almost everywhere, so $U(f)=L(f)$ and $f$ is Riemann integrable. ($\Rightarrow$) Riemann integrability gives equality of these integrals, hence $\int(G-H)\,dm=0$. Since $G-H\ge0$, [Corollary L13.01 (Zero Integral Criterion)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md) gives $G=H$ almost everywhere and thus continuity almost everywhere.$\blacksquare$

###### Dependencies.
- [Definition 6 (Riemann Integral)](../Chapter%202%20-%20Introduction/Definition%206%20%28Riemann%20Integral%29.md)
- [Theorem 31 (Riemann and Lebesgue Integrals Agree)](Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md)
- [Exercise 3.42 (Countable Sets Are Null)](../Chapter%203%20-%20Measure%20Theory/Exercises/Exercise%203.42%20%28Countable%20Sets%20Are%20Null%29.md)
- [Corollary L13.01 (Zero Integral Criterion)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md)
- [Proposition 05 (Equality Almost Everywhere and Integrals)](Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 56 (56), 57 (57)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 56 (56), 57 (57)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 7.11.

#mathematics #measure-theory #theorem
