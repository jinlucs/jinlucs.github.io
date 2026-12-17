---
layout: post
title: "One Spectral Fold, Two Gradient Calls"
subtitle: "Matched quadratic spectra separate finite termination, asymptotic rates, and oracle cost"
date: 2026-12-17 09:00:00 -0500
permalink: /reading/2026-12-17-spectral-fold-gradient-cost/
categories: [paper-analysis]
tags: [optimization, heavy-ball, spectral-analysis, gradient-regularization]
mathjax: true
source_url: "https://arxiv.org/abs/2612.23803v1"
paper_date: "2026-12-15"
comic: "/assets/img/reading/2026-12-17-spectral-fold-gradient-cost.png"
comic_alt: "Four panels show two three-dimensional quadratic spectra, (1,9,9) and (1,5,9), both with condition number nine. The map lambda minus lambda squared over ten sends 1 and 9 to 9/10, but 5 to 5/2. With tuned parameters the first transformed quadratic reaches zero in one update costing two original gradient calls. The second has asymptotic factor one quarter per update and one half per original gradient call, matching baseline Heavy-Ball's per-call factor."
description: "An exact family of three-dimensional quadratics shows when negative gradient norm regularization collapses a spectrum, when the middle eigenvalue limits acceleration, and how two gradient calls change the rate comparison."
comments: false
social-share: false
author: "Research reading notes"
---

Two quadratics can have the same dimension, minimizer, and condition number, yet respond very differently to the same gradient regularization. In one, a spectral transformation makes every direction equally curved and permits exact termination. In the other, an interior eigenvalue survives the transformation. Its asymptotic factor improves per update, but the update requires two original gradient calls.

## The paper's proposal

Shunki Arata's [*Instance-Wise Acceleration of the Heavy-Ball Method via Negative Gradient Norm Regularization*](https://arxiv.org/abs/2612.23803v1) has a December 15 version date and a December 16 announcement. It applies Heavy-Ball to recursively modified potentials, approximating their gradients through first-order differences. The analysis is local near a smooth minimizer with positive definite Hessian. [Lemmas 1–2](https://arxiv.org/html/2612.23803v1#S3) describe the spectral transformation and matching local derivative; [Theorem 1](https://arxiv.org/html/2612.23803v1#S4.SS1) counts $$2^K$$ gradient calls at depth $$K$$. The [midpoint spectrum in Figure 3](https://arxiv.org/html/2612.23803v1#S6) motivates the small specialization below.

For efficient and distributed optimization, the key issue is whether changing curvature improves progress at the same oracle budget. The following exact calculation compares a matched pair, derives a continuous family between them, and separates an asymptotic tie from finite-budget behavior.

## One level of regularization

Let $$f(x)=x^\top Hx/2$$ with a positive definite symmetric matrix $$H$$. Define one regularized potential by

$$
\phi(x)=f(x)-\alpha\|\nabla f(x)\|_2^2
=\frac12x^\top Cx,
\qquad C=H-2\alpha H^2.
$$

Choose $$\alpha=1/20$$. An eigenvalue $$\lambda$$ of $$H$$ becomes

$$
T(\lambda)=\lambda-\frac{\lambda^2}{10}.
$$

On the interval $$[1,9]$$ this map is positive. It sends both endpoints to $$9/10$$, while its maximum is $$T(5)=5/2$$. Equalizing the endpoints does not equalize every direction between them.

There is an exact two-call implementation on this quadratic. Write $$g(x)=Hx$$, take any $$\epsilon>0$$, and compute

$$
v(x)=g(x)-\frac{1}{10\epsilon}
\left[g(x+\epsilon g(x))-g(x)\right].
$$

Since $$g(x+\epsilon g(x))-g(x)=\epsilon H^2x$$, this gives $$v(x)=Cx=\nabla\phi(x)$$ exactly in real arithmetic. It needs a gradient at $$x$$ and another at $$x+\epsilon g(x)$$; the second query depends on the first. This exactness uses the linear gradient of a quadratic. It does not remove cancellation or rounding error from a floating-point implementation.

## Two spectra with the same condition number

Consider

$$
H_A=\operatorname{diag}(1,9,9),
\qquad
H_B=\operatorname{diag}(1,5,9).
$$

Both problems have dimension three, minimizer zero, and condition number nine. Ordinary Heavy-Ball, with the standard endpoint tuning $$\eta=1/4$$ and $$\beta=1/4$$, has state spectral radius $$1/2$$ on both. It uses one original gradient per update.

The regularized matrices are

$$
C_A=\frac9{10}I_3,
\qquad
C_B=\operatorname{diag}\!\left(\frac9{10},\frac52,\frac9{10}\right).
$$

For A, choose zero momentum and $$\eta=10/9$$. Then

$$
x_1=x_0-\frac{10}{9}C_Ax_0=0.
$$

One transformed update solves this quadratic from any starting point, using two original gradient calls. The tuning uses the actual transformed spectrum. If one instead tuned A using only the interval envelope $$[9/10,5/2]$$, this one-step conclusion would not follow.

For B, retune Heavy-Ball to the actual transformed endpoints:

$$
x_{t+1}=x_t-\frac58C_Bx_t+\frac1{16}(x_t-x_{t-1}).
$$

In a direction of transformed curvature $$h$$, the characteristic polynomial is

$$
r^2-\left(\frac{17}{16}-\frac58h\right)r+\frac1{16}=0.
$$

At $$h=9/10$$ it is $$(r-1/4)^2$$; at $$h=5/2$$ it is $$(r+1/4)^2$$. Thus the state spectral radius is $$1/4$$ per transformed update. Counting its two oracle calls gives

$$
\rho_{\mathrm{call}}=\left(\frac14\right)^{1/2}=\frac12.
$$

This matches the baseline's asymptotic factor per original gradient. It does not imply identical finite trajectories.

## The polynomial transient is visible

Initialize B with $$x_{-1}=x_0=(1,1,1)^\top$$. Solving the repeated-root recurrences gives

$$
x_t=4^{-t}
\begin{pmatrix}
1+3t/4\\
(-1)^t(1+5t/4)\\
1+3t/4
\end{pmatrix}.
$$

In particular,

$$
x_1=\frac1{16}(7,-9,7)^\top,
\qquad
x_2=\frac1{32}(5,7,5)^\top.
$$

The linear factors in $$t$$ disappear when taking asymptotic roots:

$$
\lim_{t\to\infty}\|x_t\|_2^{1/t}=\frac14,
\qquad
\lim_{t\to\infty}\|x_t\|_2^{1/(2t)}=\frac12.
$$

A spectral radius of one quarter is not a claim that each Euclidean error contracts by one quarter. For example, $$\|x_1\|_2/\|x_0\|_2=\sqrt{179/768}\approx0.482776$$, already larger than one quarter.

There can still be a finite-budget advantage. At two original gradient calls, the transformed method has reached $$x_1$$ above, with original loss

$$
f_B(x_1)=\frac{895}{512}\approx1.748047.
$$

The baseline, with the same initial pair, has taken two ordinary updates and reached $$(1/2,-1/4,1)^\top$$, whose loss is $$153/32=4.78125$$. The per-call asymptotic factors tie, while these particular finite-budget losses differ substantially. This comparison fixes the stated parameters and initialization; it does not establish a best possible two-query method.

## An entire family between the cases

Replace the middle eigenvalue by $$s\in[1,9]$$:

$$
H(s)=\operatorname{diag}(1,s,9).
$$

Every member still has original condition number nine. After the same regularization, its minimum curvature is $$9/10$$ and its maximum is $$s(10-s)/10$$, because

$$
T(s)-\frac9{10}=\frac{(s-1)(9-s)}{10}\geq0.
$$

Using Heavy-Ball's endpoint tuning on the transformed matrix gives the per-call asymptotic factor

$$
q(s)=\sqrt{\frac{\sqrt{s(10-s)}-3}{\sqrt{s(10-s)}+3}}.
$$

It is zero at $$s=1$$ or $$s=9$$ and reaches one half at $$s=5$$. The symmetry $$q(s)=q(10-s)$$ comes directly from the spectral fold. As another exact check, $$q(2)=1/\sqrt7\approx0.377964$$. The original condition number remains unchanged across this family; the interior spectrum determines the gain from this particular transformation.

## Why the assumptions matter

The one-step solution for A is a degree-two polynomial in $$H_A$$:

$$
I-\frac{10}{9}H_A+\frac19H_A^2
=(I-H_A)(I-H_A/9)=0.
$$

Two ordinary gradient steps with learning rates one and one ninth have the same polynomial. Finite termination here is not unique to negative gradient norm regularization. Moreover, using A's aggressive transformed step on B would multiply its middle coordinate by $$-16/9$$. Knowing only that the original endpoints are one and nine is insufficient to justify A's tuning for every problem with those endpoints.

Nor is subtracting a gradient norm globally harmless. For the smooth, strongly convex scalar function $$f(x)=x^2/2+x^4/4$$, the same $$\alpha=1/20$$ gives

$$
\phi(x)=\frac9{20}x^2+\frac3{20}x^4-\frac1{20}x^6.
$$

It retains a positive Hessian $$\phi''(0)=9/10$$ at the minimizer, yet tends to minus infinity as the magnitude of $$x$$ grows. This directly separates local curvature preservation from global well-behavedness of the modified potential.

My research judgment is that a useful implementation should estimate the transformed spectral range and charge for that estimation, parameter search, and extra gradient calls. For a distributed solver, two sequential oracle queries may also mean two communication rounds. A benchmark should therefore compare original loss and distance at matched oracle and communication budgets, alongside asymptotic rates. Spectral improvement is a mechanism worth exploiting; a practical acceleration claim needs those costs and transients too.

## The fold in four panels

![{{ page.comic_alt }}]({{ page.comic | relative_url }})

The first panel fixes the common original condition number. The second folds the spectrum and counts the dependent gradient calls. The third uses A's actual transformed curvature to terminate. The fourth retains B's middle direction and converts its per-update factor into a per-call factor. All finite-termination statements use exact quadratic arithmetic and the specified tuning.

The comic was created with AI.
