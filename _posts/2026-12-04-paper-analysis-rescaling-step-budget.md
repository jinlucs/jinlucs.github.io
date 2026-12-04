---
layout: post
title: "One Function, Two Learning-Rate Budgets"
subtitle: "A ReLU rescaling preserves predictions while changing gradient speed and finite-step stability"
description: "An exact two-weight example connects conserved balance, faster amplitude decay, an overshooting gradient step, and the learning rates that restore matching trajectories."
date: 2026-12-04 09:00:00 -0500
permalink: /reading/2026-12-04-rescaling-step-budget/
categories: [paper-analysis]
tags: [optimization, geometry, relu]
mathjax: true
source_url: https://arxiv.org/html/2612.06200v1
paper_date: "2026-12-03"
comic: /assets/img/reading/2026-12-04-rescaling-step-budget.png
comic_alt: "Four panels compare ReLU weights (1,1) and (2,1/2), their gradient-flow speeds, a unit gradient step that raises the rescaled loss to 81/32, and compensating input and output learning rates 4 and 1/4."
comments: false
social-share: false
author: "Research reading notes"
---

Two networks can initially compute exactly the same function and still need different learning rates. The distinction appears with just one hidden ReLU and two trainable weights.

Leroy, Nurisso, and Vaccarino’s [*Rescaling shapes the geometry and dynamics of learning in ReLU networks*](https://arxiv.org/abs/2612.06200v1), first public December 3, studies positive rescaling on directed acyclic networks. Its [Theorem 5](https://arxiv.org/html/2612.06200v1#Thmtheorem5) gives a unique representative at each prescribed balance for circulating parameters: every hidden node lies on a nonzero input-to-output path. The [balance law](https://arxiv.org/html/2612.06200v1#S2.SS3) concerns gradient flow; [Proposition 31](https://arxiv.org/html/2612.06200v1#Thmtheorem31) relates rescaling to restricted per-edge learning rates. Here is a separate scalar calculation of the resulting step-size problem.

### Same function, different gradients

Take a bias-free model with a linear output,

$$
f_{u,v}(x)=v\rho(ux),\qquad \rho(z)=\max(z,0),\qquad u>0.
$$

Use the single datum $$x=1$$, target zero, and unregularized loss $$L(u,v)=\tfrac12 f_{u,v}(1)^2$$. Write $$q=uv$$. In this active region,

$$
L=\frac12q^2,\qquad \nabla L=(uv^2,u^2v)=q(v,u).
$$

Positive homogeneity gives $$f_{\alpha u,v/\alpha}=f_{u,v}$$ for every $$\alpha>0$$ and every real input. Compare initialization A, $$(u,v)=(1,1)$$, with B, $$(u,v)=(2,\tfrac12)$$. Both implement $$\rho(x)$$, have $$q=1$$ and loss $$1/2$$. Their gradients are $$(1,1)$$ and $$(\tfrac12,2)$$. Functional equality has not made the Euclidean gradients equal.

### The conserved balance changes the amplitude clock

For continuous gradient flow, a dot denotes differentiation in time:

$$
\dot u=-uv^2,\qquad \dot v=-u^2v.
$$

Define the scalar balance $$c=u^2-v^2$$. Direct differentiation yields

$$
\dot c=2u(-uv^2)-2v(-u^2v)=0,
\qquad
\dot q=-q(u^2+v^2).
$$

Because $$(u^2+v^2)^2=c^2+4q^2$$ and the sum is nonnegative,

$$
\dot q=-q\sqrt{c^2+4q^2}.
$$

Initially, A has $$c=0$$ and $$\dot q=-2$$; B has $$c=15/4$$ and $$\dot q=-17/4$$. The rescaled model initially reduces its amplitude faster. For A, the exact solution is $$q_A(t)=1/(1+2t)$$. For B, $$q>0$$ at finite times and its decay speed at any common positive amplitude exceeds A’s, since $$\sqrt{(15/4)^2+4q^2}>2q$$. Scalar comparison therefore gives $$q_B(t)<q_A(t)$$ for $$t>0$$.

This is an amplitude calculation. The paper’s [Theorem 25](https://arxiv.org/html/2612.06200v1#Thmtheorem25) bounds angular reorientation of a neuron’s larger side, rather than every possible loss-decay rate. Our scalar example has no changing direction under this flow, so faster amplitude decay does not test that angular bound.

### A unit step reverses the ranking

Now use simultaneous gradient descent with common step $$\eta$$, computing both gradients at the old weights:

$$
u_+=u-\eta qv,\qquad v_+=v-\eta qu.
$$

Multiplying and subtracting squared coordinates gives two exact identities:

$$
q_+=q\left[1-\eta\sqrt{c^2+4q^2}+\eta^2q^2\right],
\qquad
c_+=c(1-\eta^2q^2).
$$

Here $$q_+=u_+v_+$$; it equals the next prediction at $$x=1$$ when $$u_+\geq0$$. Balance conservation has acquired a finite-step error. For the steps below, the hidden input weight stays nonnegative, so the loss is exactly $$q_+^2/2$$.

At $$\eta=1$$, A moves to $$(0,0)$$, with loss zero. B instead moves to

$$
(u_+,v_+)=\left(\frac32,-\frac32\right),\qquad
q_+=-\frac94,\qquad
L_+=\frac{81}{32}>\frac12.
$$

The negative output weight is allowed: the output is linear, while the hidden unit is still active. B’s faster initial flow has become a loss-increasing discrete step.

For a less extreme comparison, $$\eta=1/2$$ gives A’s next weights $$(1/2,1/2)$$ and loss $$1/32$$. B’s next weights are $$(7/4,-1/2)$$, with loss $$49/128$$. Both improve, but B improves much less.

There is an exact local budget here. At the common initial $$q=1$$, A has $$q_+=(1-\eta)^2$$. B has $$q_+=1-17\eta/4+\eta^2$$. Restrict to $$0<\eta\leq1$$ so that both endpoint predictions obey the active-region formula. A strictly decreases the loss throughout this interval. B strictly decreases it exactly when

$$
0<\eta<\eta_{\mathrm{crit}},\qquad
\eta_{\mathrm{crit}}=\frac{17-\sqrt{161}}8\approx0.538928.
$$

At the boundary B ties its initial loss. This is a one-step, initialization-specific threshold, not a global convergence guarantee. Indeed, B hits zero loss already at $$\eta=1/4$$. The example calls for calibrated steps; it does not rank balanced initialization as universally faster.

### Restore the matching update

Let $$\theta=(u,v)$$ and $$S=\operatorname{diag}(\alpha,\alpha^{-1})$$. Differentiating $$L(S\theta)=L(\theta)$$ gives $$\nabla L(S\theta)=S^{-1}\nabla L(\theta)$$ wherever the gradients exist. Consequently,

$$
S\theta-\eta S^2\nabla L(S\theta)
=S\bigl(\theta-\eta\nabla L(\theta)\bigr).
$$

Thus matching the original trajectory in rescaled coordinates requires input and output steps $$\eta\alpha^2$$ and $$\eta\alpha^{-2}$$. This identity is exact for simultaneous gradient descent, rather than a small-step approximation. Use a consistent ReLU derivative convention at zero if continuing through a kink.

For B, $$\alpha=2$$. With base step one, choose steps $$4$$ for $$u$$ and $$1/4$$ for $$v$$:

$$
u_+=2-4\left(\frac12\right)=0,\qquad
v_+=\frac12-\frac14(2)=0.
$$

These are compensating rates applied **at the rescaled weights**. Conversely, mapping uniform-rate training from B back to A’s coordinates produces rates $$1/4$$ and $$4$$. Specifying the coordinate system prevents an apparent inversion of the two factors.

### What to measure next

For distributed training or model merging, this suggests a useful control experiment: positively rescale clients to the same initial function, then compare common-rate and compensating-rate local updates. If a gap disappears under compensation, parameter geometry alone can explain it in this controlled setting. With multiple neurons, communicating function-preserving scale conventions could matter even when all clients initially agree on predictions.

The calculation uses one active, bias-free neuron, one sample, a linear output, no regularization, and simultaneous deterministic updates. It contains no directional learning, client heterogeneity, normalization layers, momentum, or adaptive state. Extending its compensation identity to a practical optimizer requires transforming that optimizer’s state and update rule as well. A one-step loss decrease also says nothing by itself about generalization or communication efficiency.

My research judgment is to compare function change per update after scale calibration, alongside the learning-rate sweep. A raw loss curve at one shared learning rate can conflate a geometric change in the training problem with a change in numerical step size.

### The example in four panels

![Four panels compare identical initial ReLU functions, faster rescaled gradient flow, a loss-increasing unit step, and compensating learning rates.](/assets/img/reading/2026-12-04-rescaling-step-budget.png)

The first panel fixes the shared function. The second compares the exact initial derivatives of its amplitude. The third evaluates one simultaneous unit step. The fourth applies the compensating rates at the rescaled weights and recovers the matching zero-loss endpoint.

The comic was created with AI.
