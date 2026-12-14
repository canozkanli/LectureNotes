
> [!ex] [Exercise 6.14(5) (Decreasing Uniform Convergence Counterexample)](Exercise%206.14%285%29%20%28Decreasing%20Uniform%20Convergence%20Counterexample%29.md): In exercises 4,5,6 and 7 let $X=\mathbb{R}$, $\mathcal{A}=\mathcal{L}(\mathbb{R})$ and $\mu=m$ (Lebesgue measure on $\mathbb{R}$).
>
> If $f_n=\frac{1}{n}\cdot\chi_{[n,\infty)}$, show that the sequence $(f_n)$ is decreasing and converges uniformly to $f=0$. Also show that $\lim_{n\to\infty}\int f_n\,dm\ne\int f\,dm$. (So there is no decreasing version of the [monotone convergence theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md), even for uniformly convergent sequences.)

*Remark.* Kişi $N \geq x$ seçerek pointwise conv. olduğunu da gösterebilir. Aşağıdaki metot ile uni conv olduğunu gösterdik.

*Remark.* $f_n$ burada simple, we fix $n$.

###### Proof.
> [!pf] *Proof.* **Key idea.** The height $1/n$ controls the uniform error, while the set on which $f_n$ has that height has infinite measure.
>
> Since $[n+1,\infty)\subseteq[n,\infty)$, for every $x\in\mathbb{R}$,
>
> $$
> f_{n+1}(x)
> =\frac{1}{n+1}\chi_{[n+1,\infty)}(x)
> \le\frac{1}{n+1}\chi_{[n,\infty)}(x)
> \le\frac{1}{n}\chi_{[n,\infty)}(x)
> =f_n(x).
> $$
>
> Thus $(f_n)$ is decreasing. Since $f_n(n)=1/n$ and $0\le f_n(x)\le 1/n$ for all $x$, we have $\sup_{x\in\mathbb{R}}|f_n(x)|=1/n$. Given $\varepsilon>0$, choose an integer $N>1/\varepsilon$. For every $n\ge N$ and every $x\in\mathbb{R}$,
>
> $$
> |f_n(x)|\le\frac{1}{n}\le\frac{1}{N}<\varepsilon.
> $$
>
> Therefore $f_n$ converges uniformly to zero.
>
> For each fixed $n$, $f_n$ takes only the two values $0$ and $1/n$, so it is simple. The set $[n,\infty)$ contains intervals of arbitrarily large length, so $m([n,\infty))=+\infty$. By [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and the convention $0\cdot\infty=0$,
>
> $$
> \int_{\mathbb{R}} f_n\,dm
> =\frac{1}{n}\,m([n,\infty))+0\cdot m((-\infty,n))
> =+\infty.
> $$
>
> Consequently,
>
> $$
> \lim_{n\to\infty}\int_{\mathbb{R}} f_n\,dm=+\infty,
> \qquad
> \int_{\mathbb{R}}\left(\lim_{n\to\infty} f_n\right)\,dm
> =\int_{\mathbb{R}}0\,dm=0.
> $$
>
> The two quantities are unequal.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(5).

#mathematics #measure-theory #exercise
