---
layout: post
title: "A Cholesky Solve Can Point Uphill"
subtitle: "A positive definite scaling matrix needs a second safeguard when its triangular factor sets the update"
description: "An exact two-dimensional example gives an uphill triangular solve despite a positive definite moment-type matrix. A shift chosen from the factor's symmetric part restores descent and lowers the same quadratic at the same step size."
date: 2026-12-11 09:00:00 -0500
permalink: /reading/2026-12-11-cholesky-solve-uphill/
categories: [paper-analysis]
tags: [optimization, adaptive-methods, numerical-linear-algebra]
mathjax: true
source_url: https://arxiv.org/html/2612.17227v1
paper_date: "2026-12-10"
comic: /assets/img/reading/2026-12-11-cholesky-solve-uphill.png
comic_alt: "Four panels show a positive definite matrix and its Cholesky factor, an uphill solve with shift one half, a symmetric-part correction using shift two, and quadratic values rising to 185 over 81 or falling to 68 over 81 at the same unit step."
author: "Research reading notes"
comments: false
social-share: false
---

Positive definiteness of a scaling matrix does not automatically make a solve with its nonsymmetric triangular factor a descent step. The relevant positivity condition moves with the operation we actually apply.

Lim, Liu and Tang's [*The numerical optimizer's ADAM*](https://arxiv.org/abs/2612.17227v1), first public December 10, reconstructs Adam through NOAH, using gradient outer-product history and a Cholesky-factor solve. Diagonal, block and banded variants trade retained correlations against cost. [Section 2, Equation 2.1](https://arxiv.org/html/2612.17227v1#S2.E1) adds a safeguard on the factor's symmetric part. The following original calculation makes its geometric role explicit.

![Four-panel comic: a positive definite matrix factors as R transpose R. Solving with R plus a shift of one half produces an uphill direction. Raising the shift to two makes the symmetric part positive definite and gives a downhill step; the same unit step changes the quadratic from one to 185 over 81 or 68 over 81.](/assets/img/reading/2026-12-11-cholesky-solve-uphill.png)

*Positive pivots and positive eigenvalues of a triangular factor do not determine its quadratic form.*

### Start with an unambiguous positive definite matrix

Consider the given scaling matrix and its upper Cholesky factor:

$$
M=\begin{pmatrix}1&4\\4&17\end{pmatrix}
=R^\top R,
\qquad R=\begin{pmatrix}1&4\\0&1\end{pmatrix}.
$$

The leading principal minors of $$M$$ are one and one, so it is positive definite. Its factor has positive diagonal entries and eigenvalues equal to one, but it is not symmetric.

Take the objective $$f(x)=\lVert x\rVert_2^2/2$$ at $$x=(1,1)^\top$$. The current gradient is $$g=(1,1)^\top$$ and $$f(x)=1$$. Treat $$M$$ as prescribed local scaling data and set the moment numerator equal to the current gradient. This isolates factor geometry from momentum lag; constructing a particular zero-initialized moment history would impose additional constraints.

For a shift $$s>0$$, define

$$
T_s=R+sI,\qquad T_s^\top p_s=g,
\qquad x^+=x-\gamma p_s.
$$

Forward substitution gives

$$
p_s=\begin{pmatrix}
1/(1+s)\\
1/(1+s)-4/(1+s)^2
\end{pmatrix},
\qquad
g^\top p_s=\frac{2(1+s)-4}{(1+s)^2}.
$$

Because the actual direction is $$-p_s$$, first-order descent requires $$g^\top p_s>0$$.

### A positive shift that still goes uphill

With $$s=1/2$$, the triangular system has positive diagonal entries and remains easy to solve. Yet

$$
p_{1/2}=\begin{pmatrix}2/3\\-10/9\end{pmatrix},
\qquad g^\top p_{1/2}=-\frac49.
$$

The directional derivative along the proposed update is therefore positive:

$$
\left.\frac{d}{d\gamma}f(x-\gamma p_{1/2})\right|_{\gamma=0}
=-g^\top p_{1/2}=\frac49.
$$

For this quadratic, the entire finite-step change is exact:

$$
f(x-\gamma p)-f(x)
=-\gamma g^\top p+\frac{\gamma^2}{2}\lVert p\rVert_2^2.
$$

Both terms are positive for the bad solve and any $$\gamma>0$$. Reducing the step size cannot turn this direction into a decreasing step.

### The symmetric part locates the threshold

The symmetric part of the shifted factor is

$$
\operatorname{sym}(T_s)
=\frac{T_s+T_s^\top}{2}
=\begin{pmatrix}1+s&2\\2&1+s\end{pmatrix}.
$$

Its eigenvalues are $$s+3$$ and $$s-1$$. A positive shift alone leaves an indefinite quadratic form whenever $$0<s<1$$. The threshold for positive definiteness is $$s>1$$. At $$s=1$$, our particular gradient gives zero first-order improvement, followed by a positive quadratic term.

Choose $$s=2$$. Now the symmetric-part eigenvalues are one and five, and

$$
p_2=\begin{pmatrix}1/3\\-1/9\end{pmatrix},
\qquad g^\top p_2=\frac29>0.
$$

Use the same finite step size $$\gamma=1$$ in both cases:

$$
\begin{aligned}
s=1/2:\quad&x^+=\begin{pmatrix}1/3\\19/9\end{pmatrix},
&f(x^+)=\frac{185}{81}>1,\\
s=2:\quad&x^+=\begin{pmatrix}2/3\\10/9\end{pmatrix},
&f(x^+)=\frac{68}{81}<1.
\end{aligned}
$$

The correction changes the direction, not just the length of the same direction.

### A short proof for a general triangular solve

Let $$T$$ be nonsingular, let $$p=T^{-\top}g$$, and suppose

$$
\operatorname{sym}(T)\succeq\nu I,\qquad\nu>0.
$$

Since $$g=T^\top p$$, the key identity is

$$
g^\top p=p^\top Tp
=p^\top\operatorname{sym}(T)p
\geq\nu\lVert p\rVert_2^2.
$$

The skew-symmetric part contributes zero to a real quadratic form. Also, $$\lVert g\rVert_2\leq\lVert T\rVert_2\lVert p\rVert_2$$, so

$$
g^\top p\geq\frac{\nu}{\lVert T\rVert_2^2}\lVert g\rVert_2^2.
$$

This is the descent mechanism behind a symmetric-part safeguard. Positive eigenvalues of $$T$$ by themselves cannot replace it: the bad triangular factor above already has them.

If the gradient of $$f$$ is $$L$$-Lipschitz, the descent lemma adds a usable step-size condition:

$$
f(x-\gamma p)\leq f(x)
-\gamma\left(\nu-\frac{L\gamma}{2}\right)\lVert p\rVert_2^2.
$$

Thus $$0<\gamma<2\nu/L$$ is sufficient for decrease when $$p\neq0$$. For the corrected toy, $$\nu=L=1$$ and our unit step satisfies this bound.

### Momentum introduces a separate discrepancy

The toy sets the moment numerator to $$g$$ deliberately. With a history-dependent numerator $$m$$, the system instead reads $$T^\top p=m$$. The same reasoning gives

$$
g^\top p\geq\nu\lVert p\rVert_2^2
-\lVert g-m\rVert_2\lVert p\rVert_2.
$$

A factor correction controls the first term. It does not automatically eliminate lag between the current gradient and the averaged numerator. This distinction matters when interpreting an adaptive optimizer through a single local solve.

The paper's [Theorem 3.1](https://arxiv.org/html/2612.17227v1#S3) additionally assumes a lower-bounded smooth objective, fixed decay rates in $$[0,1)$$, uniformly bounded corrected factors and inverses, and a sufficiently small fixed step. Its complete proof is deferred to an in-preparation manuscript.

### What I would compare in an adaptive method

My research judgment is to evaluate retained correlations together with the correction needed to use them. A richer moment approximation can change both the triangular geometry and the diagonal safeguard. Comparing sparsity patterns without tracking that safeguard can obscure which part of an update actually improves the objective.

For a block or banded method, I would track the smallest symmetric-part eigenvalue or a conservative lower bound, the correction magnitude, $$g^\top p$$, and the numerator mismatch $$\lVert g-m\rVert$$. These quantities separate factorization success, descent of the realized direction, and the influence of momentum. Cost comparisons should include the correction and the solve.

The given matrix here is scaling information rather than the true Hessian of the quadratic, which is the identity. The calculation establishes a local geometric requirement and a smoothness-based descent bound. It makes no performance ranking between complete Adam and NOAH runs.

**Source:** Lim, Liu and Tang, [arXiv:2612.17227v1](https://arxiv.org/abs/2612.17227v1), especially Section 2, Equation 2.1, and Theorem 3.1. The matrix example, finite-step values and local proofs above are developed here.

The comic was created with AI.
