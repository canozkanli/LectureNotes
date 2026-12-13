
> [!ex] [[Exercise 5.15(1) (Complete The Measurability Equivalences)]]: Finish the proof of [Lemma 5.2](../Lemma%206%20%28Equivalent%20Measurability%20Tests%29.md).

###### Proof.
> [!pf] *Proof.* Let $(X,\mathcal{A})$ be a measurable space and let $f:X\to\mathbb{R}$. Use conditions (i)–(iv) of [Lemma 5.2](../Lemma%206%20%28Equivalent%20Measurability%20Tests%29.md) and fix $a\in\mathbb{R}$.
>
> **(i) $\Rightarrow$ (ii).** If $\{f>a\}\in\mathcal{A}$, then $\{f\le a\}=X\setminus\{f>a\}\in\mathcal{A}$ by closure under complements.
>
> **(ii) $\Rightarrow$ (iv).** We have
>
> $$
> \{f<a\}=\bigcup_{n=1}^{\infty}\{f\le a-\frac{1}{n}\}.
> $$
>
> Indeed, $f(x)<a$ implies that $\frac{1}{n}\le a-f(x)$ for some $n\ge 1$, while $f(x)\le a-\frac{1}{n}$ implies $f(x)<a$. Each set in the union belongs to $\mathcal{A}$ by (ii), so $\{f<a\}\in\mathcal{A}$.
>
> **(iv) $\Rightarrow$ (iii).** If $\{f<a\}\in\mathcal{A}$, then $\{f\ge a\}=X\setminus\{f<a\}\in\mathcal{A}$ by closure under complements.
>
> **(iii) $\Rightarrow$ (i).** We have
>
> $$
> \{f>a\}=\bigcup_{n=1}^{\infty}\{f\ge a+\frac{1}{n}\}.
> $$
>
> Indeed, $f(x)>a$ implies that $\frac{1}{n}\le f(x)-a$ for some $n\ge 1$, while $f(x)\ge a+\frac{1}{n}$ implies $f(x)>a$. Each set in the union belongs to $\mathcal{A}$ by (iii), so $\{f>a\}\in\mathcal{A}$. Since $a$ was arbitrary, the four conditions are equivalent.$\blacksquare$

###### Dependencies.
- [[Lemma 6 (Equivalent Measurability Tests)]]
- [Definition 7 (Sigma-Algebra)](../../Chapter%203%20-%20Measure%20Theory/Definition%207%20%28Sigma-Algebra%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 36 (36), 41 (41)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Lemma 5.2: remaining-proof exercise; Exercises 5.15(1).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 36 (36), 41 (41)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 5.2: remaining-proof exercise; Exercises 5.15(1).

#mathematics #measure-theory #exercise
