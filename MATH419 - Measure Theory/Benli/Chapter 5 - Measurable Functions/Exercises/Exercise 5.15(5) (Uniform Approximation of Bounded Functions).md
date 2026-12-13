
> [!ex] [[MATH419 - Measure Theory/GokhanBenli/Chapter 5 - Measurable Functions/Exercises/Exercise 5.15(5) (Uniform Approximation of Bounded Functions).md|Exercise 5.15(5) (Uniform Approximation of Bounded Functions)]]: Let $f:X\to[0,\infty]$ be a measurable function which is bounded (i.e., $\exists K\in\mathbb{R}$ such that $f(x)\le K$, $\forall x$). Show that the sequence $(\varphi_n)$ constructed in [Theorem 5.13](../Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md) converges to $f$ uniformly, that is, for every $\epsilon>0$ there is $N\ge1$ such that $\forall n\ge N$, $\forall x\in X$,
>
> $$
> |f(x)-\varphi_n(x)|<\epsilon
> $$

###### Proof.
> [!pf] *Proof.* Choose $M\ge 0$ such that $0\le f(x)\le M$ for every $x\in X$. Let $\epsilon>0$ and choose an integer $N\ge 1$ such that $N>M$ and $2^{-N}<\epsilon$.
>
> Fix any $x\in X$ and $n\ge N$. Since $f(x)\le M<n$, there is a unique integer $k\in\{0,\ldots,n2^n-1\}$ such that
>
> $$
> \frac{k}{2^n}\le f(x)<\frac{k+1}{2^n}.
> $$
>
> By the construction in [Theorem 5.13](../Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md), we have $\varphi_n(x)=k/2^n$. Therefore
>
> $$
> |f(x)-\varphi_n(x)|=f(x)-\frac{k}{2^n}<2^{-n}\le 2^{-N}<\epsilon.
> $$
>
> The same $N$ works for every $x\in X$ and every $n\ge N$, so $\varphi_n$ converges uniformly to $f$.$\blacksquare$

> [!pf] *Proof.* Let $\epsilon>0$. Choose $K\in\mathbb R$ such that $0\le f(x)\le K$ for every $x\in X$, and choose an integer $N\ge1$ such that $N\ge K$ and $2^{-N}<\epsilon$.
>
> Let $n\ge N$ and $x\in X$. Since $f(x)\le K\le N\le n$, we have $\min\{f(x),n\}=f(x)$. The construction in [Theorem 26 (Approximation by Nonnegative Simple Functions)](../Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md) therefore gives
>
> $$
> \varphi_n(x)=2^{-n}\left\lfloor 2^n\min\{f(x),n\}\right\rfloor
> =2^{-n}\left\lfloor 2^n f(x)\right\rfloor.
> $$
>
> Applying $\lfloor y\rfloor\le y<\lfloor y\rfloor+1$ to $y=2^n f(x)$ and multiplying by $2^{-n}$ yields
>
> $$
> \varphi_n(x)\le f(x)<\varphi_n(x)+2^{-n}.
> $$
>
> Hence $|f(x)-\varphi_n(x)|<2^{-n}\le 2^{-N}<\epsilon$. The same $N$ works for every $x\in X$ and every $n\ge N$, so $\varphi_n$ converges uniformly to $f$.$\blacksquare$

###### Dependencies.
- [[Theorem 26 (Approximation by Nonnegative Simple Functions)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 42 (42)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Exercises 5.15(5).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 42 (42)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 5.15(5).

#mathematics #measure-theory #exercise
