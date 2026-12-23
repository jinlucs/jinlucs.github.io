---
layout: post
title: "Six Is Too Large for the Newton Bound"
subtitle: "A reachable outside state turns a valid linear upper bound into a false quadratic certificate."
date: 2026-12-23 09:00:00 -0500
permalink: /reading/2026-12-23-six-too-large-newton-bound/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.36679v1"
paper_date: "2026-12-22"
comic: "/assets/img/reading/2026-12-23-six-too-large-newton-bound.png"
comic_alt: "Four panels reach an unconstrained Newton state of five, show a raw quadratic upper bound of zero failing against log three, normalize the gradient from one to one third, and obtain the valid upper bound four thirds."
description: "An exact two-round exp-concave example makes a naive quadratic upper bound fail, then repairs it by normalizing the gradient while keeping the same state and prediction."
comments: false
social-share: false
author: "Research reading notes"
---

A larger upper bound on a linear term need not remain an upper bound after a quadratic transformation. In the example below, replacing two by six turns a valid loss certificate into zero, even though the actual loss difference is positive. Dividing the gradient by three repairs the certificate.

[Online Newton Step without Mahalanobis Projections](https://arxiv.org/abs/2612.36679v1), by Haomin Bai, Yihan Zhang and Lijun Zhang, separates an unconstrained Newton state from its projected prediction. Its normalized gradient preserves the quadratic inequality needed for logarithmic regret. The exact two-round construction below explains that mechanism.

![Four-panel mathematical comic showing a reachable outside state, a failed quadratic substitution, gradient normalization and the repaired bound.](/assets/img/reading/2026-12-23-six-too-large-newton-bound.png)

## Two losses with simple curvature

Let the feasible decisions be $$K=[-1,1]$$, whose diameter is $$D=2$$. Use natural logarithms and the two losses

$$
f_1(x)=-\log(2+x),\qquad f_2(x)=-\log(2-x).
$$

Both are convex on $$K$$. They are also 1-exp-concave: $$e^{-f_1(x)}=2+x$$ and $$e^{-f_2(x)}=2-x$$ are positive affine functions there, hence concave. Their derivatives are

$$
f_1'(x)=-\frac1{2+x},\qquad f_2'(x)=\frac1{2-x}.
$$

Each derivative has magnitude at most $$G=1$$ on the interval. Thus $$\alpha=1$$ and $$GD=2$$ are valid constants for this construction.

The algorithm predicts $$x_t=\Pi_K(z_t)$$, where the Euclidean projection $$\Pi_K$$ clips a scalar to the interval. Its state update uses a corrected and normalized gradient $$h_t$$:

$$
A_t=A_{t-1}+\beta h_t^2,\qquad
z_{t+1}=z_t-A_t^{-1}h_t.
$$

Here $$A_t$$ is a positive scalar metric in our one-dimensional example. [Algorithm 1 and Equations (3), (7)](https://arxiv.org/html/2612.36679v1#S3).

## The outside state is reachable

Choose

$$
z_1=1,\qquad A_0=\lambda=\frac5{108},\qquad\beta=\frac13.
$$

The first prediction is $$x_1=1$$. The first loss gives $$g_1=f_1'(1)=-1/3$$. Since the state is feasible, the gradient correction and normalization leave it unchanged: $$h_1=-1/3$$. Consequently,

$$
A_1=\frac5{108}+\frac13\left(\frac19\right)=\frac1{12},
\qquad z_2=1-12\left(-\frac13\right)=5.
$$

The optimization state is now 5, while the second prediction remains $$x_2=\Pi_K(5)=1$$. These are different objects. The second loss is evaluated at the feasible prediction, never at the outside state: $$f_2(5)$$ is not even defined as a real logarithmic loss.

Switch to $$f_2$$. At $$x_2=1$$ its gradient is $$g=1$$. The projection's outward unit direction is $$v=1$$. The correction $$w=g+\max\{0,-gv\}v$$ therefore gives $$w=1$$. With positive gradient in this direction, correction alone does nothing.

## Why six breaks the quadratic substitution

Take the comparator $$u=-1$$. The actual second-round loss difference is

$$
\Delta=f_2(1)-f_2(-1)=\log3>0.
$$

At the prediction, the linear term is $$a=g(x_2-u)=2$$. At the unconstrained state, the corrected linear term becomes $$w(z_2-u)=6$$. Six is a valid, looser upper bound on this loss difference.

But the quadratic expression associated with $$\beta=1/3$$ is

$$
Q(b)=b-\frac{b^2}{6}.
$$

At the original value, $$Q(2)=4/3>\log3$$. Substituting the larger value gives

$$
Q(6)=6-\frac{36}{6}=0<\Delta.
$$

The linear comparison $$2\leq6$$ is true, but $$Q(2)\leq Q(6)$$ is false. Indeed, $$Q'(b)=1-b/3$$, so the function decreases beyond 3. This calculation invalidates the naive substitution into a quadratic upper bound. It does not contradict the normalized algorithm's regret guarantee.

## Normalize one gradient for every comparator

The paper uses the comparator-independent excess $$s=w(z-x)$$ and normalizes by $$1+s/(GD)$$. [Equation (7) and Appendix A.1](https://arxiv.org/html/2612.36679v1#A1.SS1).

For our second round,

$$
s=1(5-1)=4,\qquad h=\frac1{1+4/2}=\frac13.
$$

At $$u=-1$$ the normalized linear term is $$b=h(z_2-u)=2$$, so the quadratic bound returns to $$Q(2)=4/3$$. The same gradient must work for all comparators, however; fitting just one endpoint would be insufficient.

For any $$u\in[-1,1]$$, set $$a=1-u\in[0,2]$$. Then

$$
b=h(5-u)=\frac{a+4}{3}=\frac13a+\frac23\cdot2,
\qquad a\leq b\leq2.
$$

Thus the normalized value is a convex combination of the original linear term and its common ceiling. It stays above the original term without exceeding the ceiling. The exact loss difference is $$\log(2-u)=\log(1+a)$$, so monotonicity of the logarithm gives

$$
f_2(1)-f_2(u)=\log(1+a)\leq\log(1+b)\leq Q(b).
$$

For completeness, the final inequality has a direct certificate with our chosen constants. For any $$-1<b\leq2$$,

$$
b-\log(1+b)
=b^2\int_0^1\frac{r}{1+br}\,dr
\geq b^2\int_0^1\frac r3\,dr
=\frac{b^2}{6}.
$$

The denominator is positive and at most 3 throughout the integral. This proves the required quadratic inequality over the full admissible interval, including negative values, and verifies that $$\beta=1/3$$ is valid rather than an arbitrary convenient coefficient.

## A smaller gradient can make a larger Newton move

The normalization is designed to control an inner product, not to guarantee a smaller parameter step. Our reachable state gives an exact illustration.

Using the normalized second gradient,

$$
A_2=\frac1{12}+\frac13\left(\frac19\right)=\frac{13}{108},
\qquad A_2^{-1}h=\frac{36}{13},\qquad z_3=\frac{29}{13}.
$$

If we instead made the naive update with the unnormalized $$w=1$$ from that same state and metric, we would get

$$
A_2^{\mathrm{raw}}=\frac1{12}+\frac13=\frac5{12},
\qquad (A_2^{\mathrm{raw}})^{-1}w=\frac{12}{5},\qquad
z_3^{\mathrm{raw}}=\frac{13}{5}.
$$

Although $$h=1/3<1$$, the normalized move $$36/13$$ exceeds the raw move $$12/5$$ by $$24/65$$. Both next predictions still clip to 1. Comparing gradient norms, state movements and feasible predictions answers three different questions.

There is also a useful family behind the single state 5. Keep the same second loss and let any state $$z=L\geq1$$ project to 1. Then

$$
h=\frac2{L+1},\qquad b=\frac{2(L-u)}{L+1}.
$$

At $$u=-1$$ this value is exactly 2 for every $$L$$, even though $$h\to0$$ as $$L\to\infty$$. The normalized certificate does not disappear when the gradient becomes small: its product with the larger comparator distance stays controlled.

## What this suggests for efficient optimization

Under bounded gradients and exp-concavity on a compact convex set, the paper obtains $$O(d\log T)$$ regret using one Euclidean projection and $$O(d^2)$$ additional work per round. The projection cost itself remains part of the total. [Section 3.3 and Appendix A.2](https://arxiv.org/html/2612.36679v1#S3.SS3).

My first diagnostic would track the excess $$s$$ and normalized inner products, alongside gradient norms and movements. A state far outside the feasible set is not itself a prediction violation. In our example, both predictions are feasible, but an argument that mixes the state and prediction produces a false certificate.

My second diagnostic would check whether the normalization and metric update are implemented together. Scaling the gradient changes both the numerator of a Newton move and its accumulated metric; the exact fractions above show why reading the scaling as a smaller learning rate is unreliable.

This one-dimensional example isolates the algebra. On an interval, a positive scalar Mahalanobis metric and the Euclidean metric give the same projection, so it cannot demonstrate a projection runtime advantage. That claim needs a higher-dimensional problem with a genuinely costly metric projection. I would also measure the Euclidean projection separately: a complicated feasible set may leave it as the dominant cost.

The next research question I would prioritize is the effect of approximate projections or stale gradient bounds on the sandwich inequality. The proof's cancellation needs a valid loss upper bound; a small geometric error is not automatically a small error in that certificate. The useful target is to quantify this loss-bound error and its accumulated cost before claiming that a faster approximate implementation retains the same regret rate.

### Source

Haomin Bai, Yihan Zhang and Lijun Zhang, [Online Newton Step without Mahalanobis Projections, arXiv:2612.36679v1](https://arxiv.org/abs/2612.36679v1), submitted December 22, 2026. [Full text](https://arxiv.org/html/2612.36679v1) · [PDF](https://arxiv.org/pdf/2612.36679v1).

The comic was created with AI.
