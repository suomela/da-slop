# From bounded dependence to det-LOCAL
When can we turn a bounded-dependent distribution or a quantum LOCAL algorithm for an LCL into a fast deterministic LOCAL algorithm? We study how the simulation overhead differs between these two models.

On bounded-degree graphs, the first polynomial overhead appears in **Assouad–Nagata (AN) dimension two** for bounded dependence versus quantum LOCAL and in **dimension three** for quantum versus classical LOCAL (deterministic and randomized).

## Worst overhead by dimension

Each row gives the worst overhead across classes of AN dimension at most $d$ when the model on the left takes at most polylogarithmic time.

| $d$ | Bounded dependence → quantum | Quantum → classical | Bounded dependence → classical |
| --- | --- | --- | --- |
| 0 | Constant | Constant | Constant |
| 1 | Polylogarithmic | Polylogarithmic | Polylogarithmic |
| 2 | $\widetilde{\Theta}(\sqrt{n})$ | Polylogarithmic | $\widetilde{\Theta}(\sqrt{n})$ |
| 3 and above | $\widetilde{\Theta}(\sqrt{n})$ | $\widetilde{\Theta}(n^{1/3})$ | $\widetilde{\Theta}(\sqrt{n})$ |

Polynomial overheads are tight up to logarithmic factors. Classical means deterministic or private-coin randomized LOCAL.

- **2D grids.** For each fixed $\varepsilon>0$, there exists an LCL with bounded-dependence locality $O_\varepsilon(\log^{1+\varepsilon} n)$ on all graphs of maximum degree four, and requires $\Theta(\sqrt{n})$ rounds in quantum and classical LOCAL. 2D grids already give the lower bound.
- **3D grids.** On graphs of maximum degree three, some parity LCL takes one quantum round whereas classical LOCAL algorithms need $\Omega(n^{1/3})$ rounds, even with shared randomness. 3D grids (slightly modified to have degree 3) already give the lower bound.

Both LCLs have inputs and allow every input labeling. For non-signaling and deterministic online-LOCAL, the upper bounds have zero error.

## Exact characterizations for classes defined with logic formulas

Each entry gives a necessary and sufficient condition for simulating **every** LCL of locality $T$ in that model in $(T+1)\mathrm{polylog} n$ deterministic rounds.

| Defining logic | Closed under | Bounded dependence | Quantum LOCAL |
| --- | --- | --- | --- |
| FO | Subgraphs | Bounded pathwidth | Bounded pathwidth |
| FO | Induced subgraphs | Bounded pathwidth | Bounded pathwidth |
| $\mathrm{MSO}_2$ | Subgraphs | Bounded treewidth | Excludes a fixed minor |
| $\mathrm{MSO}_2$ | Induced subgraphs | Bounded treewidth | Excludes a fixed induced minor |

For example, planar graphs of maximum degree four exclude $K_5$ as a minor but have unbounded treewidth.
Thus, they admit the quantum simulation while the bounded-dependence simulation fails.

## Deterministic reductions and prior work

- [Balliu et al., Corollary 4.13](https://arxiv.org/pdf/2504.05191v2#page=27) proved the general $\widetilde{O}(\sqrt{nT})$ bound from bounded dependence $T$.
- For quantum LOCAL, we prove a $\widetilde{O}(n^{1/3}(T+1)^{2/3})$ bound for $0\le T\le n$.
- The overhead is polylogarithmic for bounded dependence up to AN dimension one and for quantum LOCAL up to AN dimension two.
- For graphs of treewidth at most $w$, bounded dependence gives $(w+1)(T+1)\mathrm{polylog} n$ rounds with an absolute exponent and no supplied decomposition.

On trees, [d’Amore and Lievonen](https://arxiv.org/abs/2608.16854v1) already obtain $O(\log n)$ deterministic rounds for subpolynomial $T$. The dimension-one reduction applies to arbitrary $T$ and to classes beyond trees.

## Documents

- [AI-generated write-up and proofs](writeup.pdf)
- [Standalone LaTeX source](writeup.tex)

## Discovered by

ChatGPT Astra 6 and 6.3.

## Communicated by

Francesco D'Amore, Timothé Picavet, Marc-Olivier Renou, and Amanda Wei.

## Confidence

Partly **H**. We verified the original two-color reduction.

## Assigned to

Francesco D'Amore, Timothé Picavet, Marc-Olivier Renou, and Amanda Wei.
We are in the process of writing it up properly.
