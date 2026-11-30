---
layout: post
title: "Three Shuffled Bits and an Exact Privacy Curve"
subtitle: "A finite calculation exposes a changing worst case and a nearly exact clone bound"
description: "Three randomized reports give an exactly solvable privacy profile. The worst neighboring datasets change with epsilon, while a random-allocation certificate misses the exact answer by only one over 576 at epsilon log two."
date: 2026-11-30 09:00:00 -0500
permalink: /reading/2026-11-30-three-shuffled-bits/
categories: [paper-analysis]
mathjax: true
source_url: https://arxiv.org/html/2611.37850v1
paper_date: "2026-11-27"
comic: /assets/img/reading/2026-11-30-three-shuffled-bits.png
comic_alt: "Four panels randomize three bits with truth probability three quarters, hide their labels, compute the exact shuffled delta nine over sixty-four at epsilon log two, and compare it with the unshuffled delta one quarter. Pure privacy still requires epsilon log three."
author: "Research reading notes"
comments: false
social-share: false
---

Three shuffled reports are enough to see privacy improve, a worst case change, and an upper bound almost meet the exact answer.

Feldman and Shenfeld's [*Privacy Amplification by Shuffling via Random Allocation among Clones*](https://arxiv.org/abs/2611.37850v1), first public November 27, reduces shuffling to random allocation among reference-distribution reports ([Theorem 3.1](https://arxiv.org/html/2611.37850v1#S3.Thmtheorem1)). The following finite example and exact curve are my calculation.

### An experiment with four possible counts

Take three input bits. Independently report each bit correctly with probability $$3/4$$ and flip it otherwise. Uniformly permute the three reports and release that ordered list. Neighboring datasets differ in exactly one input bit: this is replacement adjacency.

Let $$m$$ be the number of input ones and $$K$$ the number of reported ones. Given $$K$$, the released order is uniform and independent of the inputs. Consequently, keeping only $$K$$ loses no distinguishing information.

Write $$p_m(k)=\Pr(K=k\mid m)$$. The generating polynomial is

$$
G_m(z)=\left(\frac{3+z}{4}\right)^{3-m}
       \left(\frac{1+3z}{4}\right)^m.
$$

Its coefficients, in count order $$k=0,1,2,3$$, give

$$
\begin{aligned}
64p_0&=(27,27,9,1),\\
64p_1&=(9,33,19,3),\\
64p_2&=(3,19,33,9),\\
64p_3&=(1,9,27,27).
\end{aligned}
$$

For example, with one input one, zero reported ones has probability $$(3/4)^2(1/4)=9/64$$. The coefficient for one reported one is $$27/64+6/64=33/64$$. Each row sums to one, and complementing every bit reverses the rows and count order.

### Compute the whole curve

For $$\alpha=e^\varepsilon\geq1$$, define the hockey-stick divergence

$$
H_\alpha(p\Vert q)=\sum_k[p(k)-\alpha q(k)]_+,
\qquad [u]_+=\max(u,0).
$$

It equals the largest excess $$p(E)-\alpha q(E)$$ over output events $$E$$. The smallest valid differential-privacy parameter $$\delta$$ is therefore

$$
\delta_{\rm sh}(\varepsilon)
=\max_{m=0,1,2}\max\{H_\alpha(p_m\Vert p_{m+1}),
                         H_\alpha(p_{m+1}\Vert p_m)\}.
$$

The extreme pair supplies

$$
\begin{aligned}
A(\alpha)&=H_\alpha(p_0\Vert p_1)=\frac{(27-9\alpha)_+}{64},\\
C(\alpha)&=H_\alpha(p_1\Vert p_0)\\
&=\frac{(33-27\alpha)_++(19-9\alpha)_++(3-\alpha)_+}{64}.
\end{aligned}
$$

Splitting at $$\alpha=11/9$$ and $$19/9$$ shows $$C\leq A$$ for $$1\leq\alpha\leq3$$; both vanish thereafter. Reflection handles the pair $$p_2,p_3$$.

For the middle pair, reflection instead makes the two directions equal:

$$
B(\alpha)=H_\alpha(p_1\Vert p_2)
=H_\alpha(p_2\Vert p_1)
=\frac{(33-19\alpha)_++(9-3\alpha)_+}{64}.
$$

Before $$\alpha=33/19$$, subtracting gives $$B-A=(15-13\alpha)/64$$. After that threshold and before three, $$B=3(3-\alpha)/64$$ while $$A=9(3-\alpha)/64$$. Hence the exact answer is

$$
\boxed{
\delta_{\rm sh}(\varepsilon)=
\begin{cases}
(42-22e^\varepsilon)/64,&1\leq e^\varepsilon\leq15/13,\\
(27-9e^\varepsilon)/64,&15/13\leq e^\varepsilon\leq3,\\
0,&e^\varepsilon\geq3.
\end{cases}}
$$

The middle pair is worst at $$\varepsilon=0$$, where $$\delta=5/16$$. Beyond $$\varepsilon=\ln(15/13)$$, the extreme pair takes over. A single preselected neighboring pair would miss part of the privacy curve.

### What exactly improves at log two?

Set $$\varepsilon=\ln2$$. The event $$E=\{K=0\}$$ attains

$$
p_0(E)-2p_1(E)=\frac{27}{64}-2\frac9{64}
=\boxed{\frac9{64}}.
$$

The reverse direction gives $$C(2)=1/32$$; the middle pair gives $$B(2)=3/64$$. Thus $$9/64=0.140625$$ is the global value, including every neighboring pair and both directions.

Without shuffling, the unchanged labeled reports factor out. A single changed bit gives

$$
\delta_{\rm labeled}(\varepsilon)
=\frac{(3-e^\varepsilon)_+}{4},
\qquad \delta_{\rm labeled}(\ln2)=\frac14.
$$

Shuffling reduces this approximate-privacy parameter from $$1/4$$ to $$9/64$$. The pure-privacy endpoint stays $$\varepsilon=\ln3$$: the all-ones output has probability ratio $$p_1(3)/p_0(3)=3$$. Its rarity does not reduce that ratio. Also, $$\delta$$ measures an excess probability, not simply the probability of that output.

### Measure the clone certificate against the exact answer

The paper's [neighbor-reference bound, Lemma B.3](https://arxiv.org/html/2611.37850v1#A2.Thmtheorem3), handles replacement adjacency. For this example choose $$Q=(3/4,1/4)$$ and $$P=(1/4,3/4)$$, in report order zero, one. Since

$$
P=\frac13Q+\frac23\operatorname{Dirac}_1,
$$

each common report admits a reference component of weight $$1/3$$. Including the distinguished report, the hidden allocation size is $$J=1+\operatorname{Bin}(2,1/3)$$, with weights $$(4/9,4/9,1/9)$$. Revealing residual reports gives an upper bound.

Here are the allocation calculations at $$\alpha=2$$. Let $$\bar P_j$$ mean one uniformly placed $$P$$ report among $$j-1$$ independent $$Q$$ reports, and let $$Q^j$$ mean all reference reports. Direct enumeration gives

$$
\begin{aligned}
\bigl(H_2(\bar P_j\Vert Q^j)\bigr)_{j=1}^3
   &=(1/4,1/16,1/32),\\
\bigl(H_2(Q^j\Vert\bar P_j)\bigr)_{j=1}^3
   &=(1/4,3/16,9/64).
\end{aligned}
$$

For instance, at $$j=2$$ the count vectors are $$(3,10,3)/16$$ and $$(9,6,1)/16$$. Weighting the two displayed triples gives $$41/288$$ and $$121/576$$.

Output complementation swaps $$P,Q$$, so the same pair dominates either ordered local neighbor. Lemma B.3 allows the smaller directional sum by choosing the neighbor reference separately for each ordered comparison. Consequently,

$$
\delta_{\rm sh}(\ln2)
\leq\min\left\{\frac{41}{288},\frac{121}{576}\right\}
=\frac{41}{288}
=\frac9{64}+\frac1{576}.
$$

The certificate's relative gap is just $$1/81$$ in this example. Taking the larger sum would discard a useful part of the replacement argument.

### Research judgment

The exact count calculation isolates two questions: which datasets are worst, and how much information the proof reveals. Both matter even with three reports. Here the clone certificate costs only $$1/576$$, while selecting the wrong neighboring pair changes the answer itself.

This makes the toy useful for testing an accountant's adjacency convention, directional handling, and envelope across neighboring datasets. It says nothing quantitative about Gaussian training noise. The paper's Gaussian asymptotic equivalence needs noise and tail conditions ([Theorem 4.1](https://arxiv.org/html/2611.37850v1#S4.Thmtheorem1)); it is not unconditional.

![Four panels show three randomized bits, hidden report labels, the exact excess probability nine over sixty-four at epsilon log two, and the comparison with labeled reports.](/assets/img/reading/2026-11-30-three-shuffled-bits.png)

The comic was created with AI.
