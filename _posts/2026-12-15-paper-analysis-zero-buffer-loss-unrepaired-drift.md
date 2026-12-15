---
layout: post
title: "Zero Buffer Loss, Unrepaired Drift"
subtitle: "What a private repair can recover depends on the inputs it sees and the corrections it can express"
date: 2026-12-15 09:00:00 -0500
permalink: /reading/2026-12-15-zero-buffer-loss-unrepaired-drift/
categories: [paper-analysis]
tags: [parameter-efficient-fine-tuning, continual-learning, optimization, distillation]
mathjax: true
source_url: "https://arxiv.org/abs/2612.22920v1"
paper_date: "2026-12-14"
comic: "/assets/img/reading/2026-12-15-zero-buffer-loss-unrepaired-drift.png"
comic_alt: "Four panels show a linear binary predictor with L = ln 3. Shared drift makes both coordinate probes predict 3/4 instead of the teacher's 1/2. A minimum-norm private repair using only e1 restores that anchor with zero KL, while e2 remains at 3/4 with KL equal to one half ln(4/3). Adding e2 identifies the full correction when both private coordinates are available."
description: "An exact binary distillation example separates buffer coverage, private repair capacity, and task isolation in shared-parameter adaptation."
comments: false
social-share: false
author: "Research reading notes"
---

A frozen private adapter does not freeze a predictor that also reads changing shared parameters. More subtly, a private repair can match every stored target and still leave an unobserved direction unrepaired. The example below makes both statements exact: a minimum-norm repair reaches zero buffer loss, yet a second input retains a positive divergence from the original predictor.

## The paper's question

Dou and colleagues' [*Private Adapters Can Forget Without Changing*](https://arxiv.org/abs/2612.22920v1), first public on December 14, studies shared–private PEFT. Their PFM-KD procedure retains acquisition inputs and logits, freezes the current shared state, and distills the earlier predictor into its private adapter. Equation (2) gives the temperature-scaled KL objective. Hard routing gives immediate non-target invariance during a private repair. The supplement's centered-logit Jacobian argument is local, not a global repair theorem. Held-out fidelity gains are averages; neither exact restoration nor improvement on every input follows. See the [Method](https://arxiv.org/html/2612.22920v1#Sx3), [Discussion](https://arxiv.org/html/2612.22920v1#Sx6), and [supplement, pp. 1–2 and 13–14](https://raw.githubusercontent.com/WdouNU/PFM/main/docs/supplementary_material.pdf).

For continual and federated adaptation, I would ask three separate questions: Which changes are visible to the memory? Which corrections can the private component express? Which other predictors read the parameters being repaired? Here is an original construction that separates them.

## An exact binary model

Let the two logits be $$(z(x),0)$$. The first-class probability is $$q(x)=\sigma(z(x))$$, where $$\sigma(a)=1/(1+e^{-a})$$. Use temperature one throughout this example. Let

$$
z(x;s,p)=(s+p)^\top x,
\qquad x,s,p\in\mathbb R^2.
$$

Here $$s$$ is shared and $$p$$ belongs only to the target task. These are effective linear coefficients, directly optimized; this is not a model of optimization over LoRA factors.

At acquisition, set $$s_0=p_0=0$$. The saved teacher is therefore $$q_0(x)=1/2$$ for every input. Later, let

$$
L=\log 3,\qquad s=(L,L),\qquad p=(0,0).
$$

At the coordinate inputs $$e_1=(1,0)$$ and $$e_2=(0,1)$$, the margin is now $$L$$ and the first-class probability is $$3/4$$. The private coefficients have not changed. The composed function has.

Use natural logarithms, so KL is measured in nats. For a teacher probability of one half, the divergence at margin $$z$$ is

$$
\begin{aligned}
D(z)
&=D_{\mathrm{KL}}\!\left(\mathrm{Bern}(1/2)\,\Vert\,\mathrm{Bern}(\sigma(z))\right)\\
&=\log(1+e^z)-\frac z2-\log 2\\
&=\log\cosh(z/2).
\end{aligned}
$$

Differentiating gives

$$
D'(z)=\sigma(z)-\frac12,
\qquad
D''(z)=\sigma(z)(1-\sigma(z))>0.
$$

Thus $$D(z)\geq0$$, with equality only at $$z=0$$. At the drifted margin,

$$
D(L)=\log\!\frac{2}{\sqrt3}
=\frac12\log\frac43
\approx0.1438410362.
$$

The uniform teacher is a convenient fidelity reference. There are no class labels here, so this calculation makes no claim about accuracy or whether a particular prediction change is harmful.

## One anchor permits an incomplete repair

Suppose the buffer contains only $$e_1$$ and its teacher output. With $$s$$ fixed, the empirical repair problem is

$$
\min_{p\in\mathbb R^2}\widehat{\mathcal L}(p),
\qquad
\widehat{\mathcal L}(p)=D(L+p_1).
$$

Every global minimizer has $$p_1=-L$$; the loss says nothing about $$p_2$$. Among these minimizers, the unique one with smallest Euclidean norm is

$$
p_{\min}=(-L,0).
$$

This solution restores the anchor: $$z(e_1)=0$$, $$q(e_1)=1/2$$, and its KL is zero. But the unseen coordinate remains

$$
z(e_2)=L,\qquad q(e_2)=\frac34,
\qquad D(z(e_2))=\frac12\log\frac43>0.
$$

The fully restoring choice $$p=(-L,-L)$$ is also a global minimizer of exactly the same buffer objective. Zero buffer loss cannot distinguish the two. The issue is underdetermination, rather than an assertion that every repair algorithm must fail.

There is also a simple optimization interpretation. The second component of $$\nabla_p\widehat{\mathcal L}$$ is identically zero. Plain gradient descent initialized at $$p=0$$ never changes $$p_2$$. If its first coordinate approaches the optimum, it approaches the minimum-norm repair above. This is a statement about that gradient path; it does not claim exact zero loss after finitely many steps or describe AdamW on nonlinear adapters.

## Coverage and capacity are separate constraints

Stack buffer inputs as the rows of a matrix $$X$$. Since every per-input KL is nonnegative and vanishes only at zero margin, the average buffer KL is zero exactly when

$$
X(s+p)=0.
$$

With only $$e_1$$, the surviving coefficient $$s+p$$ may lie anywhere in $$\ker X$$, the unobserved second-coordinate direction. Repeating $$e_1$$ a thousand times leaves the same nullspace. A larger buffer need not provide additional directions.

Add $$e_2$$, so $$X=I_2$$. If both private coordinates remain available, zero loss uniquely requires $$p=-s=(-L,-L)$$. Then $$s+p=0$$ and the original predictor is recovered for every input in this exact linear model. The extension from two anchors to all inputs comes from the specified linear function class.

Now keep those two anchors, but constrain the private component to $$p=Cu$$, where $$C=e_1$$ and $$u\in\mathbb R$$. Exact repair would require

$$
XCu=-Xs.
$$

The right-hand side is $$-L(1,1)^\top$$, outside the range of $$XC=e_1$$. No choice of $$u$$ can change the second margin. The optimal average buffer loss is therefore

$$
\min_u\frac{D(L+u)+D(L)}2
=\frac14\log\frac43
\approx0.0719205181,
$$

attained at $$u=-L$$. This time the residual is a genuine capacity obstruction in the defined model. Additional copies of either input cannot create the missing private direction.

For a general teacher on a finite buffer, a useful local analogue is to stack centered-logit errors into $$d$$ and the corresponding private-parameter Jacobians into $$J$$. If $$d$$ means teacher minus current output, a first-order correction solves

$$
J\,\Delta p\approx d.
$$

Centering removes logit shifts that leave softmax unchanged. With $$c$$ classes, use $$C_c=I_c-\mathbf1\mathbf1^\top/c$$ on each logit block before forming $$d$$ and $$J$$. In a Euclidean least-squares diagnostic, the unavoidable linearized residual is

$$
\left\|(I-JJ^\dagger)d\right\|_2,
$$

where $$J^\dagger$$ is the Moore–Penrose pseudoinverse. This is a diagnostic of locally accessible centered-logit corrections, not the exact KL minimum. KL has its own curvature; a nonlinear finite update can also change the Jacobian and leave the initial tangent space. A local rank shortfall alone is not a global impossibility proof for a neural adapter.

## Isolation is a third, independent property

Let a different task use

$$
z_u(x)=(s+r)^\top x,
$$

where $$r$$ is its own private vector. While repairing $$p$$, freeze $$s$$, $$r$$, and routing. Then $$\Delta z_u(x)=0$$ for every input, regardless of whether the target repair succeeds. Perfect isolation and incomplete restoration can hold simultaneously.

If the other task instead reads $$z_u(x)=(s+r+\epsilon p)^\top x$$, its change is

$$
\Delta z_u(x)=\epsilon\,\Delta p^\top x.
$$

For the one-anchor repair, the other task's margin at $$e_1$$ changes by $$-\epsilon L$$. Even a small nonzero overlap removes exact invariance. These statements concern the immediate repair with the other quantities fixed; later shared training can change either task again.

## What I would measure next

My main research judgment is that repair memory should be evaluated by the drift directions it constrains, alongside its number of stored examples. In a shared representation system, I would compare random anchors with anchors selected to cover distinct centered-logit sensitivity directions, using held-out inputs chosen before selection. The comparison should hold private parameterization, routing, optimization budget, and shared drift fixed.

I would report target KL and task utility separately, plus per-input changes and immediate non-target changes. Matching an old predictor is not automatically the best new predictor: restoration can remove beneficial transfer. For an actual deployment decision, the cost of stored inputs, logits, and repair updates also belongs in the comparison.

The example suggests two useful failure reports. If buffer KL is near zero while held-out drift remains, investigate coverage and the optimizer's choice among matching solutions. If even a well-covered buffer retains large error, investigate accessible private corrections, optimization, and the validity of the local approximation. Neither diagnosis follows from a scalar training loss alone.

## The mathematics in four panels

![{{ page.comic_alt }}]({{ page.comic | relative_url }})

The first panel fixes the teacher and introduces shared drift. The second chooses the minimum-norm repair for the single stored anchor. The third evaluates the unobserved coordinate and retains a positive KL. The fourth adds the missing anchor: with both private coordinates available, the full correction is identified. All probabilities use temperature one, and the exact formulas above specify the construction behind the drawing.

The comic was created with AI.
