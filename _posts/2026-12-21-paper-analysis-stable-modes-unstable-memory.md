---
layout: post
title: "Stable Modes Can Make an Unstable Memory"
subtitle: "Two frozen quadratic updates decay alone but grow when alternated"
date: 2026-12-21 09:00:00 -0500
permalink: /reading/2026-12-21-stable-modes-unstable-memory/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.29065v1"
paper_date: "2026-12-17"
comic: "/assets/img/reading/2026-12-21-stable-modes-unstable-memory.png"
comic_alt: "Two scalar quadratic memory modes each have spectral radius one half. Alternating them gives a two-step transition with spectral radius (5+sqrt(21))/8, greater than one. A separate capped-write recurrence with forgetting one half bounds the weight magnitude by two."
description: "An exact switched-quadratic example passes both frozen stability checks yet diverges under alternation. A sharp switching boundary and a bounded-write comparison distinguish spectral diagnostics from a global state bound."
comments: false
social-share: false
author: "Research reading notes"
---

A memory updated online encounters a sequence of losses. Checking each update as if its curvature remained fixed can miss instability created by their order. The example below has two positive quadratic curvatures and a common optimum. Each fixed mode decays, but alternating them produces an unbounded trajectory.

[Stability of deep test-time-training memories: divergence and silent collapse](https://arxiv.org/abs/2612.29065v1), by Joseph Léger and coauthors, separates divergence from loss of memory diversity. Its frozen-quadratic analysis is explicitly a diagnostic: Appendix A warns that switching stable factors can amplify. The exact example here quantifies that warning. See [Proposition 1](https://arxiv.org/html/2612.29065v1#Thmproposition1) and [Appendix A, Remark 1](https://arxiv.org/html/2612.29065v1#Thmremark1).

## A scalar memory with momentum and forgetting

Let $$w_t$$ be a scalar memory weight and $$s_t$$ its momentum buffer. At step $$t$$, use the quadratic loss

$$
\ell_t(w)=\frac12\lambda_t w^2.
$$

Both curvatures used below are positive, and every loss has the same minimizer, zero. Gradients are evaluated at the current weight. Fix momentum retention $$\eta=1/2$$, forgetting $$\alpha=1/2$$ and write scale $$\theta=1$$:

$$
s_t=\frac12s_{t-1}-\lambda_t w_{t-1},
\qquad
w_t=\frac12w_{t-1}+s_t.
$$

The raw write is the whole buffer. With state $$y_t=(w_t,s_t)^\top$$, the update is exactly linear:

$$
y_t=A(\lambda_t)y_{t-1},
\qquad
A(\lambda)=
\begin{pmatrix}
1/2-\lambda&1/2\\
-\lambda&1/2
\end{pmatrix}.
$$

This is a switched quadratic diagnostic. It has no deep-network approximation, stale chunk gradients or token-level key–value model. Its purpose is to isolate what a frozen spectral check can establish.

## Each mode is asymptotically stable

For fixed curvature, the matrix has trace $$1-\lambda$$ and determinant $$1/4$$. Its eigenvalues lie strictly inside the unit disk exactly when

$$
\vert1-\lambda\vert<1+1/4,
\quad\text{or equivalently}\quad
-1/4<\lambda<9/4.
$$

Choose $$\lambda_1=1/4$$ and $$\lambda_2=2$$. The two matrices are

$$
A_1=
\begin{pmatrix}1/4&1/2\\-1/4&1/2\end{pmatrix},
\qquad
A_2=
\begin{pmatrix}-3/2&1/2\\-2&1/2\end{pmatrix}.
$$

The first has eigenvalues $$(3\pm i\sqrt7)/8$$; the second has the repeated eigenvalue $$-1/2$$. Both have spectral radius $$1/2$$, so repeated application of either fixed matrix tends to zero.

This is asymptotic decay, not a claim that every step shortens every vector. For example, $$A_2(1,0)^\top=(-3/2,-2)^\top$$ has Euclidean norm $$5/2$$. The second mode can expand a state before its repeated powers eventually decay. That distinction permits switching to sustain the amplification.

## The alternating product is unstable

Alternate curvatures $$1/4,2,1/4,2,\ldots$$. One two-step cycle has transition

$$
P=A_2A_1=
\begin{pmatrix}
-1/2&-1/2\\
-5/8&-3/4
\end{pmatrix}.
$$

Its trace is $$-5/4$$ and determinant $$1/16$$. Consequently,

$$
\mu_\pm=\frac{-5\pm\sqrt{21}}8,
\qquad
\rho(P)=\frac{5+\sqrt{21}}8\approx1.19782>1.
$$

The product has a growing direction even though both factors pass the fixed-mode check. Along that direction the sign reverses each cycle, while the magnitude increases by approximately 19.8% per cycle.

Start from $$y_0=(1,0)^\top$$. The coefficient of the growing eigenvalue in the first coordinate is $$(\sqrt{21}-1)/(2\sqrt{21})>0$$, so this initial state actually excites the instability. Exact early values include

$$
w_0=1,\quad w_2=-1/2,\quad w_4=9/16,
\quad w_{12}=4729/4096>1.
$$

The growth follows an initial transient; it is not monotone from the first step. No external forcing or moving optimum is needed.

![Two stable fixed modes form an unstable alternating product. The product spectral radius exceeds one, while a separate write cap and positive forgetting give a uniform weight bound.](/assets/img/reading/2026-12-21-stable-modes-unstable-memory.png)

The panels compare separate fixed-mode tests, the alternating product, its growing eigenvalue, and a bounded-write variant. The final panel changes the write rule; it is a separate recurrence.

## Locate the switching boundary exactly

Keep the first curvature at $$1/4$$ and replace the second by $$x\ge0$$. Direct multiplication gives

$$
\operatorname{tr}(A(x)A_1)=\frac14-\frac{3x}4,
\qquad
\det(A(x)A_1)=\frac1{16}.
$$

For a real quadratic characteristic polynomial with this determinant, both roots are inside the unit disk exactly when the absolute trace is less than $$17/16$$. Therefore,

$$
\left\vert\frac14-\frac{3x}4\right\vert<\frac{17}{16}
\quad\Longleftrightarrow\quad
0\le x<\frac74,
$$

where the equivalence uses the stipulated domain $$x\ge0$$. The frozen second mode remains stable until $$x=9/4$$. Thus the whole interval

$$
\frac74<x<\frac94
$$

passes both frozen checks but fails under this alternating schedule. At $$x=7/4$$, the cycle eigenvalues are $$-1$$ and $$-1/16$$, so strict asymptotic stability is already lost at the boundary.

This is an exact boundary for this particular period-two sequence. It is not a stability region for every possible switching schedule.

## A write cap gives a different kind of guarantee

The paper's [Lemma 1](https://arxiv.org/html/2612.29065v1#Thmlemma1) requires a uniform write bound and a positive forgetting floor. It bounds the weight state without a quadratic approximation. That is a boundedness guarantee, rather than a promise of contraction or useful retention.

For our example, retain the same buffer recurrence but replace the raw write with

$$
u_t=\operatorname{clip}(s_t,-1,1),
\qquad
w_t=\frac12w_{t-1}+u_t.
$$

Starting from $$w_0=1$$, unrolling the scalar norm inequality gives

$$
\vert w_t\vert
\le2^{-t}+\sum_{j=0}^{t-1}2^{-j}
=2-2^{-t}\le2.
$$

This bound does not depend on the order of the curvatures. Since $$\lambda_t\le2$$ in the chosen stream, it also yields $$\vert s_t\vert\le8$$ from $$\vert s_t\vert\le\frac12\vert s_{t-1}\vert+4$$ and $$s_0=0$$. The buffer is not itself clipped; its bound follows separately from the bounded weight and curvature.

The first clipped write occurs at step eight. Both trajectories reach $$s_8=575/512$$ before writing. The raw weight becomes $$103/128$$, while the capped rule writes one and gives $$w_8=349/512$$. After this point, the product matrix $$P$$ no longer describes the capped system. Its guarantee comes from the scalar inequality above.

The forgetting assumption matters: if forgetting is zero and every bounded write equals one, then $$w_t=w_0+t$$. A cap alone does not prevent accumulation.

## What I would monitor in an online memory

The source's [collapse analysis and limitations](https://arxiv.org/html/2612.29065v1#S5.SS2) distinguish state participation ratio from exact matrix rank and measure storage separately from prediction loss. Its experiments do not impose the forgetting floor required for a global design certificate. Finite replay evidence should be read within that scope.

For an online or federated system, I would track three different questions: whether the state stays bounded, how perturbations propagate through the ordered updates, and whether the state still retrieves the information it is meant to retain. A favorable answer to one does not settle the others.

The switching example makes sequence order particularly important. A histogram of curvatures or a report of individually stable gates cannot recover the product behavior. I would compare actual schedules with controlled reorderings, track finite-window amplification, and test whether any enforced write and forgetting bounds hold globally. Retrieval probes would remain necessary even after the state bound is established.

The comic was created with AI.
