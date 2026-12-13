
> [!ex] [[Exercise 5.15(3) (Measurable Modulus without Measurable Function)]]: Give an example of function $f:X\to\mathbb{R}$ which is not measurable but $|f|,f^2$ are measurable.

###### Proof.
> [!pf] *Proof.* Let $X=\{-1,1\}$ and equip $X$ with the $\sigma$-algebra $\mathcal{A}=\{\varnothing,X\}$. Define $f:X\to\mathbb{R}$ by $f(-1)=-1$ and $f(1)=1$. Since $\{x\in X:f(x)\le -1\}=\{-1\}\notin\mathcal{A}$, the criterion in [Lemma 6 (Equivalent Measurability Tests)](../Lemma%206%20%28Equivalent%20Measurability%20Tests%29.md) fails, so $f$ is not measurable.
>
> For every $x\in X$ we have $|f(x)|=f(x)^2=1$. Thus, for either $g=|f|$ or $g=f^2$ and any $a\in\mathbb{R}$,
>
> $$
> \{x\in X:g(x)>a\}=
> \begin{cases}
> X,& a<1,\\
> \varnothing,& a\ge 1.
> \end{cases}
> $$
>
> Since $X,\varnothing\in\mathcal{A}$, both $|f|$ and $f^2$ are measurable by [Definition 29 (Measurable Real-Valued Function)](../Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md).$\blacksquare$

###### Dependencies.
- [[Theorem 25 (Algebra of Real Measurable Functions)]]
- [[Definition 29 (Measurable Real-Valued Function)]]
- [Lemma 6 (Equivalent Measurability Tests)](../Lemma%206%20%28Equivalent%20Measurability%20Tests%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 42 (42)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Exercises 5.15(3).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 42 (42)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 5.15(3).

#mathematics #measure-theory #exercise
