---
layout: post
title: "Lower Variance, Larger Privacy Test"
subtitle: "Two Gaussian probes give an exact reversal when the noise scale changes"
date: 2026-12-16 09:00:00 -0500
permalink: /reading/2026-12-16-lower-variance-larger-privacy-test/
categories: [paper-analysis]
tags: [differential-privacy, gradient-clipping, randomized-algorithms, optimization]
mathjax: true
source_url: "https://arxiv.org/abs/2612.24559v1"
paper_date: "2026-12-15"
comic: "/assets/img/reading/2026-12-16-lower-variance-larger-privacy-test.png"
comic_alt: "Four panels compare normalized squared-norm sketches from two Gaussian probes. Rank-one and equal-rank-two spectra both have mean one, but variances one and one half. Exact tagged total-variation formulas give 0.50693 versus 0.44818 at noise one, then 0.94089 versus 0.94505 at noise one quarter. The ordering reverses even though the estimator variances do not."
description: "A closed-form two-probe example halves norm-estimation variance yet increases a tagged privacy test at low noise. Exact integrals locate the crossover and separate a comparison bound from a released mechanism."
comments: false
social-share: false
author: "Research reading notes"
---

A norm estimator can become less variable without becoming uniformly better for a privacy comparison. Here is an exact example: two Gaussian probes give an unbiased squared-norm estimate with variance one for a rank-one matrix and one half for a balanced rank-two matrix. At one noise scale, rank one gives the larger comparison test. At a smaller noise scale, the balanced matrix does.

## The paper and the boundary

Ruochong Zhang's [*When Is Rank One Worst for Randomized Gradient Clipping?*](https://arxiv.org/abs/2612.24559v1) has a December 15 version date and appears in the December 16 announcement list. [Theorem 3.1](https://arxiv.org/html/2612.24559v1#S3) establishes spectral majorization for all tagged Gaussian thresholds when $$k>4$$ and $$1/(12\sigma^2)\leq1-4/k$$. [Appendix A](https://arxiv.org/html/2612.24559v1#A1) proves that rank one can lose at sufficiently small noise. Full spectral ordering and rank-one maximality are distinct claims; their exact boundaries remain open.

The calculation below is an explicit two-probe specialization with closed forms and a finite crossover. It illustrates the low-noise obstruction, outside the theorem's sufficient regime. For private and federated optimization, the useful question is which distributional comparison controls release, rather than which estimator has the smallest variance.

## Same norm, half the sketch variance

Let

$$
M_1=\begin{pmatrix}1&0\\0&0\end{pmatrix},
\qquad
M_2=\frac1{\sqrt2}\begin{pmatrix}1&0\\0&1\end{pmatrix}.
$$

Both have Frobenius norm one. Their normalized squared singular values are $$(1,0)$$ and $$(1/2,1/2)$$. Draw a matrix $$Z\in\mathbb R^{2\times2}$$ with four independent standard normal entries, and estimate the squared norm by

$$
Y=\frac{\|MZ\|_F^2}{2}.
$$

For $$M_1$$, only one row of $$Z$$ contributes, so $$Y_1\sim\chi_2^2/2$$. For $$M_2$$, all four entries contribute equally, so $$Y_2\sim\chi_4^2/4$$. Their densities are

$$
f_1(y)=e^{-y},\qquad f_2(y)=4ye^{-2y},\qquad y>0.
$$

Equivalently, $$Y_2$$ averages two independent copies of $$Y_1$$. Therefore

$$
\mathbb E Y_1=\mathbb E Y_2=1,
\qquad
\operatorname{Var}(Y_1)=1,
\qquad
\operatorname{Var}(Y_2)=\frac12.
$$

These statements concern the squared-norm ratio, not unbiasedness of the square-root norm estimate or of the clipped gradient.

## Define the comparison before comparing it

Consider a hypothetical experiment that reveals both $$Y$$ and a scalar $$U$$. Under the first law, $$U\mid Y\sim\mathcal N(0,1)$$; under the second,

$$
U\mid Y\sim\mathcal N\!\left(\frac1{\sigma\sqrt Y},1\right).
$$

The distribution of the revealed tag $$Y$$ is the same under both laws. For two unit-variance Gaussians with mean separation $$d>0$$, their densities cross at $$d/2$$. Integrating the positive density difference above that point gives total variation $$2\Phi(d/2)-1$$, with $$\Phi$$ the standard normal CDF.

Since the tag is revealed, conditional optimal tests can use it. Their integrated total variation is thus

$$
H_i(t)=\int_0^\infty\left[2\Phi\!\left(\frac t{\sqrt y}\right)-1\right]f_i(y)\,dy,
\qquad t=\frac1{2\sigma},\quad i\in\{1,2\}.
$$

A larger value means these two tagged laws are easier to distinguish. This is one comparison at likelihood-ratio threshold one, or $$\varepsilon=0$$. It is not an entire privacy curve.

The tag and inverse-square-root shift are comparison devices. In the paper's [mechanism and Lemma 2.1](https://arxiv.org/html/2612.24559v1#S2), sketches stay hidden and the actual normalized contribution has shift $$\min(G/C,Y^{-1/2})/\sigma$$, bounded by the shift above. Turning this into training privacy also requires the stipulated common-history laws, hidden independent inclusion, public denominator, and composition. Our example evaluates the tagged maximal-shift experiment exactly; it does not assert equality with the privacy loss of a released training run.

## Integrate the test exactly

The needed integral is

$$
I(\beta,t)=\int_0^\infty y^{-1/2}
\exp\!\left(-\beta y-\frac{t^2}{2y}\right)\,dy
=\sqrt{\frac\pi\beta}\,e^{-t\sqrt{2\beta}},
\qquad \beta>0,\quad t\geq0.
$$

One way to establish it is to set $$y=x^2$$. For $$A,B>0$$, define $$J(B)=\int_0^\infty e^{-Ax^2-B/x^2}\,dx$$. Differentiation and the substitution $$x=\sqrt{B/A}/u$$ give $$J'(B)=-\sqrt{A/B}\,J(B)$$. The boundary value $$J(0)=\sqrt\pi/(2\sqrt A)$$ yields $$J(B)=J(0)e^{-2\sqrt{AB}}$$. Set $$A=\beta$$ and $$B=t^2/2$$, and extend continuously to $$t=0$$.

Differentiating the Gaussian CDF inside the expectation is justified by the integrable bound $$\sqrt{2/\pi}\,y^{-1/2}f_i(y)$$. Thus

$$
\begin{aligned}
H_1'(t)
&=\sqrt{\frac2\pi}\,I(1,t)
=\sqrt2\,e^{-\sqrt2t},\\
H_2'(t)
&=4\sqrt{\frac2\pi}\left[-\partial_\beta I(\beta,t)\right]_{\beta=2}
=(1+2t)e^{-2t}.
\end{aligned}
$$

Both tests vanish at $$t=0$$. Integrating gives the two closed forms

$$
\boxed{H_1(t)=1-e^{-\sqrt2t}},
\qquad
\boxed{H_2(t)=1-(1+t)e^{-2t}}.
$$

At $$\sigma=1$$, or $$t=1/2$$,

$$
H_1=1-e^{-1/\sqrt2}\approx0.50693131,
\qquad
H_2=1-\frac32e^{-1}\approx0.44818084.
$$

Rank one gives the larger test. At $$\sigma=1/4$$, or $$t=2$$,

$$
H_1=1-e^{-2\sqrt2}\approx0.94089425,
\qquad
H_2=1-3e^{-4}\approx0.94505308.
$$

Now the balanced spectrum gives the larger test, although its sketch variance is still one half.

## Locate the reversal

Subtract the closed forms:

$$
H_2(t)-H_1(t)
=e^{-2t}\left[e^{(2-\sqrt2)t}-(1+t)\right].
$$

Let $$c=2-\sqrt2$$ and $$g(t)=\log(1+t)-ct$$. We have $$g(0)=0$$, $$g'(0)=\sqrt2-1>0$$, $$g''(t)=-(1+t)^{-2}<0$$, and $$g(t)\to-\infty$$. Strict concavity gives exactly one positive zero:

$$
t_*\approx1.6879528252,
\qquad
\sigma_* =\frac1{2t_*}\approx0.2962168092.
$$

For $$\sigma>\sigma_*$$ the rank-one test is larger; for $$0<\sigma<\sigma_*$$ the balanced test is larger. Equality holds at the crossover. This threshold compares these two spectra at this single tagged threshold with two probes. It is not a universal boundary for other spectra, sketch sizes, or likelihood-ratio thresholds.

The variance intuition fails because the tested function of $$y$$ is not globally convex. A mean-preserving average controls expectations of convex functions, while this test changes curvature. Its expectation must be analyzed using the whole law, including both tails.

## What this changes in an evaluation

I would treat a variance reduction as an estimator result first, then separately test the distributional comparison needed by the privacy accountant. A useful experiment would hold the matrix-product budget, clipping rule, sampling law, and released interface fixed while varying spectral concentration and noise. It should inspect multiple likelihood-ratio thresholds, rather than only mean squared norm error or total variation.

For a federated implementation, I would also distinguish per-record clipping from per-client clipping before choosing adjacency or a noise scale. Client weighting and a random aggregation denominator can change the mechanism being analyzed. The present calculation supplies neither a recommended noise multiplier nor a privacy guarantee for that implementation.

My main judgment is that the theorem's noise condition is a mathematical operating condition, not a cosmetic qualification. The two-probe calculation makes the danger visible without claiming to characterize the paper's remaining transition band. A better estimate and a smaller privacy bound are different targets, and the relationship between them depends on the test and regime.

## Four panels, one changing order

![{{ page.comic_alt }}]({{ page.comic | relative_url }})

The first panel fixes the two spectra and the sketch budget. The second gives their exact tagged tests. The third evaluates noise one, where rank one is larger. The fourth evaluates noise one quarter, where the balanced spectrum is larger. The mean and variance of the sketches remain fixed while the test ordering changes.

The comic was created with AI.
