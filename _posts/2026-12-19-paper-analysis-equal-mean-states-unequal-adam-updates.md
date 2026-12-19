---
layout: post
title: "Equal Mean States, Unequal Adam Updates"
subtitle: "An exact rounding example separates moment accuracy from update accuracy"
date: 2026-12-19 09:00:00 -0500
permalink: /reading/2026-12-19-equal-mean-states-unequal-adam-updates/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.29311v1"
paper_date: "2026-12-17"
comic: "/assets/img/reading/2026-12-19-equal-mean-states-unequal-adam-updates.png"
comic_alt: "A scalar Adam state has first moment one half, second moment one, and update one half. Unbiased second-moment rounding to one quarter or nine quarters gives a mean reconstructed update of three quarters. Direct stochastic rounding of the update to one third or one preserves its mean of one half."
description: "A two-level compression example shows how an unbiased second moment can yield a biased Adam update, then follows both stored states through one more exact recurrence."
comments: false
social-share: false
author: "Research reading notes"
---

An optimizer consumes a function of its stored state. Preserving the state's mean need not preserve that function's mean. For Adam, the division by a square root makes this distinction concrete: an unbiased second moment can produce a biased parameter-update direction.

[ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311v1), by Darshan Prabhu, Dan Jurafsky and Preethi Jyothi, stores a gradient scale and normalized update instead of raw moments. Its exact coordinate identity omits epsilon; the practical method additionally factors the scale and quantizes the update. These are separate approximations. See [Section 3.2](https://arxiv.org/html/2612.29311v1#S3.SS2) and [Appendix A](https://arxiv.org/html/2612.29311v1#A1).

## The exact coordinates

Work with one scalar coordinate. Let $$m_t,v_t$$ be the bias-corrected first and second moments, and write their recurrences as

$$
m_t=(1-a_t)m_{t-1}+a_tg_t,
\qquad
v_t=(1-b_t)v_{t-1}+b_tg_t^2,
$$

where $$a_t=(1-\beta_1)/(1-\beta_1^t)$$ and $$b_t=(1-\beta_2)/(1-\beta_2^t)$$. Our convention uses bias-corrected moments throughout; the uncorrected moving averages would have different coefficients.

For now set epsilon to zero and require positive scales. Define $$s_t=\sqrt{v_t}$$, $$u_t=m_t/s_t$$ and $$z_t=g_t/s_{t-1}$$. Substitution gives

$$
s_t=s_{t-1}\sqrt{1-b_t+b_tz_t^2},
\qquad
u_t=\frac{(1-a_t)u_{t-1}+a_tz_t}
{\sqrt{1-b_t+b_tz_t^2}}.
$$

This is a change of coordinates: $$m_t=s_tu_t$$ and $$v_t=s_t^2$$ recover the moments. For a positive rescaling of the entire gradient history by $$\lambda$$, both $$m_t$$ and $$s_t$$ scale by $$\lambda$$, while $$u_t$$ stays unchanged. No quantization theorem is needed for this algebra.

The initialization requires separate treatment: for a nonzero first gradient, $$s_1=\vert g_1\vert$$ and $$u_1=\operatorname{sign}(g_1)$$. A zero scale cannot be used as a divisor. The following example keeps every relevant scale positive.

## Two unbiased stored scalars

Choose $$\beta_1=1/3$$, $$\beta_2=1/2$$ and prescribed gradients $$g_1=-1,g_2=1$$. At step two, the bias-corrected weights for the first moment are $$1/4,3/4$$. Consequently,

$$
m_2=\frac14(-1)+\frac34(1)=\frac12,
\qquad v_2=1,\qquad s_2=1,\qquad u_2=\frac12.
$$

Consider two deliberately simple storage tests. Each rounds one scalar to two possible levels and keeps the other coordinate exact. They are not the paper's four-bit codebook or a comparison of complete memory layouts.

**Moment storage.** Keep $$m_2=1/2$$ exactly and round $$v_2=1$$ to

$$
V_q=\begin{cases}
1/4,&\text{with probability }5/8,\\
9/4,&\text{with probability }3/8.
\end{cases}
$$

The rounding is unbiased because

$$
\mathbb E[V_q]=\frac58\frac14+\frac38\frac94=1.
$$

Yet reconstructing the normalized update yields

$$
u_{\rm raw}=\frac{1/2}{\sqrt{V_q}}
=\begin{cases}1,&\text{with probability }5/8,\\
1/3,&\text{with probability }3/8.
\end{cases}
$$

Its mean is $$3/4$$ rather than $$1/2$$. The mean update is 50% too large in this particular test. Its mean squared error relative to the exact update is

$$
\mathbb E[(u_{\rm raw}-1/2)^2]
=\frac58\left(\frac12\right)^2
+\frac38\left(-\frac16\right)^2
=\frac16.
$$

**Update storage.** Keep $$s_2=1$$ exactly and stochastically round $$u_2=1/2$$ directly to the same two output levels, $$1/3$$ and $$1$$. Unbiased rounding uses different probabilities:

$$
U_q=\begin{cases}1/3,&\text{with probability }3/4,\\
1,&\text{with probability }1/4.
\end{cases}
\qquad \mathbb E[U_q]=\frac12.
$$

Here $$\mathbb E[(U_q-1/2)^2]=1/12$$. Both tests preserve the mean of the scalar being stored; only the second preserves the mean of this update readout. Its squared error is also smaller for these chosen levels. Other codebooks, scale errors and histories can change the comparison.

![Two-level rounding preserves the second moment's mean but raises the reconstructed update's mean from one half to three quarters; direct stochastic rounding preserves the update's mean of one half.](/assets/img/reading/2026-12-19-equal-mean-states-unequal-adam-updates.png)

The comic follows the exact state, second-moment rounding, nonlinear reconstruction, and direct update rounding. Each branch uses the probabilities from the calculation above.

## Respect the order of operations

[Algorithm 1](https://arxiv.org/html/2612.29311v1#alg1) applies the current update before quantizing it for storage. [Section 3.2.2](https://arxiv.org/html/2612.29311v1#S3.SS2.SSS2) uses stochastic rounding after clipping to its codebook range. Conditional unbiasedness applies within that range; clipping is a different operation. A bounded update need not lie inside $$[-1,1]$$.

Thus the storage readout above should not be mistaken for the current step in Algorithm 1. We can carry the example forward to a step where the stored state actually matters. Prescribe $$g_3=0$$, still with exact arithmetic and no scale factorization, clipping or epsilon.

At step three, $$a_3=9/13$$ and $$b_3=4/7$$. The normalized recurrence is linear in the previous update because the new gradient is fixed:

$$
u_3=c\,u_2,
\qquad
c=\frac{4/13}{\sqrt{3/7}}=\frac{4\sqrt{21}}{39}.
$$

The exact target is $$c/2$$. With update storage, the next update is $$cU_q$$, so its mean remains $$c/2$$. With rounded second-moment storage, the next bias-corrected moments are $$m_3=2/13$$ and $$v_3=(3/7)V_q$$. Therefore,

$$
u_{3,\rm raw}
=c\frac{1/2}{\sqrt{V_q}},
\qquad
\mathbb E[u_{3,\rm raw}]=\frac{3c}{4}.
$$

The mean discrepancy survives into a later recurrence; it is not an artifact of applying quantization at the wrong point. This is a prescribed-gradient replay calculation. In an optimization trajectory, gradients can depend on parameters changed by earlier rounding, so this example does not establish unbiased future training dynamics for update storage.

## Why the discrepancy appears

For positive $$v$$, the function $$v^{-1/2}$$ is strictly convex. With a positive, exactly retained first moment $$m$$,

$$
\mathbb E\!\left[\frac{m}{\sqrt{V_q}}\right]
\ge\frac{m}{\sqrt{\mathbb E[V_q]}}.
$$

Nontrivial randomness makes the inequality strict. This argument needs positivity and integrability; it does not cover arbitrary correlated errors in both moments. For a negative retained first moment the inequality reverses.

The local sensitivity explains the preference for a different compression target. If $$\delta m,\delta v$$ are small perturbations around a positive second moment, then

$$
\delta u\approx\frac{\delta m}{\sqrt v}
-\frac{m}{2v^{3/2}}\,\delta v.
$$

A small moment error can be strongly amplified when $$v$$ is small. Coordinate-wise moment error alone consequently gives an incomplete account of optimizer error. The exact two-level example illustrates the finite-error version of that concern.

## Epsilon is part of the identity

The zero-epsilon assumption matters even before compression. For ordinary finite-epsilon Adam, let $$u=m/(s+\epsilon)$$ with $$s=\sqrt v$$. Keeping this definition exactly gives

$$
s_t=\sqrt{(1-b_t)s_{t-1}^2+b_tg_t^2},
\qquad
u_t=\frac{(1-a_t)(s_{t-1}+\epsilon)u_{t-1}+a_tg_t}
{s_t+\epsilon}.
$$

The previous numerator contains $$s_{t-1}+\epsilon$$. After dividing through by $$s_{t-1}>0$$, epsilon also becomes $$\epsilon/s_{t-1}$$. Adding an unchanged epsilon to a normalized recurrence is not automatically the same finite-epsilon algorithm. Numerical safeguards and coordinate identities deserve separate correctness checks.

## What I would evaluate next

For memory-constrained and distributed training, I would compare compression methods using **update error and its propagation**, alongside bytes and moment reconstruction error. This example favors update storage under exact scales, but it leaves scale compression deliberately untouched. A useful next test would vary scale error and update error separately, then examine their interaction under changing gradient signs and magnitudes.

The paper's [experiments and limitations](https://arxiv.org/html/2612.29311v1#S4) support an empirical memory–performance tradeoff, not pathwise equality of the compressed optimizer to Adam. My research priority would be an error budget that separates scale reconstruction, update rounding, clipping and finite-epsilon effects. Such a decomposition would make precision allocation easier to justify than a single global bit width.

The comic was created with AI.
