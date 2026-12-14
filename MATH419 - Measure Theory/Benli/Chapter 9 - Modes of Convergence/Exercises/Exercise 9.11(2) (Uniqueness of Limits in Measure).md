
> [!ex] [Exercise 9.11(2) (Uniqueness of Limits in Measure)](Exercise%209.11%282%29%20%28Uniqueness%20of%20Limits%20in%20Measure%29.md): Suppose $(f_n)$ converges both to $f$ and to $g$ in measure. Show that $f=g$ almost everywhere.

###### Proof.
> [!pf] *Proof.* **Key idea.** If $|f-g|\ge\epsilon$ at a point, then at least one of $|f-f_n|$ and $|f_n-g|$ is at least $\epsilon/2$ there.
>
> Fix $\epsilon>0$. By the pointwise triangle inequality,
>
> $$
> \{|f-g|\ge\epsilon\}
> \subseteq \{|f-f_n|\ge\epsilon/2\}\cup\{|f_n-g|\ge\epsilon/2\}.
> $$
>
> By [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md), the measure of the set on the left is at most the sum of the measures of the two sets on the right. By [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md), both terms tend to zero. Hence $\mu(\{|f-g|\ge\epsilon\})=0$ for every $\epsilon>0$.
>
> Since $\{f\ne g\}=\bigcup_{k=1}^{\infty}\{|f-g|\ge 1/k\}$, countable subadditivity gives $\mu(\{f\ne g\})=0$. Therefore $f=g$ almost everywhere by [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md).$\blacksquare$

###### Dependencies.
- [Definition 50 (Convergence in Measure)](../Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)
- [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 70 (70)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 70 (70)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 9.11(2).

#mathematics #measure-theory #exercise
