---
layout: post
title: "A Convex Test for One Negative Direction"
subtitle: "Homogeneity turns an indefinite quadratic threshold into an exact convex certificate on an L1 ball"
description: "A two-dimensional quadratic has one negative eigenvalue and a global minimum of minus one half between the L1 ball's vertices. Normalizing that direction gives a convex test with exact values seven quarters and nine quarters."
date: 2026-12-13 09:00:00 -0500
permalink: /reading/2026-12-13-convex-test-negative-direction/
categories: [paper-analysis]
tags: [optimization, quadratic-programming, convex-certificates]
mathjax: true
source_url: https://arxiv.org/html/2612.16731v1
paper_date: "2026-12-10"
comic: /assets/img/reading/2026-12-13-convex-test-negative-direction.png
comic_alt: "Four panels give an indefinite two-by-two matrix, normalize its single negative direction into a convex threshold test, compare seven quarters and nine quarters with two, and certify a global minimum of minus one half at two opposite edge midpoints."
author: "Research reading notes"
comments: false
social-share: false
---

An eigenvalue count describes curvature, while a global optimization problem also depends on its domain and lower-order terms. A useful solver decision begins with all three.

Chen and Xia's [*Standard Quadratic Programming Is NP-Hard with One Negative Direction*](https://arxiv.org/abs/2612.16731v1), first public December 10, separates two settings. Exact binary-encoded rational threshold tests remain NP-hard on a general simplex with one negative direction, including on its tangent space. Yet [Theorem 2](https://arxiv.org/html/2612.16731v1#Thmtheorem2) gives a polynomial-time convex test for homogeneous quadratics on an L1 ball with at most one negative eigenvalue. The calculation below develops an explicit instance of that normalization.

![Four-panel comic: a quadratic matrix has eigenvalues minus one and three. A negative threshold becomes a convex minimization under y1 plus y2 equals one. The test values seven quarters and nine quarters give opposite answers when compared with two. A direct bound certifies the original minimum minus one half at plus or minus the vector one half, one half.](/assets/img/reading/2026-12-13-convex-test-negative-direction.png)

*The convex problem answers a global threshold question without making the original quadratic convex.*

### A minimum between the vertices

Consider the rational matrix and objective

$$
H=\begin{pmatrix}1&-2\\-2&1\end{pmatrix}
=3I-2hh^\top,\qquad h=\begin{pmatrix}1\\1\end{pmatrix},
\qquad f(x)=x^\top Hx.
$$

The feasible set is the symmetric unit L1 ball, $$\lvert x_1\rvert+\lvert x_2\rvert\leq1$$. The matrix has eigenvalues $$-1$$ along $$(1,1)^\top$$ and $$3$$ along $$(1,-1)^\top$$. Its quadratic is therefore nonconvex.

All four vertices of the ball have objective one; the origin has objective zero. The feasible point $$x=(1/2,1/2)^\top$$ has objective $$-1/2$$.

To prove this is globally optimal, set $$u=x_1+x_2$$ and $$v=x_1-x_2$$. Then

$$
f(x)=-\frac{u^2}{2}+\frac{3v^2}{2}
\geq-\frac12,
\qquad \lvert u\rvert\leq\lVert x\rVert_1\leq1.
$$

Equality requires $$u=\pm1$$ and $$v=0$$, giving precisely the two minimizers $$x=\pm(1/2,1/2)^\top$$. Checking only vertices would miss both.

### Replace a negative threshold by a normalization

For $$\alpha>0$$, ask whether a feasible point satisfies $$f(x)\leq-\alpha$$. Define the convex value

$$
C_\alpha=\min_{y_1+y_2=1}
\left\{3\lVert y\rVert_2^2+\alpha\lVert y\rVert_1^2\right\}.
$$

The exact equivalence for this example is

$$
\min_{\lVert x\rVert_1\leq1}f(x)\leq-\alpha
\quad\Longleftrightarrow\quad C_\alpha\leq2.
$$

Here is a direct check. A negative-value witness has $$s=h^\top x\neq0$$, since otherwise $$f(x)=3\lVert x\rVert_2^2\geq0$$. Set $$y=x/s$$. Then $$h^\top y=1$$ and

$$
3\lVert y\rVert_2^2+\alpha\lVert y\rVert_1^2
=\frac{3\lVert x\rVert_2^2+\alpha\lVert x\rVert_1^2}{s^2}
\leq\frac{3\lVert x\rVert_2^2+\alpha}{s^2}
\leq2.
$$

Conversely, given a normalized $$y$$ whose convex objective is at most two, set $$x=y/\lVert y\rVert_1$$. Its L1 norm is one, and

$$
f(x)=\frac{3\lVert y\rVert_2^2-2}{\lVert y\rVert_1^2}
\leq-\alpha.
$$

Both directions use the quadratic scaling of the objective and symmetry of the ball.

### Solve the convex certificate exactly

On the hyperplane $$y_1+y_2=1$$, Cauchy–Schwarz and the triangle inequality give

$$
y_1^2+y_2^2\geq\frac12,
\qquad \lVert y\rVert_1\geq1.
$$

Both bounds are attained at $$y=(1/2,1/2)^\top$$. Thus

$$
C_\alpha=\frac32+\alpha.
$$

For $$\alpha=1/4$$, the test value is $$7/4\leq2$$, so reaching objective $$-1/4$$ or lower is possible. For $$\alpha=3/4$$, the value is $$9/4>2$$, so reaching $$-3/4$$ or lower is impossible. At $$\alpha=1/2$$, the value is exactly two and the threshold is attained. These answers match the direct global minimum $$-1/2$$.

This is a convex quadratic program after introducing variables $$z_i\geq y_i$$, $$z_i\geq-y_i$$ and $$\eta\geq z_1+z_2$$: minimize $$3\lVert y\rVert_2^2+\alpha\eta^2$$ under those linear constraints and $$y_1+y_2=1$$. The positive coefficient of $$\eta^2$$ makes its optimum equal the squared-norm formulation.

### A whole family with fully supported minimizers

The geometry persists in any dimension. Let $$e$$ denote the all-ones vector, let $$a>0$$ and $$b>a/n$$, and set

$$
H_n=aI-bee^\top.
$$

Its eigenvalues are $$a-bn<0$$ and $$a$$ with multiplicity $$n-1$$. Write $$s=e^\top x$$. For $$\lVert x\rVert_1\leq1$$,

$$
x^\top H_nx
=a\lVert x\rVert_2^2-bs^2
\geq\left(\frac an-b\right)s^2
\geq\frac an-b.
$$

The second inequality uses $$\lvert s\rvert\leq1$$ and the negative coefficient. Equality holds precisely at $$x=\pm e/n$$. A single negative direction therefore coexists with a minimizer using every coordinate. The L1 budget here does not supply a sparsity guarantee.

The corresponding normalized convex value is $$a/n+\alpha$$, obtained from $$e^\top y=1$$, $$\lVert y\rVert_2^2\geq1/n$$ and $$\lVert y\rVert_1\geq1$$. Comparing it with $$b$$ recovers the same exact minimum.

### What matters before using this test

The paper's tractable result requires homogeneity and the norm-ball domain. Allowing a linear term or a second negative eigenvalue yields an NP-hard problem class. The simplex reduction concerns exact thresholds in binary encoding; strong NP-hardness remains open, and useful approximation is not ruled out.

For the explicit family above, a simplex tangent direction satisfies $$e^\top d=0$$ and hence $$d^\top H_nd=a\lVert d\rVert_2^2$$. Its curvature on that tangent space is positive. This family illustrates the tractable norm-ball case, rather than the intrinsically nonconvex simplex instances used for hardness.

For a training subproblem, I would first check whether a gradient term is present: $$g^\top d+d^\top Hd$$ scales differently from $$d^\top Hd$$ alone. Fixing one quadratic projection cannot absorb both degrees of scaling. An eigenvalue count alone consequently does not select an exact solver for the general local model.

I would also separate a global value certificate from a vertex heuristic and a sparsity claim. The family above has closed-form certificates and dense minimizers, making it a useful diagnostic case for implementations of low-negative-index optimization. Near a threshold, exact rational structure or a certified numerical error bound matters more than an unqualified eigenvalue tolerance.

**Source:** Chen and Xia, [arXiv:2612.16731v1](https://arxiv.org/abs/2612.16731v1), especially Sections 2–3 and Theorem 2. The explicit matrices, family and numerical certificates above are worked out here.

The comic was created with AI.
