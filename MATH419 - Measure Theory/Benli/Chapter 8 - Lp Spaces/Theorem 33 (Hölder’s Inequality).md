
> [!thm] [Theorem 33 (Hölder’s Inequality)](Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md): Let $p>1$ and $1/p+1/q=1$. If $f\in L^p(X)$ and $g\in L^q(X)$, then $fg\in L^1(X)$ and $\|fg\|_1\le\|f\|_p\|g\|_q$.

> [!rem] The source calls such $p,q$ **conjugate indices**, but prints $p>2$ in that terminology sentence while also stating that $2$ is conjugate to itself {unresolved: the lower bound in that sentence is inconsistent}. In particular, products of $L^2$ functions are integrable.

###### Examples.
> [!eg] Ex. 1: On $[0,\infty)$ with Lebesgue measure, dilation forces $1/p+1/q=1$ for the Hölder bound $\|fg\|_1\le\|f\|_p\|g\|_q$ to hold for all continuous $f,g$ in the indicated spaces with $fg\in L^1$ (see [Exercise 8.13(4) (Necessity of Conjugate Exponents)](Exercises/Exercise%208.13%284%29%20%28Necessity%20of%20Conjugate%20Exponents%29.md)).

###### Proof.
> [!pf] *Proof.* For $0<\alpha<1$, put $\varphi(t)=\alpha t-t^\alpha$ on $[0,\infty)$. Its derivative is negative on $(0,1)$ and positive on $(1,\infty)$, so $\varphi(t)\ge\varphi(1)=\alpha-1$, with equality exactly at $t=1$. Thus $t^\alpha\le\alpha t+1-\alpha$. Substituting $t=a/b$ gives $a^\alpha b^{1-\alpha}\le\alpha a+(1-\alpha)b$ for nonnegative $a,b$, with equality exactly when $a=b$, as stated in the source. Take $\alpha=1/p$, $a=A^p$, $b=B^q$ to get $AB\le A^p/p+B^q/q$, with equality when $A^p=B^q$. Assuming the two norms are positive, apply this to $A=|f(x)|/\|f\|_p$ and $B=|g(x)|/\|g\|_q$. Then $|fg|/(\|f\|_p\|g\|_q)\le |f|^p/(p\|f\|_p^p)+|g|^q/(q\|g\|_q^q)$. The right side is integrable, so [Corollary T28.01 (Comparison for Integrable Functions)](../Chapter%207%20-%20Integrable%20Functions/Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md) gives integrability of the left. Integrating yields $\|fg\|_1/(\|f\|_p\|g\|_q)\le1/p+1/q=1$, proving the inequality.$\blacksquare$

###### Dependencies.
- [Definition 46 (The Lp Spaces)](Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Corollary T28.01 (Comparison for Integrable Functions)](../Chapter%207%20-%20Integrable%20Functions/Corollary%20T28.01%20%28Comparison%20for%20Integrable%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 60 (60), 61 (61)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 60 (60), 61 (61)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 8.5.

#mathematics #measure-theory #theorem
