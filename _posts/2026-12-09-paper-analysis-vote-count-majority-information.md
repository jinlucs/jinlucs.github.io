---
layout: post
title: "The Vote Count Reveals More Than the Majority"
subtitle: "Three fair votes give equal guessing accuracy but different posterior probabilities and prediction errors"
description: "An exact three-vote calculation separates majority-only disclosure from revealing the sum. Best guessing accuracy stays at three quarters, while the count lowers binary probability-prediction error by one forty-eighth."
date: 2026-12-09 09:00:00 -0500
permalink: /reading/2026-12-09-vote-count-majority-information/
categories: [paper-analysis]
tags: [federated-learning, secure-aggregation, privacy]
mathjax: true
source_url: https://arxiv.org/html/2612.13095v1
paper_date: "2026-12-08"
comic: /assets/img/reading/2026-12-09-vote-count-majority-information.png
comic_alt: "Four panels compare a positive majority's four possible vote patterns, posteriors from exact counts, identical best guessing accuracy of three quarters, and binary probability-prediction errors of three sixteenths versus one sixth."
author: "Research reading notes"
comments: false
social-share: false
---

A secure sum and a secure majority reveal different functions of the same votes. The distinction matters for federated sign aggregation: the learner may need only a direction, while the vote margin carries additional information. A three-vote example shows why a single attack-accuracy metric can miss that difference.

Joo et al.'s [*End-to-End Secure Aggregation for Lightweight signSGD Federated Learning*](https://arxiv.org/abs/2612.13095v1), first public December 8, evaluates majority-vote polynomials on secret shares and reconstructs the final sign. Its privacy claim assumes private channels, fresh preprocessing and a semi-honest coalition satisfying $$t<\min(n/2,n/K)$$, where $$n$$ counts users, $$t$$ bounds colluders and $$K$$ bounds multiplication-group size. Its decoding guarantee covers bounded errors and erasures after input sharing. See [Sections 3–5](https://arxiv.org/html/2612.13095v1#S3) and [Appendix E](https://arxiv.org/html/2612.13095v1#A5).

The original calculation below concerns the information in the permitted output itself. It uses independent fair votes, one coordinate and one round, with an observer who knows no individual vote.

![Four-panel comic: observing a positive majority leaves four equiprobable vote patterns and a three-quarter posterior for the first vote. The exact count distinguishes unanimity from a two-to-one split. Best guessing accuracy remains three quarters, but binary squared prediction error falls from three sixteenths to one sixth.](/assets/img/reading/2026-12-09-vote-count-majority-information.png)

*Equal guessing accuracy can conceal a difference in what the observer learns.*

### Four possible worlds behind one positive majority

Let $$V_1,V_2,V_3$$ be independent, each equally likely to be $$+1$$ or $$-1$$. Define the sum and majority as

$$
S=V_1+V_2+V_3,\qquad M=\operatorname{sign}(S).
$$

There are eight equally likely vote vectors and no ties. Given $$M=+1$$, exactly four remain:

$$
(+,+,+),\quad (+,+,-),\quad (+,-,+),\quad (-,+,+).
$$

Each has conditional probability $$1/4$$. The first voter is positive in three of them, so

$$
\Pr(V_1=+1\mid M=+1)=\frac34.
$$

Thus even an ideal majority-only output reveals something about a particular voter: the prior probability was one half. By symmetry, the posterior is $$1/4$$ when the majority is negative.

Now reveal the exact sum. If $$S=3$$, all voters are positive. If $$S=1$$, the last three vectors in the displayed list remain, and the first voter is positive in two of them:

$$
\Pr(V_1=+1\mid S=3)=1,\qquad
\Pr(V_1=+1\mid S=1)=\frac23.
$$

More generally, exchangeability gives

$$
\Pr(V_1=+1\mid S=s)=\frac{3+s}{6},
\qquad s\in\{-3,-1,1,3\}.
$$

The sum identifies whether the majority is unanimous. The majority bit alone hides that distinction.

### Why the best guessing accuracy is nevertheless identical

Suppose the observer must guess the first vote under zero-one loss. For any disclosed statistic $$Z$$, the best average accuracy is

$$
A(Z)=\mathbb E\!\left[\max\{p_Z,1-p_Z\}\right],
\qquad p_Z=\Pr(V_1=+1\mid Z).
$$

With only $$M$$, the optimal guess is the majority sign, and $$A(M)=3/4$$.

With $$S$$, the same guess remains optimal. Unanimous sums have total probability $$1/4$$ and give perfect certainty. Split votes have probability $$3/4$$ and give confidence $$2/3$$ in the majority direction. Therefore

$$
A(S)=\frac14\cdot1+\frac34\cdot\frac23
=\frac34=A(M).
$$

The extra disclosure changes the confidence but never which vote is the more likely one. An accuracy-only evaluation would report no improvement for the optimal attacker in this example.

### Probability forecasts expose the difference exactly

Let $$B=\mathbf 1\{V_1=+1\}$$. Instead of a hard guess, require a probability forecast $$a$$ and measure the binary squared error $$(B-a)^2$$. This is the single-component convention; there is no sum over two class coordinates.

Conditional on a disclosure with posterior $$p$$, completing the square yields

$$
\mathbb E[(B-a)^2\mid Z]
=p(1-p)+(a-p)^2.
$$

The optimal forecast is $$a=p$$, with remaining error $$p(1-p)$$. For majority-only disclosure, either posterior gives

$$
R(M)=\frac34\frac14=\frac3{16}.
$$

For count disclosure, unanimous cases have zero uncertainty; split cases have posterior $$2/3$$ or $$1/3$$. Hence

$$
R(S)=\frac14\cdot0+\frac34\cdot\frac23\frac13
=\frac16.
$$

The exact improvement is

$$
R(M)-R(S)=\frac3{16}-\frac16=\frac1{48}.
$$

That gain has a direct variance interpretation. Given a positive majority, the count-dependent posterior equals one with probability $$1/4$$ and two thirds with probability $$3/4$$. Its mean is three quarters, and

$$
\operatorname{Var}(p_S\mid M=+1)
=\frac14\left(1-\frac34\right)^2
+\frac34\left(\frac23-\frac34\right)^2
=\frac1{48}.
$$

The negative-majority case is symmetric. The reduction in optimal squared prediction error is exactly the additional variation in the posterior that the count makes visible.

Shannon information gives the same ordering. With binary entropy $$h_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$,

$$
H(B\mid M)=h_2(3/4)\approx0.811278,
\qquad H(B\mid S)=\frac34h_2(2/3)\approx0.688722.
$$

The count supplies about $$0.122556$$ additional bits about this one vote beyond the majority. These numbers depend on the fair, independent prior; they are not universal leakage constants.

### Compute the required output without opening the count

For three signs, the majority has the polynomial identity

$$
M=\frac{V_1+V_2+V_3-V_1V_2V_3}{2}.
$$

One way to derive it is to seek an odd symmetric form $$aS+bV_1V_2V_3$$. Unanimous positive votes require $$3a+b=1$$; two positive votes require $$a-b=1$$. Solving gives $$a=1/2,b=-1/2$$, and sign reversal checks the negative cases.

This identity explains how a nonlinear decision can be expressed through arithmetic. Secure evaluation still requires a protocol that hides the products and sums along the way. Opening $$S$$ and then publishing its sign cannot retract the count already disclosed.

The paper's [Appendix E](https://arxiv.org/html/2612.13095v1#A5) conditions its simulator on coalition inputs and the final output. Output-derived inference, including the three-quarter posterior here, remains permitted.

### Exact output privacy and differential privacy ask different questions

The distinction is particularly sharp for neighboring vote vectors. Change just the second voter between $$(+,+,-)$$ and $$(+,-,-)$$. Their deterministic majority outputs differ.

For the event “output is positive,” the two probabilities are one and zero. An input differential-privacy inequality would require

$$
1\leq e^{\varepsilon}\cdot0+\delta=\delta.
$$

Thus deterministic exact majority cannot satisfy this neighboring-vote guarantee with finite $$\varepsilon$$ and $$\delta<1$$. Hiding the computation's intermediate values preserves its specified functionality; it does not remove the functionality's inherent dependence on a pivotal vote.

### What I would measure in a federated deployment

My research judgment is to specify the released function before measuring privacy. For a learner that needs only the majority direction, disclosing the count creates an avoidable extra inference channel. The toy also shows why attack accuracy should be accompanied by posterior-sensitive scores: zero-one decisions can stay fixed while confidence becomes more informative.

The paper's guarantee is per round; changing participant sets across rounds is outside its trajectory-level privacy claim. Share-error correction also does not repair a client's deliberately poisoned input. [Conclusion](https://arxiv.org/html/2612.13095v1#S7).

For an actual deployment, I would study correlated votes and the observer's side information, including any known client votes and previous outputs. The fair-coin calculation isolates one mechanism, while those additional conditions determine the posterior in use. Repeated majority queries can reveal more than a single output, so the release policy deserves analysis alongside the cryptographic computation.

**Source:** Joo et al., [arXiv:2612.13095v1](https://arxiv.org/abs/2612.13095v1), particularly Sections 3–5 and Appendices E and F.5. The finite probability calculations and metric comparison above are developed here.

The comic was created with AI.
