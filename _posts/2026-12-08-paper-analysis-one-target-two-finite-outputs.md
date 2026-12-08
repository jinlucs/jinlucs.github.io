---
layout: post
title: "One Linear Target, Two Finite Outputs"
subtitle: "Two momentum allocations agree to first order while a product term separates their actual steps"
description: "A scalar two-layer network gives two zero-residual momentum allocations. Their finite outputs are one half and nine sixteenths, exposing the interaction that a linearized output target misses."
date: 2026-12-08 09:00:00 -0500
permalink: /reading/2026-12-08-one-target-two-finite-outputs/
categories: [paper-analysis]
tags: [optimization, momentum, neural-networks]
mathjax: true
source_url: https://arxiv.org/html/2612.11502v1
paper_date: "2026-12-07"
comic: /assets/img/reading/2026-12-08-one-target-two-finite-outputs.png
comic_alt: "Four panels show a scalar product network with target output one half, a one-sided momentum step reaching one half, a balanced step reaching nine sixteenths, and the interaction term that creates an error of one sixteenth."
author: "Research reading notes"
comments: false
social-share: false
---

An optimizer can make two parameter blocks agree on their combined first-order output change without making their finite steps equivalent. The discrepancy is small enough to disappear in a linearization, yet explicit enough to calculate exactly.

Yuehu Gong's [*Correcting AdamW Momentum with Feed-Forward Output Displacements*](https://arxiv.org/abs/2612.11502v1), first public December 7, fits a shared output target for the two FFN projections. [Section 2](https://arxiv.org/html/2612.11502v1#S2) derives direct descent on a linearized momentum surrogate. The tested [Section 3](https://arxiv.org/html/2612.11502v1#S3) variant instead uses preconditioned history trials, exact output displacements, a calibrated target scale and a norm cap to correct AdamW first moments. These are different update rules.

The following original scalar calculation isolates their mathematical distinction. It uses an identity activation, fixed weights during the inner calculation, and no ridge penalty. It is a model of the local output surrogate, rather than the complete AdamW algorithm.

![Four-panel comic: a scalar product network starts at output one and targets one half. A one-sided momentum allocation produces one half, while a balanced allocation produces nine sixteenths. Both satisfy the same first-order target; their product interaction differs by one sixteenth.](/assets/img/reading/2026-12-08-one-target-two-finite-outputs.png)

*The same linear prediction can hide different finite output errors.*

### Fix the output target before changing the buffers

Take one scalar input $$x=1$$, two scalar weights $$a=b=1$$, and output

$$
y=ab=1.
$$

Choose the task loss $$L(y)=y^2/2$$. Its output gradient at the starting point is $$\delta=L'(1)=1$$. With outer step size $$\eta=1/2$$, a step along the negative output gradient targets

$$
y_{\mathrm{target}}=y-\eta\delta=\frac12.
$$

This is one local gradient-step target. The task loss itself is minimized at zero, so hitting one half does not mean solving the full task.

Let $$u$$ and $$d$$ be the two scalar momentum values, with the proposed weight updates

$$
a^+=1-\eta u,\qquad b^+=1-\eta d.
$$

The first-order output change at the fixed starting weights is $$-\eta(u+d)$$. Dividing its squared mismatch from $$-\eta\delta$$ by $$\eta^2$$ gives the unregularized inner objective

$$
J(u,d)=\frac12(1-u-d)^2.
$$

Every allocation with $$u+d=1$$ has zero local residual. The target fixes the total contribution but leaves its division between the two weights undetermined.

### The exact output remembers how the work was divided

Multiplying the updated weights gives an exact expression:

$$
y^+=(1-\eta u)(1-\eta d)
=1-\eta(u+d)+\eta^2ud.
$$

The linear model discards the last term. Compare two allocations, both satisfying $$J=0$$.

For a one-sided allocation, $$u=1,d=0$$:

$$
(a^+,b^+)=\left(\frac12,1\right),\qquad
y^+=\frac12.
$$

For a balanced allocation, $$u=d=1/2$$:

$$
(a^+,b^+)=\left(\frac34,\frac34\right),\qquad
y^+=\frac9{16}.
$$

Their first-order output prediction is the same, namely one half. Their actual outputs differ by $$1/16$$. In the balanced case, the exact displacement is $$-7/16$$ rather than the predicted $$-1/2$$.

Both steps decrease the chosen task loss. The comparison concerns their different output-target errors; it does not establish that either momentum rule always decreases an arbitrary task loss.

More generally, keep $$u+d=1$$ and require $$u,d\geq0$$. The exact error relative to the local target is

$$
e=y^+-y_{\mathrm{target}}
=\eta^2u(1-u).
$$

Completing the square makes the full range visible:

$$
e=\eta^2\left[\frac14-\left(u-\frac12\right)^2\right],
\qquad 0\leq e\leq\frac{\eta^2}{4}.
$$

Among these nonnegative zero-residual allocations, balance maximizes the finite discrepancy and a one-sided allocation eliminates it. This is a statement about this scalar product and fixed total contribution. It is not a general preference for updating only one FFN matrix.

### What the shared inner residual can and cannot fix

Gradient descent on $$J$$ with inner step size $$\gamma$$ gives simultaneous updates

$$
u^+=u+\gamma(1-u-d),\qquad
d^+=d+\gamma(1-u-d).
$$

Define the summed response $$s=u+d$$. Then

$$
s^+-1=(1-2\gamma)(s-1),\qquad
u^+-d^+=u-d.
$$

The sum converges to one when $$0<\gamma<1$$, while the initial imbalance is preserved. There is no unique preferred allocation in this unregularized objective. Starting from zero with $$\gamma=1/2$$ reaches the balanced pair in one inner step; every subsequent shared-residual update is zero.

That stationary buffer pair still misses the finite output target by $$1/16$$. Optimizing the linearized surrogate more accurately cannot remove an error that the surrogate does not represent.

### The finite objective has a signal where the linear one is silent

Keep the same target and define the exact squared output error

$$
E(u,d)=\frac12\left[(1-\eta u)(1-\eta d)-(1-\eta)\right]^2.
$$

Here the target is fixed while differentiating the trial momentum values. Writing its signed residual as $$e$$ gives

$$
\frac{\partial E}{\partial u}=-\eta(1-\eta d)e,
\qquad
\frac{\partial E}{\partial d}=-\eta(1-\eta u)e.
$$

At the balanced pair with $$\eta=1/2$$,

$$
E=\frac1{512},\qquad
\frac{\partial E}{\partial u}
=\frac{\partial E}{\partial d}=-\frac3{128}.
$$

The finite objective therefore detects a remaining error even though both derivatives of $$J$$ are zero. Its negative gradient would increase both trial momentum values locally, reducing the output toward one half. This calculation explains the information available in a finite displacement; it does not identify these derivatives with the paper's scaled, preconditioned AdamW correction.

### What I would test before attributing a training gain

For optimizer design, the example separates two questions: whether the buffers share a target, and whether that target is evaluated through the actual finite step. A useful ablation would hold the preconditioner, learning rates, target scale, sampled tokens and correction budget fixed while changing only the displacement model. Otherwise, an endpoint improvement cannot isolate the contribution of cross-matrix interaction.

The paper's [Table 1](https://arxiv.org/html/2612.11502v1#S4.T1) reports a paired NLL advantage over tuned AdamW at 97.8M parameters; its 95% interval against per-matrix activation-keyed momentum includes zero. The specific contribution of coupling remains unresolved.

There are several boundaries to the scalar argument. Real GELU FFNs have activation curvature as well as interaction between matrix updates. Adaptive denominators and unequal matrix learning rates change the realized trial displacement. A local output target uses a gradient measured at the original network, so reducing its mismatch need not minimize the full network loss. Finally, the zero-residual continuum above relies on zero ridge penalty; positive regularization changes the inner optimum.

My next diagnostic would log the discrepancy between linearized and exact output displacement alongside target-error reduction. In this toy, the discrepancy is exactly $$\eta^2ud$$. If the finite model is responsible for an advantage, its benefit should be examined where that omitted term matters, with the rest of the optimizer held fixed.

**Source:** Gong, [arXiv:2612.11502v1](https://arxiv.org/abs/2612.11502v1), especially [Equations 2–6](https://arxiv.org/html/2612.11502v1#S2.E2) and [Equations 7–11](https://arxiv.org/html/2612.11502v1#S3.E7). The scalar construction and exact calculations above are developed here.

The comic was created with AI.
