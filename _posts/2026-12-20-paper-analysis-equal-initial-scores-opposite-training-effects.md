---
layout: post
title: "Equal Initial Scores, Opposite Training Effects"
subtitle: "Equal displacement lengths can conceal a normal false alarm and a missed anomaly"
date: 2026-12-20 09:00:00 -0500
permalink: /reading/2026-12-20-equal-initial-scores-opposite-training-effects/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.29385v1"
paper_date: "2026-12-17"
comic: "/assets/img/reading/2026-12-20-equal-initial-scores-opposite-training-effects.png"
comic_alt: "Two held-out inputs start with residual three fifths and score nine twenty-fifths. Two training steps move the normal residual right by nine twentieths and the anomaly residual left by nine twentieths. Their final scores are 441/400 and 9/400 against threshold one quarter: a false alarm and a missed anomaly."
description: "An exact linear one-class detector gives equal initial scores and equal movement lengths, yet opposite score changes. Signed gradient coupling explains the result and yields a sharp angle condition."
comments: false
social-share: false
author: "Research reading notes"
---

Training a one-class detector brings its training normals toward a center. What happens to an unseen input depends on how that update reaches it. Two inputs can start at the same representation and move by the same distance, yet end on opposite sides of the detection boundary.

In [Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint](https://arxiv.org/abs/2612.29385v1), Puyu Wang and coauthors describe unseen representations using initial gradient coupling and accumulated training residuals. They separate training contraction from detection, and provide both magnitude-only and direction-aware sufficient conditions. The paper already studies matched initial distances; the calculation below is an exact linear illustration of the distinction. See [Sections 3.1–3.3](https://arxiv.org/html/2612.29385v1#S3.SS1).

## A one-class problem with three unit inputs

Use a scalar representation $$\phi_w(x)=w^\top x$$, a fixed nonzero center $$c=1$$, and no weight decay. Let

$$
x_0=(1,0),\qquad
x_N=(3/5,4/5),\qquad
x_A=(-3/5,4/5).
$$

All three inputs have Euclidean norm one. Treat $$x_0$$ and $$x_N$$ as normal, and $$x_A$$ as anomalous. For example, the normal population can be uniform on the first two inputs, with the observed one-sample training set containing only $$x_0$$. Neither held-out input participates in training.

Define the residual and anomaly score by

$$
r_w(x)=\phi_w(x)-1,\qquad s_w(x)=r_w(x)^2.
$$

The detector flags an input when $$s_w(x)>\tau$$. Choose $$\tau=1/4$$, so acceptance means $$\vert r_w(x)\vert\le1/2$$.

Initialize $$w_0=(0,2)$$. Both held-out inputs have representation $$8/5$$, residual $$3/5$$ and score $$9/25$$. Thus both initially lie outside the acceptance region. The normal input is already a false alarm; training will increase its score further.

## Solve the training trajectory exactly

The training objective is

$$
L(w)=\frac12(w^\top x_0-1)^2=\frac12(a-1)^2,
\qquad w=(a,b).
$$

Gradient descent with step size $$\eta=1/2$$ changes only the first coordinate. Writing the full iterate as $$w_t$$ gives

$$
w_{t+1}=w_t-\frac12(w_t^\top x_0-1)x_0,
\qquad
w_t=(1-2^{-t},2).
$$

The training residual is $$-2^{-t}$$, and the training loss is $$L(w_t)=2^{-2t}/2$$. After two steps,

$$
w_2=(3/4,2),\qquad
r_{w_2}(x_0)=-1/4,\qquad
s_{w_2}(x_0)=1/16.
$$

The loss falls from $$1/2$$ to $$1/32$$, and the training normal is accepted. Nevertheless, the two held-out residuals become

$$
r_{w_2}(x_N)=\frac35\frac34+\frac45(2)-1
=\frac{21}{20},
$$

$$
r_{w_2}(x_A)=-\frac35\frac34+\frac45(2)-1
=\frac3{20}.
$$

Consequently,

$$
s_{w_2}(x_N)=\frac{441}{400}>\frac14,
\qquad
s_{w_2}(x_A)=\frac9{400}<\frac14.
$$

The normal remains a false alarm, and the anomaly becomes a missed detection. Fitting the observed normal has improved without improving these held-out decisions.

![Equal initial residuals of three fifths receive opposite shifts of nine twentieths, ending at 21/20 for the normal and 3/20 for the anomaly. Their squared scores give a false alarm and a missed anomaly.](/assets/img/reading/2026-12-20-equal-initial-scores-opposite-training-effects.png)

The comic follows initialization, training, the two signed displacements, and the resulting decisions. All positions are residuals relative to the nonzero representation center $$c=1$$.

## The missing information is the sign of coupling

For this linear model, the parameter Jacobian is $$J(x)=x^\top$$, so the gradient coupling is exactly

$$
K(x,x_0)=J(x)J(x_0)^\top=x^\top x_0.
$$

The normal and anomaly have couplings $$+3/5$$ and $$-3/5$$. Their magnitudes agree. The parameter displacement after two steps is $$w_2-w_0=(3/4,0)$$; therefore their representation displacements are

$$
u_N=+9/20,\qquad u_A=-9/20.
$$

Both start on the positive side of the center. The positive displacement pushes the normal farther away, whereas the negative displacement pulls the anomaly inward. The identity $$r_{w_t}(x)=r_{w_0}(x)+x^\top(w_t-w_0)$$ is exact: the Jacobian is constant and there is no linearization remainder.

In particular, the training kernel is the positive scalar $$K(x_0,x_0)=1$$. Its nondegeneracy does not determine the signs of the held-out cross-couplings or their semantic labels.

This calculation uses a hand-chosen linear initialization and a stable step for this quadratic. It does not invoke the paper's Gaussian deep-ReLU kernel or its conservative finite-width step-size conditions.

## Equal magnitudes permit both extreme outcomes

Let an initial residual vector have norm $$a$$ and a displacement have norm $$b$$. If their angle is $$\theta$$, then

$$
\lVert r+u\rVert^2=a^2+b^2+2ab\cos\theta.
$$

For fixed lengths, the smallest and largest possible final distances are $$\vert a-b\vert$$ and $$a+b$$. Opposite and parallel directions attain these extremes. Our scalar example realizes both:

$$
a=3/5,\qquad b=9/20,\qquad
a-b=3/20,\qquad a+b=21/20.
$$

A bound that retains only the initial distance and movement length assigns the same lower bound $$3/20$$ to both inputs. It cannot certify that either is outside a radius of $$1/2$$. Retaining direction gives $$21/20$$ for the normal and $$3/20$$ for the anomaly, recovering their actual decisions.

For $$a,b>0$$, acceptance is equivalent to

$$
\cos\theta\le\frac{\tau-a^2-b^2}{2ab}.
$$

With the chosen lengths and threshold, the right side is $$-125/216$$. The anomaly has cosine $$-1$$ and is accepted; the normal has cosine $$+1$$ and is flagged. This is a sharp angle condition for this geometry, rather than a statement about displacement magnitude alone.

The same point underlies the paper's [Corollary 1](https://arxiv.org/html/2612.29385v1#S3.SS3): retaining displacement direction sharpens the magnitude-only certificate. Such a certificate establishes a high score, not that an input's semantic label is anomalous.

## The errors survive a perfect training fit

The entire held-out trajectory is available in closed form:

$$
r_{w_t}(x_N)=\frac35(2-2^{-t}),
\qquad
r_{w_t}(x_A)=\frac35\,2^{-t}.
$$

As training continues, the normal's score approaches $$36/25$$, the anomaly's score approaches zero, and the training score also approaches zero. A longer run strengthens the incorrect ordering in this constructed problem.

The two-step result is not tied to a single threshold. Every

$$
\frac1{16}\le\tau<\frac9{25}
$$

accepts the training normal after two steps, flags the held-out normal, and misses the anomaly, while both held-out inputs were initially flagged. This interval includes $$\tau=1/4$$.

There is also a finite perturbation margin at the chosen threshold. A scalar representation error of magnitude less than $$7/20$$ keeps the anomaly accepted, and one of magnitude less than $$11/20$$ keeps the normal flagged. These margins concern this fixed example; they are not a finite-width neural-network guarantee.

## What transfers to a deep detector

The paper's [Appendix B](https://arxiv.org/html/2612.29385v1#A2) controls local Jacobian drift and linearization error, with step-size and regularization restrictions keeping the trajectory local. Its remainder also includes weight decay. Training contraction additionally needs a positive training kernel; substantial feature learning can invalidate the fixed-coupling description. See [Sections 6–7](https://arxiv.org/html/2612.29385v1#S6).

For trustworthy learning, I would evaluate class-conditional **signed alignment between residual and transferred update**, together with initial distance and movement length. Matching only the latter two quantities cannot distinguish the extremes above. On a real dataset, this should be measured on held-out normals as well as anomalies, with the trajectory approximation checked over the intended training horizon.

My research priority would be to identify when initialization and normal-data coverage make that alignment favorable. Lower training loss and a well-conditioned training kernel describe the observed fit. A useful generalization result must also connect the training-to-test coupling geometry to the normal population and the anomaly population. The example isolates why that extra connection is necessary.

The comic was created with AI.
