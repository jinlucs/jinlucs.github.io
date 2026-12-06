---
layout: post
title: "Two Bags, Thirteen Times the Variance"
subtitle: "An exact calibration example separates the cost of mixed labels from bias that more data cannot remove"
description: "Two bags with known 60/40 and 40/60 class counts yield a signed coverage estimate. Exact arithmetic exposes a thirteenfold variance penalty and a ten-point bias under a change in class distributions."
date: 2026-12-06 09:00:00 -0500
permalink: /reading/2026-12-06-two-bags-variance-penalty/
categories: [paper-analysis]
mathjax: true
source_url: https://arxiv.org/html/2612.06183v1
paper_date: "2026-12-03"
comic: /assets/img/reading/2026-12-06-two-bags-variance-penalty.png
comic_alt: "Four panels show known 60/40 and 40/60 mixtures, the signed estimate three times bag A's membership rate minus twice bag B's, an exact thirteenfold variance penalty, and a constancy violation that makes fitted coverage one while true coverage remains 0.9."
author: "Research reading notes"
comments: false
social-share: false
---

A bag can reveal how many instances belong to each class while hiding which instance has which label. That information can identify class coverage, but identification and precision are different questions. Two simple bags make the difference exact.

Oliveira and Saporito’s [*Class-Conditional Coverage from Label Proportions: PAC Calibration without Instance Labels*](https://arxiv.org/abs/2612.06183v1), first public December 3, introduces CP-LLP. It regresses prediction-set membership on known class proportions. Its guarantee requires independent instances conditional on labels, common class-conditional feature laws across bags and test data, full column rank, and a score and threshold grid fixed independently of calibration. [Sections 2–4](https://arxiv.org/html/2612.06183v1#S2), [Theorem 1](https://arxiv.org/html/2612.06183v1#Thmtheorem1).

The following two-class calculation studies one fixed score threshold. It isolates sampling variance first, then changes the class laws to expose a separate bias.

### What the bag counts actually reveal

Fix a candidate label, class 1, and a threshold $$t$$. Let $$Z=\mathbf 1\{s(X,1)\leq t\}$$ indicate whether the prediction set includes class 1. Define

$$
a=\Pr(Z=1\mid Y=1),\qquad b=\Pr(Z=1\mid Y=2).
$$

Here $$a$$ is class-1 coverage. The nuisance rate $$b$$ is inclusion of class 1 on class-2 instances; it cannot simply be discarded.

Each of bags A and B has $$n=1300$$ independent instances, conditional on its fixed class labels. A contains 780 class-1 and 520 class-2 instances; B contains 520 and 780. Only these counts and the scores are observed. Write $$R_A,R_B$$ for the observed fractions with $$Z=1$$. Under common class laws, their means obey

$$
\begin{pmatrix}\mathbb E R_A\\\mathbb E R_B\end{pmatrix}
=P\begin{pmatrix}a\\b\end{pmatrix},\qquad
P=\begin{pmatrix}3/5&2/5\\2/5&3/5\end{pmatrix},\qquad
P^{-1}=\begin{pmatrix}3&-2\\-2&3\end{pmatrix}.
$$

Thus the two-parameter regression has the exact solution

$$
\hat a=3R_A-2R_B,\qquad \hat b=-2R_A+3R_B.
$$

Take $$a=9/10$$ and $$b=1/10$$. The mean rates are $$29/50=0.58$$ and $$21/50=0.42$$. Substitution gives $$3(0.58)-2(0.42)=0.90$$. This evaluates the estimator at its mean inputs; it does not claim every random sample has exactly those rates. Negative coefficients subtract the other class’s contribution.

### The exact variance penalty

Every indicator has variance $$9/100$$ in this example, regardless of its class. Because the class counts are fixed and the indicators are independent,

$$
\operatorname{Var}(R_A)=\operatorname{Var}(R_B)=\frac{9}{100n},\qquad
\operatorname{Var}(\hat a)=(3^2+(-2)^2)\frac{9}{100n}
=\frac{117}{100n}.
$$

There are exactly $$n=1300$$ class-1 instances across the two bags. If their individual labels were available, averaging their indicators would have variance $$9/(100n)$$. Unmixing therefore has **13 times the variance**, or $$\sqrt{13}$$ times the standard deviation, of that labeled estimate. Numerically,

$$
\operatorname{Var}(\hat a)=0.0009,\qquad
\operatorname{SD}(\hat a)=0.03,\qquad
\operatorname{SD}(\hat a_{\mathrm{labeled}})=\frac{0.3}{\sqrt{1300}}\approx0.00832.
$$

The calculation conditions on realized labels. Replacing a bag by independent draws from a nominal mixture would add label-composition randomness and give a different variance.

The paper summarizes signed-weight precision by $$n_{\mathrm{eff},1}=1/[G^{-1}]_{11}$$, with $$G=P^\top\operatorname{diag}(n,n)P$$ ([Definition 1 and Lemma 1](https://arxiv.org/html/2612.06183v1#S3)). Direct multiplication here gives

$$
G^{-1}=\frac1n\begin{pmatrix}13&-12\\-12&13\end{pmatrix},\qquad
n_{\mathrm{eff},1}=\frac n{13}=100.
$$

The raw class-1 count is 1300; the effective count for this unmixing design is 100. They measure different information.

### How to buy more information

Replace the proportions by $$P_p=\left(\begin{smallmatrix}p&1-p\\1-p&p\end{smallmatrix}\right)$$, with $$p>1/2$$ and integer realized counts. Its eigenvalues are 1 in the common direction $$(1,1)$$ and $$d=2p-1$$ in the contrast direction $$(1,-1)$$. Recovering a difference between class rates divides the bag contrast by $$d$$.

The first inverse row is $$(p,-(1-p))/d$$. Consequently,

$$
n_{\mathrm{eff},1}=n\frac{(2p-1)^2}{p^2+(1-p)^2}.
$$

At $$p=0.6$$ this is $$n/13$$. At $$p=0.9$$ it becomes $$32n/41$$, over ten times larger with the same instance count. Pure bags, $$p=1$$, recover the labeled count $$n$$. At $$p=1/2$$ the contrast disappears and the two rates cannot be separately identified from the bag means.

As a confidence-scale illustration, the signed instance weights are $$3/n$$ in A and $$-2/n$$ in B, so their squared sum is $$13/n$$. Hoeffding’s one-sided bound therefore gives

$$
\Pr(\hat a-a\geq\varepsilon)\leq
\exp\left(-\frac{2n\varepsilon^2}{13}\right).
$$

Allocating error $$\delta/2$$ to this class with $$\delta=0.1$$ gives $$\varepsilon=\sqrt{\log(20)/200}\approx0.1224$$. This is a fixed-threshold illustration of the Hoeffding option, not the paper’s variance-adaptive bound. Threshold selection must follow its prescribed descending scan; a pointwise bound alone does not authorize arbitrary searching ([Section 4](https://arxiv.org/html/2612.06183v1#S4)).

### More data cannot repair a wrong mixing model

Return to the 60/40 design. Keep class-1 coverage at $$a=0.90$$ in both bags, but let class-2 inclusion differ: $$b_A=3/20=0.15$$ and $$b_B=1/15$$. Then

$$
\mathbb E R_A=\frac35\frac9{10}+\frac25\frac3{20}=\frac35,
\qquad
\mathbb E R_B=\frac25\frac9{10}+\frac35\frac1{15}=\frac25.
$$

The common-profile regression now returns

$$
\mathbb E\hat a=3\left(\frac35\right)-2\left(\frac25\right)=1,
\qquad \mathbb E\hat b=0,
$$

even though true class-1 coverage remains 0.90. Class 2’s changing law has contaminated the inferred coverage of class 1. All probabilities lie in $$[0,1]$$ and the known class counts are unchanged. Both fitted population values already lie in that interval, so clipping cannot repair the asymptotic bias.

Relative to the common-law example, the bag means shifted by $$(+0.02,-0.02)$$. Multiplication by the inverse gives a coverage bias of $$3(0.02)-2(-0.02)=0.10$$. More generally, an opposite mean perturbation $$(h,-h)$$ produces bias $$h/(2p-1)$$ in the first fitted component.

Replicating these bag designs with increasingly many independent instances shrinks random noise while retaining this ten-percentage-point bias. The estimator then concentrates around the wrong value. This violates the constancy assumption, so it is outside the coverage theorem. A confidence correction for sampling noise cannot by itself cover that structural error.

### Research judgment

For calibration from distributed or privacy-limited aggregates, I would inspect composition contrast before buying more samples. A large raw sample can still carry little information about a particular class. The exact inverse also exposes which differences between groups the estimate will amplify.

But maximizing contrast alone is incomplete: bags drawn from different locations or devices may differ in their class-conditional distributions. My next experiment would vary composition contrast and class-law shift independently, reporting effective sample size, coverage-estimation error and actual class coverage separately. The variance calculation predicts one axis; the misspecified example predicts a bias floor on the other.

These are two classes, two independent bags, known fixed compositions and one fixed score threshold. The factor 13 compares this linear unmixing estimate with the labeled estimate for the stated profile; it is not a universal penalty for every estimator or bag design. Dependence within bags, inaccurate proportions, score fitting on calibration data and adaptive threshold selection require their own analysis. Known regions also need enough composition variation within each region before a separate calibration fit is identifiable.

### The example in four panels

![Four panels show mixed bag proportions, signed unmixing, its exact variance penalty, and a bag-dependent class law that biases the fitted coverage.](/assets/img/reading/2026-12-06-two-bags-variance-penalty.png)

The first two panels distinguish observed membership rates from their population means. The third compares the exact sampling variances. The last changes the class-2 law across bags while keeping class-1 coverage fixed, showing why sample size and model validity are separate questions.

The comic was created with AI.
