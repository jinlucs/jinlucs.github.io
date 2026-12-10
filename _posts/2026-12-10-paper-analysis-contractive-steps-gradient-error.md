---
layout: post
title: "Contractive Steps Can Hide a Large Gradient Error"
subtitle: "Two strictly contracting transitions separate an absolute error bound from the accuracy of a nearly canceled pullback"
description: "An exact two-dimensional recurrence has transition norms of one half. A one-percent relative operator perturbation leaves its zero forward trace unchanged while producing a tenfold relative gradient error for one cotangent and none for another."
date: 2026-12-10 09:00:00 -0500
permalink: /reading/2026-12-10-contractive-steps-gradient-error/
categories: [paper-analysis]
tags: [automatic-differentiation, recurrent-models, numerical-analysis]
mathjax: true
source_url: https://arxiv.org/html/2612.15311v1
paper_date: "2026-12-09"
comic: /assets/img/reading/2026-12-10-contractive-steps-gradient-error.png
comic_alt: "Four panels show a zero forward trace through two contractions, a cached pullback answering two seeds, a one-percent relative operator perturbation, and a gradient response whose relative error is ten while the other seed is unchanged."
author: "Research reading notes"
comments: false
social-share: false
---

A product of contracting matrices controls absolute magnitudes. Relative accuracy asks a second question: how small is the exact answer against which an error is measured? A nearly canceled pullback can make those two questions diverge sharply.

Songhe Wang and David J. Miller's [*Cotangent Caching: Fast and Certified Many-Cotangent Differentiation for Recurrent Language Models*](https://arxiv.org/abs/2612.15311v1), first public December 9, reuses structured fixed-primal pullbacks across many output cotangents. [Proposition 1](https://arxiv.org/html/2612.15311v1#S4) gives an exact real-arithmetic identity; [Section 6](https://arxiv.org/html/2612.15311v1#S6) separately addresses mixed-precision fidelity. Reuse is across queries for one captured computation, with a new cache for each prompt.

The original example below studies the initial-state derivative of a two-step linear recurrence. Transitions remain fixed during differentiation. It isolates conditioning of the pullback, while the paper's full model also differentiates gates and token-dependent inputs.

![Four-panel comic: two transitions with norm one half preserve a zero forward state. Their cached pullback maps one seed to a very small gradient. Changing one small transition gain by a one-percent relative operator perturbation makes that gradient eleven times its original value, giving relative error ten; an orthogonal seed is unchanged.](/assets/img/reading/2026-12-10-contractive-steps-gradient-error.png)

*A small operator perturbation can be large relative to a small query response.*

### Two strict contractions

Use the Euclidean vector norm and its induced matrix norm. Let $$P$$ be the orthogonal projector onto the direction $$(1,1)$$:

$$
P=\frac12\begin{pmatrix}1&1\\1&1\end{pmatrix},
\qquad P^2=P=P^\top.
$$

For $$0<\delta<1$$, define

$$
A_1=\begin{pmatrix}1/4&0\\0&1/2\end{pmatrix},
\qquad A_2(\delta)=\frac12\big[(I-P)+\delta P\big].
$$

The eigenvalues of $$A_1$$ are one quarter and one half. Those of $$A_2$$ are $$\delta/2$$ along $$(1,1)$$ and $$1/2$$ along $$(1,-1)$$. Consequently,

$$
\lVert A_1\rVert_2=\lVert A_2(\delta)\rVert_2=\frac12.
$$

Both steps are strictly contractive. They also have the scaled-identity-minus-rank-one form used in the paper's [Equation 3](https://arxiv.org/html/2612.15311v1#S2.E3): here the scale is one half and the two write strengths are $$1/2$$ and $$1-\delta$$.

Consider the recurrence

$$
h_1=A_1h_0,\qquad h_2=A_2(\delta)h_1.
$$

At $$h_0=(0,0)^\top$$, the entire forward state trace is zero. That fact alone says little about sensitivity to perturbations of the initial state.

### One fixed pullback, several queries

An output cotangent $$\lambda$$ specifies the scalar query $$L_\lambda=\lambda^\top h_2$$. Its initial-state gradient is

$$
g(\lambda)=\nabla_{h_0}L_\lambda
=A_1^\top A_2(\delta)^\top\lambda
=C_\delta\lambda.
$$

The transpose reverses the forward multiplication order. Since the two factors are symmetric,

$$
C_\delta=A_1A_2(\delta)
=\frac1{16}\begin{pmatrix}
1+\delta&\delta-1\\
2(\delta-1)&2(1+\delta)
\end{pmatrix}.
$$

This small matrix is an exact reusable pullback for the toy recurrence. Forming it once answers any number of cotangent queries. In a large model, useful structure determines whether such materialization is affordable.

Two seeds expose very different responses:

$$
g(\lambda_-)=\begin{pmatrix}1/8\\-1/4\end{pmatrix},
\qquad \lambda_- =\begin{pmatrix}1\\-1\end{pmatrix},
$$

$$
g(\lambda_+)=\begin{pmatrix}\delta/8\\\delta/4\end{pmatrix},
\qquad \lambda_+ =\begin{pmatrix}1\\1\end{pmatrix}.
$$

The plus-direction response is small because $$A_2$$ nearly eliminates that direction. In coordinates, this is cancellation between its positive diagonal and negative off-diagonal entries.

### A one-percent operator error

Choose $$\delta=1/1000$$. Now define a second operator by replacing $$\delta$$ with $$\delta+\varepsilon$$, where $$\varepsilon=1/100$$:

$$
\widehat A_2=A_2(\delta+\varepsilon),\qquad
\widehat A_2-A_2=\frac{\varepsilon}{2}P.
$$

The changed small eigenvalue is $$11/2000$$. The other eigenvalue stays one half, so the perturbed transition is still strictly contractive. Its absolute and relative operator errors are

$$
\lVert\widehat A_2-A_2\rVert_2=\frac1{200},
\qquad
\frac{\lVert\widehat A_2-A_2\rVert_2}{\lVert A_2\rVert_2}
=\frac1{100}.
$$

Both recurrences still produce exactly the same zero forward trace at the chosen input. They are different functions in a neighborhood of that input, and therefore can have different derivatives there.

For the plus seed, the exact and perturbed pullbacks are

$$
g(\lambda_+)=\begin{pmatrix}1/8000\\1/4000\end{pmatrix},
\qquad
\widehat g(\lambda_+)=\begin{pmatrix}11/8000\\11/4000\end{pmatrix}.
$$

Thus $$\widehat g=11g$$ for this query, and

$$
\frac{\lVert\widehat g-g\rVert_2}{\lVert g\rVert_2}
=10=1000\%.
$$

For the minus seed, $$P\lambda_-=0$$. Its gradient stays exactly $$(1/8,-1/4)^\top$$. The same operator perturbation has zero error on this query.

The perturbation is chosen analytically to expose query sensitivity. Its magnitude is not a measurement of CotCache's implementation error.

### The absolute bound remains valid

There is no conflict with contractivity. Directly applying the operator-norm inequality gives

$$
\lVert\widehat g(\lambda)-g(\lambda)\rVert_2
\leq \lVert A_1\rVert_2\,
\lVert\widehat A_2-A_2\rVert_2\,\lVert\lambda\rVert_2
=\frac{\varepsilon}{4}\lVert\lambda\rVert_2.
$$

That is an absolute error certificate. Dividing by the true response introduces its size into the denominator. For the plus seed, exact arithmetic yields

$$
\lVert g(\lambda_+)\rVert_2=\frac{\delta\sqrt5}{8},
\qquad
\lVert\widehat g(\lambda_+)-g(\lambda_+)\rVert_2
=\frac{\varepsilon\sqrt5}{8}.
$$

The relative error is therefore $$\varepsilon/\delta$$. Keeping $$\varepsilon>0$$ fixed and taking $$\delta\downarrow0$$ makes it arbitrarily large, while both transition norms remain one half as long as $$\delta+\varepsilon\leq1$$. Non-expansion of individual factors supplies no uniform lower bound on every query response.

### What I would require from a many-cotangent instrument

The example separates three properties: preserving a forward trace, representing the correct derivative operator, and resolving a particular small derivative accurately. The first does not establish the second. An absolute bound on the second does not automatically establish relative accuracy for the third.

For a numerical derivative instrument, I would use a mixed error criterion such as

$$
\lVert\widehat g-g\rVert_2
\leq \tau_{\mathrm{abs}}+\tau_{\mathrm{rel}}\lVert g\rVert_2,
$$

with the absolute scale tied to the downstream quantity being interpreted. Reporting the response norm alongside the error would distinguish a substantial derivative discrepancy from a large ratio caused by a very small denominator. Deliberate near-cancellation queries would complement typical cotangents.

The paper's numerical claims are architecture- and arithmetic-specific, and its cache has a substantial memory cost. [Sections 6–8](https://arxiv.org/html/2612.15311v1#S6). The toy establishes a conditioning boundary for a fixed transition chain; it supplies neither a floating-point error model nor a runtime estimate for the full engine. In particular, an exact cache of $$C_\delta$$ returns the correct answer for every seed in real arithmetic.

My research takeaway is to separate the efficiency gained by reusing a pullback from the precision needed by each query. Reuse can be mathematically exact, while the consequences of a small implementation perturbation depend strongly on which derivative the workload asks for.

**Source:** Wang and Miller, [arXiv:2612.15311v1](https://arxiv.org/abs/2612.15311v1), especially Equation 3, Proposition 1 and Section 6. The two-dimensional construction and sensitivity calculations above are developed here.

The comic was created with AI.
