
> [!ex] [[MATH419 - Measure Theory/GokhanBenli/Chapter 5 - Measurable Functions/Exercises/Exercise 5.15(2) (Measurability of Truncations).md|Exercise 5.15(2) (Measurability of Truncations)]]: Let $f\in M(X,\mathcal{A})$ and for each real number $r>0$ define $f_r:X\to\mathbb{R}$ by
>
> $$
> f_r(x)=\begin{cases}f(x)&\text{if }-r\le f(x)\le r\\r&\text{if }f(x)>r\\-r&\text{if }f(x)<-r\end{cases}
> $$
>
> Show that $f_r$ is measurable.

###### Proof.
> [!pf] *Proof.* Fix $r>0$ and $a\in\mathbb{R}$. Since $-r\le f_r(x)\le r$ for every $x\in X$, the set $\{x\in X:f_r(x)>a\}$ equals $X$ when $a<-r$ and is empty when $a\ge r$. If $-r\le a<r$, the formula $f_r(x)=\min\{r,\max\{-r,f(x)\}\}$ gives
>
> $$
> f_r(x)>a\iff \max\{-r,f(x)\}>a\iff f(x)>a.
> $$
>
> The first equivalence uses $r>a$, and the second uses $-r\le a$. Therefore
>
> $$
> \{x\in X:f_r(x)>a\}
> =
> \begin{cases}
> X,&a<-r,\\
> \{x\in X:f(x)>a\},&-r\le a<r,\\
> \varnothing,&a\ge r.
> \end{cases}
> $$
>
> Since $X,\varnothing\in\mathcal{A}$ and $f$ is measurable, $\{x\in X:f_r(x)>a\}\in\mathcal{A}$ for every $a\in\mathbb{R}$. Hence $f_r$ is measurable by [Definition 29 (Measurable Real-Valued Function)](../Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md).$\blacksquare$

###### Dependencies.
- [[Lemma 10 (Products of Extended Measurable Functions)]]
- [Definition 29 (Measurable Real-Valued Function)](../Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md)
- [[Definition 32 (Measurable Extended Real-Valued Function)]]
- [[Lemma 6 (Equivalent Measurability Tests)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 39 (39), 41 (41)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Lemma 5.12: truncation exercise; Exercises 5.15(2).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 39 (39), 41 (41)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 5.12: truncation exercise; Exercises 5.15(2).

#mathematics #measure-theory #exercise
