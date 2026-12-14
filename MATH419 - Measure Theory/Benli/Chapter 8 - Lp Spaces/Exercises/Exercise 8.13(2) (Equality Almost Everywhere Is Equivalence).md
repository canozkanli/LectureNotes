
> [!ex] [Exercise 8.13(2) (Equality Almost Everywhere Is Equivalence)](Exercise%208.13%282%29%20%28Equality%20Almost%20Everywhere%20Is%20Equivalence%29.md): Show that $f\sim g$ if $f=g$ $\mu$-a.e. is an equivalence relation on $L(X,\mathcal{A},\mu)$.

###### Proof.
> [!pf] *Proof.* **Key idea.** Outside the union of the exceptional sets, both equalities hold at the same point.
>
> Let $f,g,h\in L(X,\mathcal{A},\mu)$. We use [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md) to check the three properties.
>
> **Reflexivity.** Since $f=f$ on $X$ and $\mu(\varnothing)=0$, we have $f\sim f$.
>
> **Symmetry.** If $f\sim g$, then $f=g$ outside a measurable null set. On the complement of that same set, $g=f$, so $g\sim f$.
>
> **Transitivity.** If $f\sim g$ and $g\sim h$, choose measurable null sets $N_1,N_2$ such that $f=g$ on $X\setminus N_1$ and $g=h$ on $X\setminus N_2$. Thus $f=g=h$ on $X\setminus(N_1\cup N_2)$. The union is measurable, and since it may $N_1 \cap N_2 \neq \emptyset$
>
> $$
> 0\le\mu(N_1\cup N_2)\le\mu(N_1)+\mu(N_2)=0.
> $$
>
> Hence $f\sim h$. Therefore $\sim$ is an equivalence relation.$\blacksquare$

###### Dependencies.
- [Proposition 05 (Equality Almost Everywhere and Integrals)](../../Chapter%207%20-%20Integrable%20Functions/Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md)
- [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(2).

#mathematics #measure-theory #exercise
