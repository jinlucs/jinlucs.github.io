---
layout: post
title: "Rank-One Clients Can Form Full-Rank Momentum"
subtitle: "Why local compressibility does not determine the server's rank budget"
date: 2026-12-18 09:00:00 -0500
permalink: /reading/2026-12-18-rank-one-clients-full-rank-momentum/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.28684v1"
paper_date: "2026-12-17"
comic: "/assets/img/reading/2026-12-18-rank-one-clients-full-rank-momentum.png"
comic_alt: "Four rank-one client matrices average to I4/4, which has rank four. One best rank-two approximation keeps two diagonal entries and has relative Frobenius error 1/sqrt(2), approximately 70.7 percent. A ten-percent error target requires rank four in this example."
description: "An exact four-client example explains separate momentum rank budgets, spectral-tail assumptions, and the role of subspace alignment in federated optimization."
comments: false
social-share: false
author: "Research reading notes"
---

A client can have a very simple momentum matrix while the server receives a difficult matrix to compress. The missing ingredient is the alignment of clients' subspaces. Four rank-one matrices suffice to demonstrate the distinction exactly.

In [FedLiMuon](https://arxiv.org/abs/2612.28684v1), Zijun Ye and Feihu Huang compress client and server momentum with separate rank budgets. The plus variant adds paired-gradient corrections. Model parameters still travel densely; momentum savings do not describe the entire payload. See [Section 4 and Table 1](https://arxiv.org/html/2612.28684v1#S4.SS1).

## Four clients, four independent directions

Consider one synchronization, with four clients and square matrices of dimension four. Let $$e_k$$ be the $$k$$th standard basis vector and set

$$
M_k=e_ke_k^\top,\qquad k=1,2,3,4.
$$

Every client matrix has rank one and Frobenius norm one. Here the Frobenius norm is the square root of the sum of squared entries. A local rank-two approximation retains every client matrix exactly. Their average is

$$
G=\frac14\sum_{k=1}^4 M_k=\frac14I_4.
$$

All four singular values of $$G$$ equal $$1/4$$, so its rank is four. The server has gained directions through aggregation, even though no individual client contains more than one direction.

Let $$[G]_q$$ denote a best approximation of rank at most $$q$$ in Frobenius norm. Truncating the singular values gives

$$
\lVert G-[G]_q\rVert_F^2=\frac{4-q}{16},
\qquad \lVert G\rVert_F^2=\frac14.
$$

The relative norm error is therefore

$$
R_q=\frac{\lVert G-[G]_q\rVert_F}{\lVert G\rVert_F}
=\sqrt{1-\frac q4}.
$$

For $$q=2$$, one best approximation is

$$
\widehat G=\operatorname{diag}(1/4,1/4,0,0).
$$

It has absolute error $$\sqrt2/4$$ and relative error $$1/\sqrt2\approx0.70711$$. The discarded **squared-energy fraction** is $$1/2$$; the relative **norm error** is approximately **70.7%**. Those quantities should not be interchanged. Tied singular values make the best retained subspace nonunique, but every best rank-two choice has the same error.

If the allowed relative norm error is 10%, then

$$
R_q\le0.10
\quad\Longleftrightarrow\quad
q\ge4(1-0.10^2)=3.96.
$$

An integer rank budget must therefore be four. Even the ideal best approximation cannot satisfy this tolerance with a strict rank reduction.

![Four rank-one client matrices form a rank-four average; keeping two directions gives 70.7 percent relative Frobenius error, and a ten-percent target requires all four directions.](/assets/img/reading/2026-12-18-rank-one-clients-full-rank-momentum.png)

The panels follow one synchronization: exact local compression, aggregation, ideal server truncation, and an error-budget calculation. The final rank-four choice is the geometric answer to that tolerance question.

## The control experiment is alignment

Change only the directions: let all four clients hold $$M_k=e_1e_1^\top$$. Each client still has rank one and norm one. Now their average is $$e_1e_1^\top$$, and a server rank-two budget is exact.

Thus identical local ranks and local norms can coexist with either zero or 70.7% server compression error. Measuring local ranks alone cannot distinguish these cases.

More generally, take $$d$$ clients with $$M_k=e_ke_k^\top$$. Their average is $$I_d/d$$, and

$$
\lVert G\rVert_F=\frac1{\sqrt d},
\qquad
R_q=\sqrt{1-\frac qd}.
$$

For a tolerance $$0\le\zeta<1$$, the smallest admissible integer rank is

$$
q_{\min}=\left\lceil d(1-\zeta^2)\right\rceil.
$$

This lower bound applies to every rank-constrained output, including randomized approximations. It is not a lower bound for arbitrary communication schemes: an identity matrix has a very short structured description. The four-dimensional example also illustrates geometry rather than practical factor-storage savings; rank-two factors need not occupy less space than this tiny dense matrix.

## Put the theorem's compression condition into the example

The exact-SVD plus result assumes smooth local losses, a lower-bounded global objective, unbiased bounded-variance gradients, bounded heterogeneity and mean-squared smoothness. [Lemma A.1](https://arxiv.org/html/2612.28684v1#A1.Thmtheorem1) imposes uniform positive client/server relative-tail bounds and fresh independent Gaussian sketches. Each rank budget and oversampling count is at least two; their sum is at most $$d$$. With local/server ranks $$\widehat r_2,\widehat r_1$$ and oversampling $$s_2,s_1$$, define

$$
\gamma_2=\theta_2\sqrt{1+\frac{\widehat r_2}{s_2-1}},
\qquad
\gamma_1=\gamma_2+\theta_1\sqrt{1+\frac{\widehat r_1}{s_1-1}}.
$$

Here $$\theta_1$$ bounds the server tail. [Theorem 5.3](https://arxiv.org/html/2612.28684v1#S5.Thmtheorem3) requires, for momentum coefficient $$\beta$$, synchronization period $$\tau$$ and auxiliary batch size $$B$$,

$$
\gamma_1\le\frac\beta{16\sqrt d},
\qquad
\gamma_2\le\frac\beta{48\sqrt d},
\qquad 0<\beta<1,\quad\beta\tau\le1,\quad B=\tau.
$$

For our four-client snapshot, local and server target ranks of two with oversampling two meet the rank-domain requirements. Actual local error is zero; it admits arbitrarily small positive tail bounds. The server is different: any valid upper bound must satisfy $$\theta_1\ge1/\sqrt2$$.

For the general flat-spectrum construction, writing the server target rank as $$q$$, we have

$$
\gamma_1\ge\theta_1\ge\sqrt{1-\frac qd}.
$$

Combining this lower bound with the stated sufficient condition yields a necessary compatibility test:

$$
\sqrt{1-\frac qd}\le\frac\beta{16\sqrt d}
\quad\Longrightarrow\quad
d-q\le\frac{\beta^2}{256}<1.
$$

For every integer $$q<d$$, the left side is at least one. Consequently, **strict server truncation of this flat aggregate cannot satisfy that sufficient condition**. In dimension four, the source-domain choice $$q=2$$ already fails it by a wide margin. Choosing full rank resolves the approximation error, but lies outside the lemma's strict low-rank rank-plus-oversampling domain.

This does not prove that the algorithm fails. It identifies a snapshot excluded by the theorem's compressibility requirements. The paper explicitly acknowledges aggregate rank growth after Lemma A.1 and restricts fixed-compression rate claims to admissible horizons in [Remark 5.4 and Appendix C.3](https://arxiv.org/html/2612.28684v1#A3.Thmtheorem3).

## Smooth objectives can still produce the same geometry

The matrices above can be gradients of benign deterministic losses. Define

$$
f_k(W)=\frac12\lVert W\rVert_F^2+\langle M_k,W\rangle,
\qquad
F(W)=\frac1d\sum_{k=1}^d f_k(W).
$$

Each gradient is $$\nabla f_k(W)=W+M_k$$, so the gradient at zero equals our client matrix. Every loss is 1-smooth, stochastic variance is zero, and the squared gradient heterogeneity is constant:

$$
\frac1d\sum_{k=1}^d
\lVert\nabla f_k(W)-\nabla F(W)\rVert_F^2
=1-\frac1d.
$$

Completing the square gives

$$
F(W)=\frac12\lVert W+G\rVert_F^2
-\frac12\lVert G\rVert_F^2,
\qquad W^*=-G.
$$

As a separate ordinary-gradient diagnostic, a step of size one from zero using the full gradient reaches $$W^*$$. Using a best rank-$$q$$ approximation instead gives $$W_q=-[G]_q$$ and

$$
F(W_q)-F(W^*)
=\frac12\lVert G-[G]_q\rVert_F^2
=\frac{d-q}{2d^2}.
$$

For $$d=4,q=2$$, the gap is $$1/16$$, while squared heterogeneity is $$3/4$$. These values describe an ordinary-gradient step. The calculation does not analyze a complete Muon momentum trajectory. The point is that standard smoothness and heterogeneity bounds do not force a rapidly decaying server spectrum.

## What I would measure next

For federated optimization, I would prioritize the server's **post-aggregation spectral tail** alongside clients' local tails. The aligned and orthogonal constructions predict very different server requirements under identical local rank statistics. A controlled interpolation between these cases would separate the effect of subspace overlap from client count and gradient magnitude.

An adaptive server budget could select the smallest rank whose measured relative tail meets a chosen tolerance, then report that rank together with total transmitted bytes, including model parameters. The tolerance would be an engineering choice; the theorem's conditions would still require a separate check across the actual trajectory.

The research opportunity is to connect subspace alignment to a usable rank policy. A fixed local budget supplies too little information to justify a fixed server budget. An informative evaluation would compare that policy with a server-tail-based policy at equal total communication, recording both optimization quality and how often the prescribed tail tolerance is violated.

The comic was created with AI.
