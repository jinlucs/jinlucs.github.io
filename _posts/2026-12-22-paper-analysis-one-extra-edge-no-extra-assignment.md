---
layout: post
title: "One Extra Edge, No Extra Assignment"
subtitle: "A matching graph can grow and become connected without gaining a single valid prediction."
date: 2026-12-22 09:00:00 -0500
permalink: /reading/2026-12-22-one-extra-edge-no-extra-assignment/
categories: [paper-analysis]
mathjax: true
source_url: "https://arxiv.org/abs/2612.34712v1"
paper_date: "2026-12-21"
comic: "/assets/img/reading/2026-12-22-one-extra-edge-no-extra-assignment.png"
comic_alt: "Four panels calibrate a cutoff of eight, show nine retained edges in a four-item matching graph, rule out a bridge because two remaining rows share one available column, and remove it to reveal two choice blocks with four assignments."
description: "An exact four-item example separates retained edges, feasible partners and complete-assignment coverage in conformal prediction for permutations."
comments: false
social-share: false
author: "Research reading notes"
---

A graph can gain an edge, merge two components, and still describe exactly the same possible assignments. That is the puzzle in today's four-item example.

[Eisenberg, Lindenbaum and Goldberger](https://arxiv.org/abs/2612.34712v1) represent conformal prediction sets for permutations as perfect matchings of thresholded graphs. Their bottleneck score makes the representation exact; their discussion distinguishes retained edges from globally feasible partners. The example below explores why that distinction matters.

![Four-panel mathematical comic showing calibration, an unusable bridge and two independent matching-choice blocks.](/assets/img/reading/2026-12-22-one-extra-edge-no-extra-assignment.png)

## Build a four-item prediction set

Suppose we must assign four rows to four columns, using every column exactly once. Write a complete assignment as a permutation $$\pi$$, where $$\pi(i)$$ is the column chosen by row $$i$$. For this example, choose the following edge costs, with smaller values better:

$$
C=\begin{pmatrix}
1&2&10&10\\
2&1&8&10\\
10&10&1&2\\
10&10&2&1
\end{pmatrix}.
$$

These are unnormalized costs, not probabilities. Define an assignment's score to be its worst selected cost:

$$
S(\pi)=\max_{1\leq i\leq4}C_{i,\pi(i)}.
$$

For example, $$S(1,2,3,4)=1$$, while $$S(2,1,3,4)=2$$. To accept an assignment at cutoff $$t$$, require $$S(\pi)\leq t$$. Since a maximum is below a cutoff exactly when every term is below it, we can instead retain edges with $$C_{ij}\leq t$$ and find their perfect matchings:

$$
E_t=\{(i,j):C_{ij}\leq t\},\qquad
\mathcal C_t=\{\pi:S(\pi)\leq t\}=\mathcal M(E_t).
$$

Here $$\mathcal M(E)$$ means the set of one-to-one complete assignments using only edges in $$E$$. Requiring a perfect matching prevents two rows from independently choosing the same column.

## Calibrate a cutoff, not a posterior

Suppose nine held-out calibration examples have realized worst-true-edge scores $$1,2,3,4,5,6,7,8,9$$. At $$\alpha=1/5$$, split conformal selects

$$
k=\left\lceil(m+1)(1-\alpha)\right\rceil
=\left\lceil10\cdot\frac45\right\rceil=8,
\qquad q=S_{(8)}=8.
$$

The paper's guarantee assumes exchangeable calibration and test examples and a fixed, calibration-independent matcher. Its quantile uses $$q=+\infty$$ if $$k>m$$. Under these conditions,

$$
\Pr\{\Pi_{m+1}\in\mathcal C_q(X_{m+1})\}\geq1-\alpha.
$$

Coverage is marginal over calibration and the new example; ties may be conservative. It is not conditional coverage for one graph or a posterior over its assignments. [Proposition 1 and Appendix H](https://arxiv.org/html/2612.34712v1#Thmproposition1).

The nine illustrative scores merely explain how a realized cutoff arises. They do not tell us the ground truth of the particular cost matrix above. In particular, counting four accepted assignments would not justify assigning probability $$1/4$$ to each.

## Nine edges, four assignments

At $$q=8$$, the binary adjacency matrix is

$$
A_8=\begin{pmatrix}
1&1&0&0\\
1&1&1&0\\
0&0&1&1\\
0&0&1&1
\end{pmatrix}.
$$

Eight edges form two complete two-by-two blocks. The ninth, $$(2,3)$$, joins them. Including all row and column vertices, this raw graph is connected.

Try forcing row 2 to column 3. Rows 3 and 4 originally had only columns 3 and 4 available. Once column 3 is occupied, both must use column 4. Two rows cannot share one column in a permutation. In Hall's matching condition, this is a two-row subset with just one remaining neighbor. Thus the bridge survives thresholding but belongs to no perfect matching.

The complete accepted assignments, written as four column choices in row order, are exactly

$$
(1,2,3,4),\quad(1,2,4,3),\quad
(2,1,3,4),\quad(2,1,4,3).
$$

Row 2 has three local neighbors, $$\{1,2,3\}$$, but only two feasible partners, $$\{1,2\}$$. An interface that highlights all three as equally available options would include a choice that cannot be completed.

## Delete the bridge and expose the choices

Remove only $$(2,3)$$. The resulting eight-edge graph has two components. In each component, we can keep the two diagonal edges or swap the two columns. Their Cartesian product therefore has

$$
2!\cdot2!=4
$$

members: precisely the four assignments already listed. The two components encode independent combinatorial choices. We have introduced no probability distribution, so this says nothing about statistical independence.

Why is pruning safe here? Every accepted assignment avoids the bridge, so it survives deletion. Conversely, deletion cannot introduce an assignment. These two inclusions prove equality of the accepted sets. Consequently, for any proposed ground truth $$\pi_{\mathrm{true}}$$,

$$
\mathbf1\{\pi_{\mathrm{true}}\in\mathcal M(E_8)\}
=\mathbf1\{\pi_{\mathrm{true}}\in\mathcal M(E_8\setminus\{(2,3)\})\}.
$$

This is equality of membership events, not just equality of average coverage. Removing an edge that actually belongs to an accepted matching would require a different argument. For instance, deleting $$(1,1)$$ from our graph would remove the first two listed assignments and could remove the truth.

## A local cost of eight hides a complete cost of ten

We can quantify the bridge's obstruction by asking for the best complete score subject to using it:

$$
b_{23}=\min_{\pi:\pi(2)=3}\max_i C_{i,\pi(i)}.
$$

Forcing a row from the first block into the second leaves only one first-block row to fill two first-block columns. Some row from the second block must cross back. Every reverse crossing has cost 10, so $$b_{23}\geq10$$. The assignment $$(1,3,2,4)$$ has selected costs $$1,8,10,1$$ and attains that bound. Therefore

$$
C_{23}=8,\qquad b_{23}=10.
$$

The bridge is cheap in isolation but expensive in every completion. This constrained minimum is the paper's canonical edge-score construction. Its every-threshold representation theorem specifically requires bottleneck structure. [Theorem 1 and Appendix F](https://arxiv.org/html/2612.34712v1#A6).

Our whole threshold sweep can now be checked directly:

- Below 1, the prediction set is empty.
- From 1 up to, but excluding, 2, only the identity is accepted.
- From 2 up to, but excluding, 10, the same four assignments are accepted. At 8 the bridge appears, but adds no assignment.
- At 10 and above, all sixteen edges and all $$4!=24$$ permutations are accepted.

Thus connectedness of the raw graph changes at a threshold where uncertainty over valid assignments does not change at all. The raw component description remains correct, but unnecessarily bundles four choices together. Removing the unusable bridge reveals two smaller choice blocks.

## What I would measure

The paper reports about 79 edges representing a median $$24^5=7{,}962{,}624$$ assignments in its five-block sorting experiment. This illustrates why representation size and prediction-set cardinality are separate quantities. [Table 3](https://arxiv.org/html/2612.34712v1#S6.SS2).

For an interactive matching tool, I would report raw edge count, feasible edge count, and component sizes before and after pruning. Here the counts are nine versus eight edges and one versus two components, while assignment cardinality stays four. A component merge alone is weak evidence that the user's choices have become more globally coupled.

I would also test queries rather than treating a compact image as sufficient evidence of usefulness. Can a proposed partner extend to a complete assignment? Which other choices become forced? How many rows must the user consider together? In this example, trying the bridge gives a concise impossibility certificate: rows 3 and 4 would compete for column 4.

The cutoff remains consequential. Raising it to 10 makes every assignment admissible, eliminating this graph's ability to discriminate. Lowering it to 1 leaves a single answer, but excludes any true swap. Neither a sparse graph nor a small accepted set alone establishes reliability.

Finally, I would audit coverage by assignment size and difficulty when those groups matter to the application. An average guarantee cannot by itself imply a guarantee in every subgroup. Changes to a matcher or the sampling distribution can invalidate an exchangeable-rank argument; preserving a previously chosen threshold is not enough to establish that its assumptions still hold.

My research judgment is that the strongest interface combines a calibrated set with feasible-partner queries and a useful decomposition of choices. Our extra edge contributes nothing to that set, yet substantially changes its first visual impression. Showing the alternatives a user can actually complete is the more informative summary.

### Source

Ran Eisenberg, Ofir Lindenbaum and Jacob Goldberger, [Conformal Prediction Sets for Permutations as Bipartite Matching Graphs, arXiv:2612.34712v1](https://arxiv.org/abs/2612.34712v1), submitted December 21, 2026. [Full text](https://arxiv.org/html/2612.34712v1) · [PDF](https://arxiv.org/pdf/2612.34712v1).

The comic was created with AI.
