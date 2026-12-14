
> [!ex] [Exercise 8.13(6) (Convergent Sequences Are Cauchy)](Exercise%208.13%286%29%20%28Convergent%20Sequences%20Are%20Cauchy%29.md): Show that every convergent sequence in a normed linear space is a Cauchy sequence.

###### Proof.
> [!pf] *Proof.* **Key idea.** Use the limit $x$ as the intermediate point in the triangle inequality.
>
> Suppose $x_n\to x$ in a normed linear space $(V,\|\cdot\|)$. Given $\epsilon>0$, choose $N\in\mathbb{N}$ such that $\|x_n-x\|<\epsilon/2$ whenever $n\ge N$. For all $m,n\ge N$, the triangle inequality and absolute homogeneity of the norm give
>
> $$
> \begin{aligned}
> \|x_n-x_m\|
> &=\|(x_n-x)+(x-x_m)\|\\
> &\le\|x_n-x\|+\|x_m-x\|\\
> &<\frac{\epsilon}{2}+\frac{\epsilon}{2}
> =\epsilon.
> \end{aligned}
> $$
>
> Thus $(x_n)$ is Cauchy by [Definition 47 (Cauchy Sequences and Completeness)](../Definition%2047%20%28Cauchy%20Sequences%20and%20Completeness%29.md).$\blacksquare$

###### Dependencies.
- [Definition 47 (Cauchy Sequences and Completeness)](../Definition%2047%20%28Cauchy%20Sequences%20and%20Completeness%29.md)
- [Definition 44 (Norm and Seminorm)](../Definition%2044%20%28Norm%20and%20Seminorm%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 65 (65)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 65 (65)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 8.13(6).

#mathematics #measure-theory #exercise
