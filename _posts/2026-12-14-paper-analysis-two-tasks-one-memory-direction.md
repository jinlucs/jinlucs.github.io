---
layout: post
title: "Two Tasks, One Memory Direction"
subtitle: "An exact kernel-regression example separates a stable learning cycle from the direction the model cannot represent"
description: "Two realizable tasks produce a two-point cycle when a fixed coreset retains one kernel direction. Exact losses, a contraction certificate and a damping calculation separate oscillation, historical forgetting and irreducible representation error."
date: 2026-12-14 09:00:00 -0500
permalink: /reading/2026-12-14-two-tasks-one-memory-direction/
categories: [paper-analysis]
tags: [continual-learning, kernel-methods, coresets]
mathjax: true
source_url: https://arxiv.org/html/2612.18964v1
paper_date: "2026-12-11"
comic: /assets/img/reading/2026-12-14-two-tasks-one-memory-direction.png
comic_alt: "Four panels define two jointly realizable tasks, restrict a linear kernel model to one coreset direction, show its limiting coefficients two thirds and four thirds, and prove a mean task-loss floor of one despite a zero-loss full model."
author: "Research reading notes"
comments: false
social-share: false
---

A model can have stable long-run behavior while repeatedly losing performance on a previous task. To understand that behavior, it helps to separate the directions stored by the model from the movement allowed by its update.

Hung, Candocia and Davenport's [*Forgetting in Continual Kernel Ridge Regression with a Fixed Coreset*](https://arxiv.org/abs/2612.18964v1), first public December 11, analyzes fixed, jointly realizable tasks revisited cyclically. Its full learner approaches their common interpolant; restricting the representation to a coreset can instead yield a periodic cycle. The [subspace-constrained update](https://arxiv.org/html/2612.18964v1#S3.E6) penalizes movement from the previous function while fitting the current task. The following numerical instance develops that geometry explicitly.

![Four-panel comic: the full vector zero, two fits both tasks. Restricting the representation to the first input leaves a single coefficient. Alternating proximal updates approach two thirds after task A and four thirds after task B, increasing task A loss from four ninths to sixteen ninths. Every restricted model has mean task loss at least one, while the full model can attain zero.](/assets/img/reading/2026-12-14-two-tasks-one-memory-direction.png)

*The coreset fixes a function space; repeatedly fitting a task does not add the direction missing from that space.*

### Two tasks that a full model fits exactly

Use the linear kernel $$k(x,z)=x^\top z$$ on the finite input space consisting of

$$
a=\begin{pmatrix}1\\0\end{pmatrix},
\qquad b=\begin{pmatrix}1\\1\end{pmatrix}.
$$

Its Gram matrix is $$\begin{pmatrix}1&1\\1&2\end{pmatrix}$$, with determinant one. The associated RKHS consists of functions $$f_w(x)=w^\top x$$ with norm $$\lVert w\rVert_2$$; the kernel is bounded on this finite domain, with maximum diagonal value two.

Task A contains input $$a$$ with label zero. Task B contains input $$b$$ with label two. Their losses are

$$
L_A(w)=w_1^2,
\qquad L_B(w)=(w_1+w_2-2)^2.
$$

The common interpolant is $$w^*=(0,2)^\top$$. At each visit, minimize the current task loss plus $$\lambda\lVert w-w_{\rm old}\rVert_2^2$$, starting at zero. This is a penalty around the previous model, rather than a penalty around the origin.

Choose the fixed coreset to contain only $$a$$. Its kernel span restricts the model to $$w=(c,0)^\top$$. Both inputs now receive prediction $$c$$, so

$$
L_A(c)=c^2,
\qquad L_B(c)=(c-2)^2.
$$

No coefficient fits both tasks. The coreset is a representation basis in this update; past examples are not jointly added to the current fitting objective.

### Solve the alternating updates

Set $$\lambda=1$$ and visit A, then B, repeatedly. Differentiating the two scalar proximal objectives gives

$$
A:\quad c\longmapsto\frac c2,
\qquad B:\quad c\longmapsto\frac{c+2}{2}.
$$

Let $$b_k$$ denote the coefficient after the kth B visit, with $$b_0=0$$. One full A–B cycle yields

$$
b_{k+1}=\frac{b_k}{4}+1,
\qquad b_k=\frac43\left(1-4^{-k}\right).
$$

The error at each B phase contracts by exactly one quarter per cycle. The limiting coefficients are

$$
c_A=\frac23,
\qquad c_B=\frac43.
$$

The two phase losses are exact:

$$
\begin{array}{c|cc}
&L_A&L_B\\ \hline
\text{after A}&4/9&16/9\\
\text{after B}&16/9&4/9
\end{array}
$$

At stationarity, a B visit increases the A loss by $$16/9-4/9=4/3$$. A stable cycle therefore need not preserve the performance achieved immediately after a task visit.

### Historical forgetting and total loss measure different things

The paper's [historical-average forgetting](https://arxiv.org/html/2612.18964v1#S2.E1) compares current losses with the losses immediately after their past task visits. For our restricted learner, it is

$$
F(t)=\frac1{t-1}\sum_{s=1}^{t-1}
\left[L_{\tau(s)}(c_t)-L_{\tau(s)}(c_s)\right],
$$

where odd visits use A and even visits use B. At either limiting phase, the average current loss over the two equally frequent tasks is $$10/9$$. The historical average of each visited task's own post-training loss tends to $$4/9$$. Early transient terms vanish in these averages, giving

$$
\lim_{t\to\infty}F(t)=\frac{10}{9}-\frac49=\frac23.
$$

The one-visit loss increase $$4/3$$ and the historical forgetting limit $$2/3$$ are thus different quantities.

There is also an error that no restricted update can remove. For every coefficient,

$$
\overline L(c):=\frac{L_A(c)+L_B(c)}2
=(c-1)^2+1\geq1.
$$

Averaging the two limiting functions gives coefficient one and attains this floor. It removes the cycle's extra $$1/9$$ mean loss, but the full interpolant's zero loss remains unattainable within this one-dimensional representation.

### More damping shrinks the cycle, not the missing direction

For any fixed $$\lambda>0$$, put $$r=\lambda/(1+\lambda)$$. The A update is $$c\mapsto rc$$ and the B update is $$c\mapsto rc+2(1-r)$$. Their limiting coefficients are

$$
c_A=1-d,\qquad c_B=1+d,
\qquad d=\frac1{1+2\lambda}.
$$

Repeating the loss calculation gives

$$
\text{cycle width}=2d,
\qquad F_\infty=2d,
\qquad \overline L(c_A)=\overline L(c_B)=1+d^2.
$$

These are stationary limits taken first at fixed $$\lambda$$. Subsequently increasing $$\lambda$$ sends forgetting toward zero and mean loss toward one. The cycle contraction factor is $$r^2$$, which approaches one, so stronger damping also slows convergence to that stationary regime. A small forgetting number can coexist with persistent prediction error.

### Verify what the full representation can recover

For the unrestricted model with $$\lambda=1$$, let $$e=w-w^*$$. The A and B error maps are respectively $$R_A=\operatorname{diag}(1/2,1)$$ and $$R_B=I-bb^\top/3$$. Their full-cycle product is

$$
R_BR_A=
\begin{pmatrix}1/3&-1/3\\-1/6&2/3\end{pmatrix},
\qquad \lVert R_BR_A\rVert_2
\leq\lVert R_BR_A\rVert_F=\frac56<1.
$$

Thus the full model converges to $$w^*$$ from zero, with the sufficient cycle bound $$\lVert w_{2k}-w^*\rVert_2\leq2(5/6)^k$$. Adding the other observed input $$b$$ to a fixed coreset restores this full span.

The missing direction is visible directly in the kernel residual:

$$
k(b,b)-\frac{k(b,a)^2}{k(a,a)}=2-1=1.
$$

My research judgment is to measure this representational deficit alongside cycle amplitude and historical forgetting. Increasing damping addresses motion within the stored span; adding an informative direction addresses a different error. For this example, averaging helps oscillation, while a second kernel center removes the representation floor.

The construction uses two fixed noiseless tasks and in-sample losses. It is an explicit instance for an arbitrarily chosen coreset, not a claim about every coreset or an out-of-sample guarantee. Selecting or changing a coreset during training requires analysis beyond this fixed-span calculation.

**Source:** Hung, Candocia and Davenport, [arXiv:2612.18964v1](https://arxiv.org/abs/2612.18964v1), Sections II–IV, Equation 6 and Theorem 4. The numerical tasks, cycle formulas and contraction certificate above are developed here.

The comic was created with AI.
