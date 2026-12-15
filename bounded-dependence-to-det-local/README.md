# From bounded dependence to det-LOCAL

## Context

We compare bounded dependence, quantum LOCAL, and classical LOCAL for locally checkable labeling (LCL) problems. The main question: when can a bounded dependence distribution over LCL solutions be turned into a fast deterministic LOCAL algorithm?

Graph family: bounded-degree graphs. 

## New results

**Previous work.** In a [SODA 2026 paper](https://arxiv.org/abs/2504.05191v2) there is a statement proving that, for LCLs, bounded-dependence complexity $T$ implies det-LOCAL complexity $O(\sqrt{nT}\ \mathrm{polylog}\ n)$. Since bounded-dep is stronger than quantum-LOCAL, the same reduction holds for quantum-LOCAL as well.

We point out that the Assouad--Nagata dimension (abbreviated as AN-dimension) of the class gives very good insight on whether or not this can be improved.

**Reductions.**

- For graph classes of AN-dimension 1 (e.g., tree-like), bounded-dep complexity $T$ implies det-LOCAL complexity $T\cdot\mathrm{polylog}\ n$ (where the exponent of the polylog depends on the specific graph class).
- As a minor result, we get that for graphs of treewidth less than $\mathrm{tw}$, bounded-dep complexity $T$ implies det-LOCAL complexity $T\cdot\mathrm{tw}\cdot\mathrm{polylog}\ n$ (where the exponent of the polylog is an absolute constant).

**Separations.** However, this does not extend to higher AN-dimensions.

- There is a promise-free LCL with bounded-dep complexity $O(\log^4 n)$ and quantum-LOCAL complexity $\Theta(\sqrt n)$ (the lower bound graph can be found in a graph class that has AN-dimension 2, i.e., grid-like).
- The same separation holds between bounded-dep and det-LOCAL, as quantum-LOCAL is stronger.
- Note that this is the first separation between bounded-dep and quantum-LOCAL, for LCLs!
- Note that this separation holds between LOCAL and all stronger models (non-signaling, online-LOCAL). Hence, the SODA 2026 reduction is essentially tight.

**Other result.** In the meanwhile, we also found a separation between quantum-LOCAL and classical LOCAL. There is a promise-free LCL that has quantum-LOCAL complexity 2 and classical LOCAL (det or randomized) complexity $\Omega(n^{1/3})$.
Note that this separation holds also for all stronger models: bounded-dep, non-signaling, online-LOCAL.


## Prior work and comparison

[Balliu et al.](https://arxiv.org/abs/2504.05191v2) give a general deterministic simulation in $\widetilde O(\sqrt{nT})$ rounds, with success strictly greater than $1-1/n$. The write-up proves this bound again, also at success exactly $1-1/n$. The dimension-one and treewidth results replace the $\sqrt n$ factor by a polylogarithmic factor. Balliu et al. also show that quantum LOCAL can be faster than randomized LOCAL. Our new lower bound makes this gap polynomial, and allows shared randomness.

[d'Amore and Lievonen](https://arxiv.org/abs/2608.16854v1) obtain an $O(\log n)$ deterministic bound on trees from subpolynomial bounded dependence. Our translation applies beyond trees, and improves the dependency in $T$, but at the cost of an extra $\mathrm{polylog}\ n$ factor.

## Documents

- [AI-generated write-up](writeup.pdf)
- [LaTeX source](writeup.tex)

## Discovered by

ChatGPT Astra 6 and 6.3.

## Communicated by

Francesco D'Amore and Timothé Picavet.

## Confidence

Partly **H**. We read, verified and understood the proof of the reduction.

## Assigned to

Francesco D'Amore and Timothé Picavet. We are in the process of writing it up properly.
