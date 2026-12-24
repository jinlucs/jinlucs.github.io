---
layout: post
title: "Same Evidence, Different Best Query"
subtitle: "Changing the feasible allocations reverses which observation is worth acquiring."
date: 2026-12-24 09:00:00 -0500
permalink: /reading/2026-12-24-same-evidence-different-best-query/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.39396v1"
paper_date: "2026-12-23"
comic: "/assets/img/reading/2026-12-24-same-evidence-different-best-query.png"
comic_alt: "Four panels define four candidates with two uncertain factors, compare two allocation rules that reverse the best query, and show that a positive smoothed evidence score can coexist with zero additional hard decision value."
description: "An exact four-world allocation example changes only the feasible pairs, reversing the preferred evidence query while keeping the prior, observations and costs fixed."
comments: false
social-share: false
author: "Research reading notes"
---

Which measurement should an optimizer request next? An observation can remove a great deal of uncertainty yet leave every relevant choice unchanged. More subtly, the same observation can become the best query when the feasible choices change.

[Marginal Optimization Value of Evidence for Constrained Allocation](https://arxiv.org/abs/2612.39396v1) scores evidence using utility covariance reduction weighted by allocation sensitivity. Its central geometry concerns differences between feasible allocations. The four-candidate construction below makes that geometry visible by changing only the constraints.

![Four-panel mathematical comic comparing evidence value under two allocation rules and distinguishing a smoothed score from exact decision value.](/assets/img/reading/2026-12-24-same-evidence-different-best-query.png)

## One prior and two possible observations

There are four candidates with utilities

$$
u=(5+A,\ 5+B,\ 5-B,\ 5),
\qquad A\in\{-3,3\},\quad B\in\{-1,1\}.
$$

The two signs are independent and fair, so the four worlds have equal probability. One unit-cost query reveals $$A$$ exactly; another reveals $$B$$ exactly. We initially have budget for one query. Every utility is positive, and the initial mean is $$\mu=(5,5,5,5)$$.

Let $$e_i$$ be the four coordinate vectors and $$w=e_2-e_3$$. The prior covariance and the two exact covariance reductions are

$$
C=9e_1e_1^\top+ww^\top,\qquad
\Delta C_A=9e_1e_1^\top,\quad\Delta C_B=ww^\top.
$$

Revealing $$A$$ leaves only the uncertainty in $$B$$, and conversely. Their total variance reductions, measured by the trace, are

$$
\operatorname{tr}(\Delta C_A)=9,\qquad
\operatorname{tr}(\Delta C_B)=2.
$$

A trace-only rule therefore prefers $$A$$. These matrices, costs and observations will stay fixed in both allocation problems below. We compare two separate problems; each keeps its constraints fixed throughout its query episode.

For a feasible family $$\mathcal F$$, define the optimized mean utility $$V_0(\mu)=\max_{s\in\mathcal F}\mu^\top s$$. A query's hard decision value is its expected increase in this optimized value after observing its result. It is a gross utility gain, before deducting any query cost. The optimizer chooses a feasible pair using the conditional mean, not the unknown full utility vector.

## Rule I: candidate 1 is mandatory

Allow only the pairs $$\{1,2\}$$ and $$\{1,3\}$$. Equivalently, select two candidates, require candidate 1, and exclude candidate 4. Their utilities are

$$
U_{12}=10+A+B,\qquad U_{13}=10+A-B,
\qquad U_{12}-U_{13}=2B.
$$

Both pairs initially have expected utility 10. If we reveal $$A$$, both conditional means become $$10+A$$. Their maximum also equals $$10+A$$, whose expectation is 10. Thus

$$
\operatorname{VOI}_{\mathrm I}(A)=0.
$$

The query removes nine units of variance, but candidate 1 appears in every feasible pair. Its utility cannot settle which partner to select.

If we instead reveal $$B$$, choose pair 12 when $$B=1$$ and pair 13 when $$B=-1$$. The chosen conditional mean is $$10+\lvert B\rvert=11$$ in either case. Therefore

$$
\operatorname{VOI}_{\mathrm I}(B)=1.
$$

The smaller variance reduction is the more useful observation.

## Rule II: select one of two bundles

Now allow only pairs $$\{1,2\}$$ and $$\{3,4\}$$. These can be encoded by selecting two candidates subject to $$s_1=s_2$$ and $$s_3=s_4$$. The utilities become

$$
U_{12}=10+A+B,\qquad U_{34}=10-B,
\qquad U_{12}-U_{34}=A+2B.
$$

The initial optimized mean is again 10. Revealing $$A$$ gives conditional means $$10+A$$ and 10. When $$A=3$$, choose pair 12 with mean 13. When $$A=-3$$, choose pair 34 with mean 10. Consequently,

$$
\operatorname{VOI}_{\mathrm{II}}(A)=\frac{13+10}{2}-10=\frac32.
$$

Revealing $$B$$ gives conditional means $$10+B$$ and $$10-B$$. Their maximum is always 11, so

$$
\operatorname{VOI}_{\mathrm{II}}(B)=1.
$$

The best query has reversed from $$B$$ to $$A$$. No evidence became more accurate or cheaper. Candidate 1's utility became relevant because it is no longer shared by every feasible allocation.

## The sensitivity calculation sees the reversal

MOVE uses $$a_g=\operatorname{tr}(M_\tau\Delta C_g)/(2c_g)$$, where $$M_\tau$$ is the Hessian of the log-sum-exp value over feasible allocations. Its kernel consists of directions constant across those allocations. [Equations (2)–(7), Proposition 1](https://arxiv.org/html/2612.39396v1#S3.SS5).

For our calculations set temperature $$\tau=1$$ and query cost $$c_g=1$$. Each family contains two pairs with equal initial mean utility. Their Gibbs weights are therefore both $$1/2$$. If their indicator difference is $$d$$, direct calculation of the indicator covariance gives

$$
M=\frac14dd^\top,\qquad a_g=\frac18d^\top\Delta C_gd.
$$

Under Rule I, $$d_{\mathrm I}=e_2-e_3=w$$. Since $$d_{\mathrm I}^\top e_1=0$$ and $$d_{\mathrm I}^\top w=2$$,

$$
a_A^{\mathrm I}=0,\qquad a_B^{\mathrm I}=\frac{2^2}{8}=\frac12.
$$

Under Rule II, $$d_{\mathrm{II}}=e_1+e_2-e_3-e_4$$. Now $$d_{\mathrm{II}}^\top e_1=1$$ while $$d_{\mathrm{II}}^\top w=2$$, yielding

$$
a_A^{\mathrm{II}}=\frac98,\qquad a_B^{\mathrm{II}}=\frac12.
$$

The score rankings agree with the exact one-query values in this construction. The scores themselves are different quantities: $$9/8$$ is not the exact gain $$3/2$$. A factor whose covariance reduction vanishes on feasible contrasts receives zero MOVE weight; calling it a common factor is not sufficient.

## A positive score can still mean zero additional hard value

Consider an additional query after Rule II has already revealed $$A=3$$. The posterior-mean gap between pairs 12 and 34 is 3. Revealing $$B$$ would change the gap to

$$
3+2B\in\{1,5\}.
$$

Pair 12 wins in both worlds. Before revealing $$B$$ its conditional mean is 13. Afterward its mean is 14 or 12, averaging to the same 13. Hence the additional hard decision value is exactly zero.

The smoothed score remains positive. The current Gibbs weight on pair 12 is $$\rho=e^3/(1+e^3)$$, and the query's contrast variance is 4. Thus

$$
a_B=\frac12\rho(1-\rho)\cdot4
=\frac{2e^3}{(1+e^3)^2}\approx0.09035>0.
$$

Smoothing changes the weights on competing allocations even when the hard winner cannot change. This is not a contradiction of the paper's exact ranking result: that result requires Gaussian posterior-mean contrast updates, whereas ours are binary. Its more general value bounds retain smoothing and approximation errors. [Proposition 3, Theorem 1 and Appendix A](https://arxiv.org/html/2612.39396v1#A1).

The observation also clarifies query order. Under Rule II, querying $$A$$ first earns expected gain $$3/2$$ and leaves zero hard value for $$B$$. Querying $$B$$ first earns 1, then querying $$A$$ adds an expected $$1/2$$. The value of an observation depends on the information already available as well as the feasible family.

## What I would test next

My first diagnostic would hold the utility predictor and query outcomes fixed while changing the feasible family. Our reversal is caused entirely by decision geometry. A comparison that changes both the predictor and acquisition rule cannot identify that effect cleanly.

My second diagnostic would separate variance reduction, smoothed score, and realized or expected hard decision gain. This example gives nine units of variance reduction with zero initial value, and a positive later score with zero additional value. Reporting only one of these quantities can conceal the distinction.

For learned models, I would audit covariance changes against the observed variation in updated means along feasible contrasts. The paper's value bridge explicitly includes their mismatch, prediction error and virtual-integration error; an exact solver for predicted utilities does not remove those errors. [Section 3.6 and Appendix A.6](https://arxiv.org/html/2612.39396v1#A1.SS6).

Finally, I would evaluate whether a query is likely to cross a hard decision boundary when the available reveals are bounded. After $$A=3$$, our entire remaining gap support is positive, giving an exact certificate that the winner is settled. That certificate is stronger than a small smoothed score. Extending such support-aware stopping checks to larger feasible families seems useful when every additional observation has a real cost.

### Source

Hengguan Huang, Yixuan Zhang, Yang Song, Jingqi Sun and Samir Bhatt, [Marginal Optimization Value of Evidence for Constrained Allocation, arXiv:2612.39396v1](https://arxiv.org/abs/2612.39396v1), submitted December 23, 2026. [Full text](https://arxiv.org/html/2612.39396v1) · [PDF](https://arxiv.org/pdf/2612.39396v1).

The comic was created with AI.
