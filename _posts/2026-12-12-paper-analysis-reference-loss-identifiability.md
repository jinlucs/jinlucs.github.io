---
layout: post
title: "What a Reference Loss Cannot Identify"
subtitle: "An exact risk certificate can preserve uncertainty about the direction of a better decision"
description: "Four calibration costs produce a valid fifteen-over-sixteen coverage guarantee. An exact quadratic calculation then separates the robust risk bound from the best decision, and an oracle reference-cost distribution still cannot recover a missing sign."
date: 2026-12-12 09:00:00 -0500
permalink: /reading/2026-12-12-reference-loss-identifiability/
categories: [paper-analysis]
tags: [distributionally-robust-optimization, statistical-learning, calibration]
mathjax: true
source_url: https://arxiv.org/html/2612.17093v1
paper_date: "2026-12-10"
comic: /assets/img/reading/2026-12-12-reference-loss-identifiability.png
comic_alt: "Four panels show opposite data values with equal reference loss, a four-sample calibration with fifteen-over-sixteen coverage, the exact robust quadratic bound minimized at zero, and a missing sign that remains hidden even with an oracle reference-cost distribution."
author: "Research reading notes"
comments: false
social-share: false
---

A scalar loss can be enough to certify risk while leaving the direction of an improved decision unresolved. The difference matters when loss summaries stand in for richer observations, including evaluations collected across clients.

Schuurmans and Patrinos's [*Cost-Aware Distributionally Robust Optimization*](https://arxiv.org/abs/2612.17093v1), first public December 10, calibrates ambiguity through a reference loss's cumulative distribution function. [Lemma 1](https://arxiv.org/html/2612.17093v1#Thmtheorem1) handles order statistics, and [Proposition 4](https://arxiv.org/html/2612.17093v1#Thmtheorem4) reduces worst-case expectations to weighted maxima over nested reference-loss sublevel sets. The original example below examines what that certificate can identify.

![Four-panel comic: opposite signs produce the same squared reference loss. Four independent calibration costs set a one-half probability constraint with fifteen-over-sixteen coverage. The resulting robust objective is theta squared plus three times absolute theta plus five halves. Even knowing the reference-cost distribution exactly leaves zero as the robust choice, although the positive world is optimized at one.](/assets/img/reading/2026-12-12-reference-loss-identifiability.png)

*Calibration controls the probability of a valid bound; the geometry of the reference loss controls which alternatives remain possible.*

### A reference that forgets a sign

Let the uncertainty and decision spaces be $$\Xi=[-2,2]$$ and $$\Theta=\mathbb R$$. Use squared loss

$$
\ell(\theta,\xi)=(\theta-\xi)^2,
\qquad \bar\theta=0,
\qquad Z=\ell(0,\xi)=\xi^2\in[0,4].
$$

Fix the reference before calibration. A world concentrated at $$\xi=1$$ and a world concentrated at $$\xi=-1$$ both produce $$Z=1$$ with certainty. Their optimal decisions are opposite. The raw observations distinguish the worlds; their reference costs do not.

Suppose four independent calibration observations yield

$$
Z_1=Z_2=Z_3=Z_4=1,
\qquad t=\max_i Z_i=1.
$$

The known upper bound four comes from the support, rather than from the largest observed loss.

### A four-sample calibration with a sharp coverage bound

Let $$F$$ be the population CDF of $$Z$$. Before seeing the observations, choose a probability requirement $$q=1/2$$ at the sample maximum. To check its coverage, construct independent uniform variables $$U_i\in(0,1)$$ and write $$Z_i=F^{-1}(U_i)$$. Monotonicity and the generalized inverse imply

$$
F(t)\geq\max_i U_i.
$$

Consequently,

$$
\Pr\{F(t)\geq1/2\}
\geq1-\Pr\{U_1<1/2,\ldots,U_4<1/2\}
=1-\frac1{16}=\frac{15}{16}.
$$

This is a distribution-free lower bound; atoms can make coverage larger. In either concentrated world above, the coverage event holds with probability one. The number $$15/16$$ describes repeated calibration samples, rather than a posterior probability assigned to the particular observed world.

For the observed threshold $$t=1$$, put half the bounding distribution's mass at one and half at the known upper bound four. The resulting ambiguity set is exactly

$$
\mathcal A
=\left\{P\text{ on }[-2,2]:
P([-1,1])\geq\frac12\right\}.
$$

The outer interval has probability one. The inner interval must contain at least half the probability; this is a constraint on a distribution, not a claim that half the observed data lie outside the inner interval.

### Solve the robust problem directly

Define $$R(\theta)=\sup_{P\in\mathcal A}\mathbb E_P[(\theta-\xi)^2]$$. The two relevant interval maxima are

$$
a(\theta)=(\lvert\theta\rvert+1)^2,
\qquad b(\theta)=(\lvert\theta\rvert+2)^2.
$$

Pointwise on the support, the loss is at most $$a$$ in the inner interval and at most $$b$$ everywhere. Therefore,

$$
\mathbb E_P[\ell(\theta,\xi)]
\leq b-(b-a)P([-1,1])
\leq\frac{a+b}{2}.
$$

This bound is attained. For $$\theta\geq0$$, place probability one half at each of $$-1$$ and $$-2$$. For $$\theta<0$$, use $$1$$ and $$2$$. These laws satisfy the inner probability constraint and attain both interval maxima. Hence

$$
R(\theta)
=\frac12(\lvert\theta\rvert+1)^2
+\frac12(\lvert\theta\rvert+2)^2
=\theta^2+3\lvert\theta\rvert+\frac52.
$$

The unique robust minimizer is $$\theta^{\rm rob}=0$$, with certificate $$R(0)=5/2$$. At $$\theta=1$$, the certificate is $$R(1)=13/2$$.

Now take the actual population to be concentrated at $$\xi=1$$. Its risk is simply

$$
V(\theta)=(\theta-1)^2,
\qquad V(0)=1,
\qquad V(1)=0.
$$

The certificate is valid, yet the robust decision has excess population risk one. There is no contradiction: a guaranteed upper bound and identification of the population optimizer are different properties.

### Give the calibration an oracle

The finite-sample tail weight is only part of the gap. Suppose the reference-cost CDF is now known exactly. In the positive world, it is the CDF of the constant one. Requiring a candidate reference-cost CDF to lie above it forces only

$$
P([-1,1])=1.
$$

The robust objective becomes

$$
R_{\rm oracle}(\theta)
=\sup_{\xi\in[-1,1]}(\theta-\xi)^2
=(\lvert\theta\rvert+1)^2.
$$

Its unique minimizer remains zero. The certificate improves from $$5/2$$ to one, while the population excess risk stays one. Even requiring equality of the reference-cost laws would leave both endpoints $$-1$$ and $$1$$ possible, with the same minimax decision.

This is a limitation of this fixed reference and the information retained by its loss. It does not say that a reference fitted from richer data cannot improve, or that cost-aware optimization never changes a reference decision.

### What I would measure before collecting more loss summaries

My research judgment is to examine the sets of observations that a reference loss cannot distinguish. If candidates behave very differently on those sets, additional samples of that same scalar loss can tighten a certificate without identifying a better decision. In federated evaluation, this suggests measuring directional ambiguity alongside the width of a reported risk bound.

Changing the reference can change this geometry. For this toy, two losses obey

$$
\ell(1,\xi)-\ell(0,\xi)=1-2\xi.
$$

Their paired values recover the missing sign and indeed the whole scalar observation. Separate marginal CDF constraints generally retain less information than paired measurements, so this identity alone does not justify a general multi-reference procedure.

Calibration also needs to survive reference selection. With references fixed before an independent calibration sample, failure budgets $$\beta_j$$ satisfying $$\sum_j\beta_j\leq\beta$$ give simultaneous coverage at least $$1-\beta$$ by the union bound. The coverage events need not be independent. Selecting references after inspecting the same calibration costs requires a new argument.

The useful comparison is thus threefold: certificate coverage, certificate tightness, and population decision quality. The exact calculations above separate all three without relying on a high-dimensional model or an optimization approximation.

**Source:** Schuurmans and Patrinos, [arXiv:2612.17093v1](https://arxiv.org/abs/2612.17093v1), Sections 3–4 and their proofs. The four-sample construction, quadratic example and oracle comparison above are developed here.

The comic was created with AI.
