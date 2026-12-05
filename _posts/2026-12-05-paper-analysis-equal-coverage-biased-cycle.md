---
layout: post
title: "Equal Coverage, Biased Cycles"
subtitle: "A rotating two-client schedule can visit every block equally and still miss the global optimum"
description: "An exact quadratic example separates block exposure from optimization: a fair two-round rotation has a stable cycle, and even its average remains biased."
date: 2026-12-05 09:00:00 -0500
permalink: /reading/2026-12-05-equal-coverage-biased-cycle/
categories: [paper-analysis]
mathjax: true
source_url: https://arxiv.org/html/2612.05426v1
paper_date: "2026-12-03"
comic: /assets/img/reading/2026-12-05-equal-coverage-biased-cycle.png
comic_alt: "Four panels define two quadratic client losses, rotate clients across two scalar blocks with equal exposure, show the exact cycle between (8/5,6/5) and (6/5,8/5), and compare its average (7/5,7/5) with the optimum (4/3,4/3)."
author: "Research reading notes"
comments: false
social-share: false
---

Counting how often a parameter is trained is useful. It does not record where its gradients were evaluated. A perfectly even schedule can therefore produce a persistent cycle around the wrong center.

Rebol and Kimovski’s [*UnitFL: Low-Latency Heterogeneous Federated Learning across the Edge-Cloud Continuum*](https://arxiv.org/abs/2612.05426v1), first public December 3, combines offline capability matching with rotating trainable blocks. [Section 3.3](https://arxiv.org/html/2612.05426v1#S3.SS3) shifts client indices cyclically; [Section 5.2.5](https://arxiv.org/html/2612.05426v1#S5.SS2.SSS5) measures block-update counts. The paper’s experiments also expose utilization and accuracy trade-offs ([Sections 6.1–6.2](https://arxiv.org/html/2612.05426v1#S6)). Its evenness claims should be distinguished from a convergence theorem; none is supplied.

### Fix the aggregation rule first

[Algorithm 3](https://arxiv.org/html/2612.05426v1#alg3) retains an old-weight contribution and divides the trained-weight sum by an active-set size. Its aggregation line uses undefined symbols $$U_b,U^{(r)}$$ after defining contributors as $$D_b$$. The following independent model specifies an all-active-client denominator explicitly; it does not infer an unverified implementation convention.

There are two scalar parameter blocks, $$w=(x,y)\in\mathbb R^2$$, and two equally weighted clients. Both participate every round. Each trains one assigned block using one exact gradient step of size $$\eta$$, with the other block frozen. Let $$i(b,r)$$ be the sole trainer of block $$b$$ in round $$r$$. The server averages that local coordinate with the unchanged baseline from the other client:

$$
\widetilde w_{i,b}=w_b-\eta\,\partial_b F_i(w),\qquad
w_b^+=\frac12w_b+\frac12\widetilde w_{i(b,r),b}
=w_b-\alpha\,\partial_b F_{i(b,r)}(w),
\quad \alpha:=\frac\eta2.
$$

The baseline factor matters. Averaging only contributing clients would produce a different effective step. Everything below concerns the explicitly stated rule.

### Two clients and a perfectly even rotation

Choose Euclidean squared losses

$$
F_A(w)=\frac12\lVert w\rVert^2,\qquad
F_B(w)=\lVert w-(2,2)\rVert^2.
$$

Client B has twice A’s curvature. Completing the square in their equally weighted objective gives

$$
F(w):=\frac{F_A(w)+F_B(w)}2
=\frac43+\frac34\left\lVert w-\left(\frac43,\frac43\right)\right\rVert^2.
$$

Thus $$w^*=(4/3,4/3)$$ and $$F^*=4/3$$. This objective is strongly convex, so ambiguity about a local minimum cannot explain a failure.

In phase 0, assign A to $$x$$ and B to $$y$$. In phase 1, swap them. Repeat. Every block is trained once per round, and every client–block pair appears exactly once per two-round period. At local step $$\eta=1/2$$, the effective server step is $$\alpha=1/4$$. A’s assigned coordinate undergoes $$z\mapsto3z/4$$; B’s undergoes $$z\mapsto z/2+1$$. The two simultaneous round maps are therefore

$$
P_0(x,y)=\left(\frac34x,\frac12y+1\right),\qquad
P_1(x,y)=\left(\frac12x+1,\frac34y\right).
$$

Each map uses the current global baseline. Equal counts have not made the two clients evaluate their gradients at the same point.

### An exact attracting cycle

Compose one complete period:

$$
P_1P_0(x,y)=\left(\frac38x+1,\frac38y+\frac34\right).
$$

This affine map is a contraction with factor $$3/8$$. Solving its fixed-point equations gives the even-phase checkpoint $$w_E=(8/5,6/5)$$. Applying the intervening round yields

$$
\left(\frac85,\frac65\right)
\quad\xrightarrow{P_0}\quad
\left(\frac65,\frac85\right)
\quad\xrightarrow{P_1}\quad
\left(\frac85,\frac65\right).
$$

For example, the first arrow computes $$\tfrac34\cdot\tfrac85=\tfrac65$$ and $$\tfrac12\cdot\tfrac65+1=\tfrac85$$. The second reverses these coordinates. From any initialization, successive even checkpoints approach $$w_E$$ geometrically; odd checkpoints approach $$w_O=(6/5,8/5)$$. Individual rounds do not converge to one point.

At either phase, the objective gap is

$$
F(w_E)-F^*=F(w_O)-F^*
=\frac34\left[\left(\frac4{15}\right)^2+
\left(-\frac2{15}\right)^2\right]=\frac1{15}.
$$

Even averaging the two limiting checkpoints leaves a bias:

$$
\bar w=\frac{w_E+w_O}2=\left(\frac75,\frac75\right),\qquad
\bar w-w^*=\left(\frac1{15},\frac1{15}\right),\qquad
F(\bar w)-F^*=\frac1{150}>0.
$$

Averaging helps here, but it does not recover the optimizer. This last gap is the loss of the averaged model, not the average of the two checkpoint losses.

### Where the error enters

Keep the same losses and schedule but let $$0<\alpha<1/2$$. Define $$s_A=1-\alpha$$, $$s_B=1-2\alpha$$, and $$r=s_As_B$$. A full period becomes

$$
T(x,y)=\bigl(rx+4\alpha,\;ry+4\alpha(1-\alpha)\bigr).
$$

Since $$0<r<1$$, its attracting checkpoint and the mean of its two phases are

$$
w_E=\left(\frac4{3-2\alpha},\frac{4(1-\alpha)}{3-2\alpha}\right),\qquad
\bar w=\frac{2(2-\alpha)}{3-2\alpha}(1,1).
$$

Subtracting the optimum shows a first-order parameter bias and a second-order objective gap:

$$
\bar w-w^*=\frac{2\alpha}{3(3-2\alpha)}(1,1),\qquad
F(\bar w)-F^*=\frac{2\alpha^2}{3(3-2\alpha)^2}.
$$

Here the order statements concern the small-step limit of the fixed-step cycle, not a convergence proof for a changing learning-rate schedule.

For a useful control, collect the same four client–block gradients at one frozen global snapshot, then apply their sum once per block with coefficient $$\alpha$$. That produces

$$
G(w)=w-\alpha\bigl(\nabla F_A(w)+\nabla F_B(w)\bigr)
=(1-3\alpha)w+4\alpha(1,1).
$$

It fixes $$w^*$$ and contracts for the stated range of $$\alpha$$. Direct subtraction isolates the rotation’s evaluation-order error:

$$
T(w)-G(w)=2\alpha^2(x,y-2).
$$

The gradient-evaluation count is the same in this toy. The timing is different: the rotating scheme updates the baseline between phases; the control holds it fixed. Small per-period errors persist because the period’s contraction gap also shrinks with the step size.

### What this suggests for federated experiments

My research judgment is to log checkpoint phase and gradient-evaluation time alongside block counts. A balanced histogram can conceal different gradients, because clients have different curvature and later updates act on weights changed by earlier ones. The control above gives a way to separate this mechanism from insufficient block exposure.

A concrete study would keep clients, block budgets, local steps, and total gradient evaluations fixed, then compare deterministic rotation, independently randomized assignments, and a shared-snapshot control. Report final checkpoints and cycle averages separately. Also report time to a fixed objective or accuracy target: a cheaper scheduler is valuable only in relation to the training progress it buys.

This example has full participation, two separable scalar blocks, exact gradients, and constant steps. It includes neither quantization nor neural-network coupling, capability profiling, changing availability, or multiple local steps. It diagnoses a finite-step mechanism under a specified aggregation rule; it does not attribute the paper’s empirical accuracy gaps to that mechanism. Random assignments require a separate variance analysis, and practical shared-snapshot coordination has latency and storage costs. Equal exposure remains useful, but a stronger optimization claim needs assumptions on these additional effects.

### The example in four panels

![Four panels show two client objectives, an exactly balanced rotation, its stable two-checkpoint cycle, and the residual bias after averaging.](/assets/img/reading/2026-12-05-equal-coverage-biased-cycle.png)

The schedule visits all four client–block pairs once. The update maps use the retained baseline and the trained coordinate in equal proportions. Those maps create the displayed cycle; averaging its two phases leaves an objective gap of one over 150.

The comic was created with AI.
