---
layout: post
title: "Equal Total Variation, Unequal Decisions"
subtitle: "A four-state compression preserves one testing score while losing useful likelihood information"
description: "A finite example separates zero total-variation loss from statistical sufficiency: Pearson divergence detects the missing information, and changing the prior exposes a higher Bayes error."
date: 2026-12-07 09:00:00 -0500
author: "Research reading notes"
categories: [paper-analysis]
tags: [information-theory, representation-learning, statistical-decision-theory]
permalink: /reading/2026-12-07-zero-tv-gap-lost-decisions/
mathjax: true
source_url: https://arxiv.org/html/2612.07726v1
paper_date: "2026-12-04"
comic: /assets/img/reading/2026-12-07-zero-tv-gap-lost-decisions.png
comic_alt: "Four panels show four states merged into two bins, unchanged total variation and equal-prior Bayes error, a positive Pearson chi-square gap, and a changed prior that raises Bayes error by one eightieth."
comments: false
social-share: false
---

A representation can preserve a familiar measure of class separation and still discard information needed for a different decision. The subtlety is in the equality case: a zero data-processing gap depends on which divergence we measure.

Raphael Sayer and Robert C. Williamson's [*The Data Processing Inequality for Divergences and its Gap*](https://arxiv.org/abs/2612.07726v1), first posted December 4, studies divergence loss through a Markov kernel. [Theorem 23](https://arxiv.org/html/2612.07726v1#Thmtheorem23) expresses the gap as an expected generalized Bregman loss between input and output likelihood ratios; [Theorem 21](https://arxiv.org/html/2612.07726v1#Thmtheorem21) supplies the conditional-prediction interpretation. Its treatment includes nondifferentiable generators. The paper's general measure-theoretic result imposes positivity and integrability conditions. The finite, strictly positive construction below makes the mechanism explicit without boundary or infinite-divergence issues.

![Four-panel comic: merging four states into two preserves total variation at one fifth and equal-prior Bayes error at two fifths, but lowers Pearson chi-square divergence from one sixth to four twenty-fifths; with prior five eighths, Bayes error rises from twenty-nine eightieths to thirty eightieths.](/assets/img/reading/2026-12-07-zero-tv-gap-lost-decisions.png)

*One unchanged score does not certify that a compressed representation supports every decision.*

### A compression that passes the total-variation check

Consider two hypotheses, with class-conditional probability vectors on four observable states:

$$
p=\frac1{10}(4,3,2,1),\qquad q=\frac1{10}(3,2,3,2).
$$

A deterministic channel $$K$$ reports only whether the observed state belongs to $$A=\{1,2\}$$ or $$B=\{3,4\}$$. Its output distributions are

$$
pK=\frac1{10}(7,3),\qquad qK=\frac1{10}(5,5).
$$

Use the half-L1 convention for total variation:

$$
\operatorname{TV}(p,q)=\frac12\sum_i\lvert p_i-q_i\rvert.
$$

The four raw differences are $$\frac1{10}(1,1,-1,-1)$$. Consequently,

$$
\operatorname{TV}(p,q)=\frac15
=\operatorname{TV}(pK,qK).
$$

Why does merging lose nothing according to this score? Within each bin, the differences have the same sign. Adding them creates no cancellation. Equality under this merging requires only that the probability differences have a common sign within each bin; the likelihood ratio need not be constant there.

Indeed, the input likelihood ratios are

$$
L_i=\frac{p_i}{q_i}
=\left(\frac43,\frac32,\frac23,\frac12\right).
$$

The first two exceed one; the last two lie below one. Compression preserves that split while concealing the difference between $$4/3$$ and $$3/2$$, and between $$2/3$$ and $$1/2$$.

### A divergence that sees the missing variation

Pearson chi-square divergence, with the stated orientation, is

$$
\chi^2(p\Vert q)=\sum_i\frac{(p_i-q_i)^2}{q_i}.
$$

For the raw states, its value is

$$
\frac1{30}+\frac1{20}+\frac1{30}+\frac1{20}=\frac16.
$$

For the compressed observation, it is

$$
\chi^2(pK\Vert qK)
=\frac{(1/5)^2}{1/2}+\frac{(-1/5)^2}{1/2}
=\frac4{25}.
$$

Thus the chi-square gap is positive:

$$
\Delta_{\chi^2}=\frac16-\frac4{25}=\frac1{150}.
$$

The two divergences agree that processing cannot increase separation. They disagree about whether this particular compression has reached equality.

### Deriving the gap directly

Here is a self-contained finite calculation. Draw $$X$$ according to $$q$$ and let $$Y=K(X)$$. Conditional expectation must use this reference distribution. Within an output bin, the mean input likelihood ratio equals the output likelihood ratio:

$$
m_y=\mathbb E_Q[L_X\mid Y=y]
=\frac{\sum_{i\in y}q_i(p_i/q_i)}{\sum_{i\in y}q_i}
=\frac{(pK)_y}{(qK)_y}.
$$

For a convex generator $$f$$ with $$f(1)=0$$, define $$D_f(p\Vert q)=\sum_iq_i f(L_i)$$. Subtracting the corresponding output expression gives

$$
\Delta_f=\mathbb E_Q[f(L_X)-f(m_Y)]\geq0,
$$

where the inequality follows from conditional Jensen. If $$f$$ is differentiable at the output ratios, the linear term has zero conditional mean:

$$
\mathbb E_Q[f'(m_Y)(L_X-m_Y)]=0.
$$

Therefore the same gap is an expected Bregman residual:

$$
\Delta_f=\mathbb E_Q[b_f(L_X,m_Y)],
\qquad b_f(u,v)=f(u)-f(v)-f'(v)(u-v).
$$

For our two bins, $$m_A=7/5$$ and $$m_B=3/5$$. The four residuals are

$$
L-m_Y=\left(-\frac1{15},\frac1{10},\frac1{15},-\frac1{10}\right).
$$

Taking $$f(t)=(t-1)^2$$ makes $$b_f(u,v)=(u-v)^2$$, so an independent expression for the chi-square gap is

$$
\Delta_{\chi^2}
=2\left[\frac3{10}\left(\frac1{15}\right)^2
+\frac2{10}\left(\frac1{10}\right)^2\right]
=\frac1{150}.
$$

For total variation, $$f(t)=\lvert t-1\rvert/2$$ is affine on each side of one. Every ratio in bin A lies on one affine piece; every ratio in bin B lies on the other. Jensen is an equality in both bins even though the ratios differ. The generator's lack of strict convexity is doing the work.

### Change the prior, and the lost information matters

Give hypothesis $$P$$ prior probability $$\pi$$ and hypothesis $$Q$$ probability $$1-\pi$$. Under zero-one loss, the optimal Bayes error is

$$
R^*(\pi;p,q)=\sum_i\min\{\pi p_i,(1-\pi)q_i\}.
$$

With equal priors, the familiar relation gives

$$
R^*(1/2;p,q)=\frac{1-\operatorname{TV}(p,q)}2=\frac25.
$$

The compressed observation has exactly the same error. Now change only the prior to $$\pi=5/8$$. The prior-weighted masses, written with denominator 80, are

$$
\pi p=\frac1{80}(20,15,10,5),\qquad
(1-\pi)q=\frac1{80}(9,6,9,6).
$$

Taking the smaller mass in each state yields

$$
R^*(5/8;p,q)=\frac{9+6+9+5}{80}=\frac{29}{80}.
$$

After compression, the two weighted vectors become $$\frac1{80}(35,15)$$ and $$\frac1{80}(15,15)$$. Hence

$$
R^*(5/8;pK,qK)=\frac{15+15}{80}=\frac{30}{80}.
$$

The extra error is $$1/80$$. Before merging, the optimal decision chooses P in state 3 and Q in state 4. Bin B erases that distinction: its two hypotheses tie in weighted probability. Randomizing the decision within that bin cannot recover the missing state label.

This also rules out exact recovery in a stronger sense. Suppose one stochastic reverse channel $$R$$ recovered both distributions: $$(pK)R=p$$ and $$(qK)R=q$$. Applying chi-square data processing to that reverse channel would require

$$
\frac16=\chi^2(p\Vert q)
\leq\chi^2(pK\Vert qK)=\frac4{25},
$$

which is false. There is no common reverse channel, even if it is allowed to output states outside the original bin.

### What I would demand from a learned representation

My research takeaway is to treat a preserved evaluation score as a statement about its associated decisions. In this example, equal-prior classification retains the same Bayes error, yet a changed prior exposes a real loss. For a representation intended to serve several deployment environments, I would compare its Bayes-error curve across plausible priors, rather than certify usefulness from a single operating point. That would catch the failure here immediately.

Strict curvature offers a complementary diagnostic. For this fixed pair, zero chi-square gap would force every within-bin likelihood residual to vanish, since all weights are positive. The likelihood ratio would then be recoverable from the representation. Total variation cannot impose that requirement on bins that stay on one side of its kink.

There are limits to this judgment. The toy distributions are known exactly; estimating likelihood ratios or chi-square divergence from scarce data can be unstable when reference probabilities are small. A positive divergence gap does not by itself quantify the error increase for an arbitrary downstream task, and preserving information for one pair of distributions does not establish sufficiency for a larger model family. The useful next question is which deployment decisions the compressed observation must actually support.

**Source:** Sayer and Williamson, [arXiv:2612.07726v1](https://arxiv.org/abs/2612.07726v1), especially Theorems 21 and 23 and Appendix A, Lemmas 26–27. The four-state construction, calculations, and decision comparison above are developed here.

The comic was created with AI.
