
> [!ex] [Exercise 8.13(9) (Properties of Essential Bounds)](Exercise%208.13%289%29%20%28Properties%20of%20Essential%20Bounds%29.md): Show that if $f\in L_\infty(X)$, $|f(x)|\le\|f\|_\infty$ for $\mu$-a.e. $x$. Also, if $\|f\|_\infty>c$ then there is a set $E\in\mathcal{A}$ such that $\mu(E)>0$ and $|f(x)|>c$ for all $x\in E$.

> [!rem] The second claim holds for $c\ge 0$, and for any real $c$ if $\mu(X)>0$. When $c<0$, the set $\{|f|>c\}$ is all of $X$. On a zero measure space the norm is $0$, and every measurable set has measure zero.

###### Proof.
> [!pf] *Proof.* **Key idea.** Approximate the essential supremum by bounds $M+1/n$, then take the union of their exceptional null sets.
>
> Let $f$ be a measurable representative of an element of $L^\infty(X)$ and put $M=\|f\|_\infty$. For a measurable null set $N$, write $S(N)=\sup_{x\in X\setminus N}|f(x)|$, with supremum taken in $[0,\infty]$. Essential boundedness guarantees that at least one $S(N)$ is finite. By [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md), $M$ is the infimum of these suprema. Since $M+1/n>M$, for each $n\ge 1$ there is a measurable null set $N_n$ with
>
> $$
> S(N_n)=\sup_{x\in X\setminus N_n}|f(x)|<M+\frac1n.
> $$
>
> Set $N=\bigcup_{n=1}^{\infty}N_n$. By [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md), $\mu(N)\le\sum_{n=1}^{\infty}\mu(N_n)=0$. For $x\notin N$, the inequality $|f(x)|<M+1/n$ holds for every $n$, so $|f(x)|\le M$. This proves the first claim.
>
> Now let $0\le c<M$ and set $E=\{x\in X:|f(x)|>c\}$. Since the absolute value map is continuous and $f$ is measurable, $|f|$ is measurable. Thus $E=(|f|)^{-1}((c,\infty))\in\mathcal A$ by [Definition 29 (Measurable Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md). If $\mu(E)=0$, then $|f|\le c$ on $X\setminus E$, so $S(E)\le c$ and $M\le S(E)\le c$, contradicting $c<M$. Hence $\mu(E)>0$, as required.$\blacksquare$

###### Dependencies.
- [Definition 48 (Essentially Bounded Functions)](../Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)
- [Definition 29 (Measurable Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 64 (64), 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 64 (64), 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 8.11: essential-bound exercise; Exercises 8.13(9).

#mathematics #measure-theory #exercise
