---
layout: post
title: "A Quieter Finish Can Favor a Larger Last Step"
subtitle: "Two stochastic proximal steps allocate one eighth of the budget before the noise drops"
description: "A two-step minimax calculation with unequal noise variances favors an increasing schedule. Completing the square gives its exact allocation, and a three-dimensional soft-thresholding example attains the bound."
date: 2026-11-29 09:00:00 -0500
permalink: /reading/2026-11-29-noise-profile-step-schedule/
categories: [paper-analysis]
mathjax: true
source_url: https://arxiv.org/html/2611.32428v1
paper_date: "2026-11-24"
comic: /assets/img/reading/2026-11-29-noise-profile-step-schedule.png
comic_alt: "Four panels fix initial distance one, two noise variance bounds four and one, and total step size one. Equal steps yield exact worst-case gap five eighths. Completing the square in the first step gives an optimum at one eighth. The increasing schedule one eighth then seven eighths has exact worst-case gap thirty-one sixty-fourths."
author: "Research reading notes"
comments: false
social-share: false
---

A decreasing noise profile can make a larger final step preferable, even in a last-iterate guarantee.

Condat and Richtárik's [*Exact Last-Iterate Bounds and Optimal Stepsizes for Proximal Stochastic Gradient Descent*](https://arxiv.org/abs/2611.32428v1), first public November 24, gives [exact schedule costs](https://arxiv.org/html/2611.32428v1#S4.Thmtheorem4) and [nonuniform-variance schedule design](https://arxiv.org/html/2611.32428v1#S5.Thmtheorem8). An original two-step example follows.

### Fix the oracle and the step budget

Minimize a proper, lower semicontinuous convex function $$R$$ with an attained minimum. There is no smooth term: $$f=0$$. Use exact proximal steps

$$
x^{t+1}=\operatorname{prox}_{\gamma_tR}(x^t-\gamma_te^t),\qquad
\operatorname{prox}_{\gamma R}(z)
=\arg\min_y\left\{R(y)+\frac{\Vert y-z\Vert^2}{2\gamma}\right\}.
$$

The initial point is deterministic, with $$\Vert x^0-x^\star\Vert\leq D$$. The steps are fixed before observing the run. Errors satisfy

$$
\mathbb E[e^t\mid\mathcal F^t]=0,\qquad
\mathbb E\Vert e^t\Vert^2\leq v_t,
$$

where $$\mathcal F^t$$ contains the iterate history and $$v_t$$ is a variance bound, not a standard deviation.

For two positive steps in dimension at least three, the class supremum of the expected gap is

$$
\mathcal W(\gamma_0,\gamma_1)
=\frac{D^2}{4(\gamma_0+\gamma_1)}
+\frac{v_0\gamma_0^2}{4(\gamma_0+\gamma_1)}
+\frac{v_1\gamma_1}{4}.
$$

Choose $$D=1$$ and $$(v_0,v_1)=(4,1)$$. First impose $$\gamma_0+\gamma_1=1$$, holding the initial-distance contribution fixed. Write $$\gamma_0=a$$ and $$\gamma_1=1-a$$, with $$0<a<1$$.

### Complete the square in the allocation

The exact cost becomes

$$
C(a)=\frac14+a^2+\frac{1-a}{4}
=\left(a-\frac18\right)^2+\frac{31}{64}.
$$

Thus the unique optimal allocation within this budget is

$$
(\gamma_0,\gamma_1)=\left(\frac18,\frac78\right),
\qquad C_{\min}=\frac{31}{64}=0.484375.
$$

Equal steps instead give

$$
C(1/2)=\frac14+\frac14+\frac18=\frac58=0.625.
$$

The exact excess cost of any competing allocation is $$(a-1/8)^2$$. In particular, the equal-step excess is $$9/64$$.

The two noise prices have different dependence on the budget. The first is $$a^2$$, because its perturbation is followed by another proximal step. The last is $$(1-a)/4$$. Their marginal balance is $$2a=1/4$$. A quieter final oracle makes it worthwhile to reserve most of the step budget for that call.

![A four-panel comparison of equal steps and a noise-aware increasing schedule.](/assets/img/reading/2026-11-29-noise-profile-step-schedule.png)

*The displayed values are exact worst-case expected objective gaps under total step size one. Different schedules may have different attaining objectives.*

### A concrete run reaches the bound

Specialize the separable construction in the [proof of Corollary 4.4](https://arxiv.org/html/2611.32428v1#S4.5) to

$$
R(z)=\frac12\lvert z_b\rvert
+\frac18\lvert z_0\rvert
+\frac12\lvert z_1\rvert,
\qquad x^0=(1,0,0).
$$

The unique minimizer is zero, so $$D=1$$. At the first step inject $$e^0=(0,\pm2,0)$$; at the second inject $$e^1=(0,0,\pm1)$$, using independent fair signs. These errors are conditionally centered and have squared norms four and one.

Soft thresholding for $$w\lvert z\rvert$$ maps input $$r$$ to $$\operatorname{sign}(r)\max\{\lvert r\rvert-\gamma w,0\}$$. The coordinate magnitudes are

$$
(1,0,0)
\longrightarrow\left(\frac{15}{16},\frac{15}{64},0\right)
\longrightarrow\left(\frac12,\frac18,\frac7{16}\right).
$$

For example, the first noise coordinate is created with magnitude $$(1/8)(2-1/8)=15/64$$, then shrinks by $$(7/8)(1/8)=7/64$$. The final coordinate is created with magnitude $$(7/8)(1-1/2)=7/16$$.

Every sign pair therefore gives

$$
R(x^2)-R(0)
=\frac14+\frac1{64}+\frac7{32}
=\frac{31}{64}.
$$

This verifies attainment of the optimized budgeted cost on an explicit objective. The comparison with $$5/8$$ remains a comparison of worst cases over a class.

### Separate the shape from the scale

Let the total step size now be any $$S>0$$, with $$\gamma_0=Su$$ and $$\gamma_1=S(1-u)$$. Keeping the same distance and variance bounds gives

$$
\mathcal W(Su,S(1-u))
=\frac1{4S}+\frac S4\bigl(4u^2+1-u\bigr)
=\frac1{4S}+\frac{15S}{64}
+S\left(u-\frac18\right)^2.
$$

The unique best shape still has ratio $$1:7$$. Optimizing the remaining scalar expression yields

$$
S^\star=\frac4{\sqrt{15}},\qquad
(\gamma_0^\star,\gamma_1^\star)
=\left(\frac1{2\sqrt{15}},\frac7{2\sqrt{15}}\right),
\qquad \mathcal W_{\min}=\frac{\sqrt{15}}8.
$$

This is the minimax optimum over positive two-step schedules for the specified class and variance profile. The budget-one result isolates allocation; freeing the scale slightly improves its value without changing the ratio.

### What should transfer to learning systems?

The calculation uses known variance bounds, convexity, exact proxes and predetermined steps. Adaptive schedules require separate analysis.

My research judgment is to use this as a design diagnostic for staged sampling or client aggregation. Increasing batch sizes, changing participating clients or adding privacy noise can change the oracle's variance over time. Compare schedules under the same variance model and sampling cost, then test sensitivity to errors in that profile. The completed square quantifies allocation mistakes only while the profile is held fixed. Estimating a new variance from the current run and feeding it back into the steps requires a separate argument. A decay rule is a consequence of a problem model; the useful research question is which noise model justifies the schedule a system actually uses.

The comic was created with AI.
