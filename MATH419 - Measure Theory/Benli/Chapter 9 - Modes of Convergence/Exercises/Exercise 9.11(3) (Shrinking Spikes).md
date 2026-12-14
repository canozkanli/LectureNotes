
> [!ex] [Exercise 9.11(3) (Shrinking Spikes)](Exercise%209.11%283%29%20%28Shrinking%20Spikes%29.md): Let $f_n=n\cdot\chi_{[1/n,2/n]}$.
>
> (a) Show that $(f_n)$ converges to zero pointwise but does not converge in $L_p$.
>
> (b) Show that $(f_n)$ converges to $0$ in measure.
>
> (c) Show that for every $\delta>0$, $(f_n)$ is uniformly convergent on $\mathbb{R}-[0,\delta]$.
>
> (d) Show that there is no null set $N$ such that $(f_n)$ is uniformly convergent on $\mathbb{R}-N$.

###### Proof.
> [!pf] *Proof.* **Key idea.** The support of $f_n$ shrinks toward $0$, while the height of the spike grows.
>
> **(a)** For $x\le 0$, $f_n(x)=0$ for every $n$. For $x>0$, $f_n(x)=0$ once $2/n<x$. Thus $f_n\to 0$ pointwise. On $(1/n,2/n]$, we have $f_n=n$ and $f_{2n}=0$. For $1\le p<\infty$, [Definition 46 (The Lp Spaces)](../../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md) gives
>
> $$
> \|f_n-f_{2n}\|_p^p
> =\int_{\mathbb R}|f_n-f_{2n}|^p\,dm
> \ge n^p\,m((1/n,2/n])
> =n^{p-1}\ge 1.
> $$
>
> For $p=\infty$, the same interval has positive measure, so $\|f_n-f_{2n}\|_\infty\ge n$ by [Definition 48 (Essentially Bounded Functions)](../../Chapter%208%20-%20Lp%20Spaces/Definition%2048%20%28Essentially%20Bounded%20Functions%29.md). The sequence fails the Cauchy condition for every $1\le p\le\infty$, and [Exercise 8.13(6) (Convergent Sequences Are Cauchy)](../../Chapter%208%20-%20Lp%20Spaces/Exercises/Exercise%208.13%286%29%20%28Convergent%20Sequences%20Are%20Cauchy%29.md) rules out convergence in those norms.
>
> **(b)** Fix $\epsilon>0$. For $n\ge\epsilon$, $\{|f_n|\ge\epsilon\}=[1/n,2/n]$, which has Lebesgue measure $1/n$. Hence $f_n\to 0$ in measure by [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md).
>
> **(c)** Fix $\delta>0$. Once $2/n\le\delta$, the support $[1/n,2/n]$ is contained in $[0,\delta]$, so $f_n$ is identically zero on $\mathbb R\setminus[0,\delta]$. Thus the convergence there is uniform.
>
> **(d)** If $N$ is null, then $m([1/n,2/n]\setminus N)=1/n>0$. Thus $f_n$ attains its height $n$ somewhere outside $N$, and $\sup_{x\notin N}|f_n(x)|=n$. The pointwise limit on $\mathbb R\setminus N$ is zero by (a), so this supremum rules out uniform convergence there by [Definition 49 (Modes of Function Convergence)](../Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md).$\blacksquare$

###### Dependencies.
- [Exercise 6.14(7) (Shrinking Spikes)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%287%29%20%28Shrinking%20Spikes%29.md)
- [Definition 49 (Modes of Function Convergence)](../Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)
- [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Definition 46 (The Lp Spaces)](../../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Definition 48 (Essentially Bounded Functions)](../../Chapter%208%20-%20Lp%20Spaces/Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)
- [Exercise 8.13(6) (Convergent Sequences Are Cauchy)](../../Chapter%208%20-%20Lp%20Spaces/Exercises/Exercise%208.13%286%29%20%28Convergent%20Sequences%20Are%20Cauchy%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 70 (70)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23). METU. [Source PDF](../../../_materials/Math419Notes.pdf). Source location: Exercises 9.11(3).

#mathematics #measure-theory #exercise
