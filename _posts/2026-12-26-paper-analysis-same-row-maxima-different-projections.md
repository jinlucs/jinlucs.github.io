---
layout: post
title: "Same Row Maxima, Different Projections"
subtitle: "An exact matrix example shows how clipping multiplicities set the right budget allocation."
date: 2026-12-26 09:00:00 -0500
permalink: /reading/2026-12-26-same-row-maxima-different-projections/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.41356v1"
paper_date: "2026-12-24"
comic: "/assets/img/reading/2026-12-26-same-row-maxima-different-projections.png"
comic_alt: "Four panels show a two-by-two matrix with row maxima four and three, a feasible maxima-only shortcut costing twenty-seven eighths, the exact projection with caps three and one, and the extra cost of three eighths."
description: "Two matrices share their row maxima and norm budget but need different Euclidean projections. Exact clipping costs reveal a three-eighths gap and the radius at which a row disappears."
comments: false
social-share: false
author: "Research reading notes"
---

A constraint can depend only on row maxima while the nearest feasible matrix depends on every entry. This matters when a projection is used inside an optimizer: satisfying the constraint alone does not make an update the Euclidean projection.

Laurent Condat's [Linear-Time Projection onto the l1,infinity Norm Ball](https://arxiv.org/abs/2612.41356v1) establishes an exact algorithm with deterministic worst-case linear arithmetic complexity. Its setting connects directly to structured sparsity and constrained learning. The example below isolates the geometry before considering computational cost.

![Four-panel comic comparing a maxima-only shortcut with the exact matrix projection under a row-max norm budget of four.](/assets/img/reading/2026-12-26-same-row-maxima-different-projections.png)

## Specify the matrix metric as well as the constraint

Use the row convention

$$
\|X\|_{1,\infty}=\sum_i\max_j |x_{ij}|,
\qquad
P_s(Y)=\arg\min_{\|X\|_{1,\infty}\leq s}\frac12\|X-Y\|_F^2.
$$

The squared Frobenius norm sums the squared matrix entries. The feasible set is closed and convex, so this strictly convex objective has a unique minimizer. We take nonnegative matrices; arbitrary signs can be restored entry by entry after projecting the absolute values.

Introduce a nonnegative cap $$t_i$$ for each row, with $$\sum_i t_i\leq s$$. For fixed caps, the closest allowed entry is $$x_{ij}=\min(y_{ij},t_i)$$. Thus the cap problem is

$$
\min_{t_i\geq0,\ \sum_i t_i\leq s}\sum_i f_i(t_i),
\qquad
f_i(t)=\frac12\sum_j(y_{ij}-t)_+^2,
\qquad (u)_+=\max(u,0).
$$

Every entry above its cap contributes to the cost. A row with two clipped entries has a different marginal cost from a row with one, even if their maxima are the same.

## A feasible shortcut leaves an exact gap

Consider this original example:

$$
Y=\begin{pmatrix}4&4\\3&0\end{pmatrix},\qquad s=4.
$$

Its row maxima are $$(4,3)$$ and its norm is $$7$$. One tempting shortcut is to project that two-dimensional vector onto the nonnegative simplex of total mass four. Both coordinates stay positive, so subtracting $$3/2$$ from each gives caps

$$
t^{\mathrm{short}}=(5/2,3/2),\qquad
X^{\mathrm{short}}=\begin{pmatrix}5/2&5/2\\3/2&0\end{pmatrix}.
$$

This matrix is feasible: its row maxima sum to four. But its matrix-distance cost is

$$
C_{\mathrm{short}}=\frac12\left[\left(\frac32\right)^2+\left(\frac32\right)^2+\left(\frac32\right)^2\right]=\frac{27}{8}.
$$

To solve the actual problem, the budget binds: otherwise some cap below its original row maximum could be increased to reduce the cost. Write $$t_2=4-t_1$$. Caps above a row maximum are unnecessary, leaving $$1\leq t_1\leq4$$. The cost becomes

$$
C(t_1)=(4-t_1)^2+\frac12(t_1-1)^2
=3+\frac32(t_1-3)^2.
$$

The unique minimum is therefore

$$
t^*=(3,1),\qquad
X^*=\begin{pmatrix}3&3\\1&0\end{pmatrix},\qquad
C_*=3.
$$

The shortcut's excess cost is exactly $$27/8-3=3/8$$. It gives too little cap to the row where lowering the cap modifies two entries.

## What the common multiplier equalizes

Differentiate the cap objective:

$$
f_i'(t)=-\sum_j(y_{ij}-t)_+.
$$

When the input lies outside the ball, a common multiplier $$\lambda>0$$ satisfies

$$
\sum_j(y_{ij}-t_i)_+=\lambda\quad\text{if }t_i>0,
\qquad
\sum_j y_{ij}\leq\lambda\quad\text{if }t_i=0.
$$

These are the cap problem's stationarity conditions, including the lower-bound condition for a vanished row. They agree with [Proposition 1](https://arxiv.org/html/2612.41356v1#Thmproposition1). For our optimum, the removed masses are

$$
(4-3)+(4-3)=2,\qquad (3-1)+(0-1)_+=2.
$$

Thus $$\lambda=2$$. Equal removed mass is different from equal reduction in the row maximum: the cap reductions are one and two.

For a direct comparison, replace just the second entry of the first row by zero:

$$
\widetilde Y=\begin{pmatrix}4&0\\3&0\end{pmatrix}.
$$

The row maxima remain $$(4,3)$$, but now each positive row has only one clipped entry. At the same radius four, its exact caps are $$(5/2,3/2)$$, with cost $$9/4$$. The shortcut happens to be correct for this second matrix. The maxima cannot distinguish these two cap-allocation problems.

More generally, within a region where row $$i$$ has a fixed set of $$q_i>0$$ clipped entries with sum $$S_i$$, a positive cap obeys $$t_i=(S_i-\lambda)/q_i$$. If the positive rows and clipped sets stay fixed, differentiating the binding budget gives

$$
\frac{dt_i}{ds}=\frac{1/q_i}{\sum_{\ell:t_\ell>0}1/q_\ell}.
$$

For the first matrix, $$q_1=2$$ and $$q_2=1$$. An extra unit of radius is split one-third to the first cap and two-thirds to the second. This is a local sensitivity formula; it changes when a cap meets another entry or a row becomes zero.

## Follow the radius through a row disappearing

For the original $$Y$$, the entire path for $$0<s<7$$ is explicit:

$$
(t_1,t_2)=
\begin{cases}
(s,0),&0<s\leq5/2,\\
((s+5)/3,(2s-5)/3),&5/2\leq s<7,
\end{cases}
$$

with

$$
\lambda(s)=
\begin{cases}
8-2s,&0<s\leq5/2,\\
2(7-s)/3,&5/2\leq s<7.
\end{cases}
$$

As the radius decreases through $$s=5/2$$, the second row disappears, exactly when $$\lambda=3$$ reaches that row's total mass. The optimal value is

$$
C_*(s)=
\begin{cases}
(4-s)^2+9/2,&0<s\leq5/2,\\
(7-s)^2/3,&5/2\leq s<7.
\end{cases}
$$

The two pieces and their first derivatives agree at the transition. Away from it, $$-dC_*/ds=\lambda(s)$$: the multiplier measures the marginal benefit of relaxing the budget. For $$s\geq7$$, the input is already feasible and the projection is $$Y$$.

## Computational promise and research judgment

[Theorem 1 and its proof](https://arxiv.org/html/2612.41356v1#Thmtheorem1) use weighted medians to discard at least a quarter of unresolved candidates per round. Aggregating resolved rows avoids revisiting them. The resulting work sum is geometric, giving $$O(nm)$$ operations and memory with worst-case linear selection subroutines in the real-number model. [Remark 2](https://arxiv.org/html/2612.41356v1#Thmremark2) separates a floating-point termination safeguard from output accuracy. [Section 7](https://arxiv.org/html/2612.41356v1#S7) does not claim universal runtime superiority.

For constrained learning, I would first check the cap objective and the sign and row conventions, then verify the projection's optimality conditions alongside its norm residual. A feasible output can still implement a different optimizer, as the exact $$3/8$$ gap demonstrates. In a large training system I would also measure memory traffic and near-zero row stability: a better operation bound alone does not establish an end-to-end training improvement. The most useful follow-up is to test whether certified projections preserve their cost advantage under repeated calls, especially as the radius crosses row-removal thresholds.

### Source

Laurent Condat, [Linear-Time Projection onto the l1,infinity Norm Ball, arXiv:2612.41356v1](https://arxiv.org/abs/2612.41356v1), submitted December 24, 2026. [Full text](https://arxiv.org/html/2612.41356v1) · [PDF](https://arxiv.org/pdf/2612.41356v1).

The comic was created with AI.
