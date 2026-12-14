# Locally optimal cut

## Context

Model: Randomized LOCAL.

Problem: *Locally Optimal Cut*. Split the vertices into two sides so that every vertex has at least half of its neighbors on the other side.

Graph family: bounded-degree graphs.

## New results

- **Lower bound.** On graphs of maximum degree 11, any randomized LOCAL algorithm that succeeds with probability greater than $1/2$ on every input needs $\Omega(\log n)$ rounds. The same lower bound holds in randomized online-LOCAL, quantum-LOCAL (with or without shared entanglement), and the bounded-dependence and non-signaling models.
- **Maximum degree four.** On graphs of maximum degree at most four, a randomized LOCAL algorithm finds a locally optimal cut in $\mathrm{poly}(\log\log n)$ rounds with high probability.
- **Regular graphs of large girth.** For every fixed integer $d \geq 0$, there is a constant $g_d$ such that the same upper bound holds on $d$-regular graphs of girth greater than $g_d$.

## Prior work

[Balliu et al.](https://arxiv.org/abs/2507.12038) give a polylogarithmic upper bound for locally optimal cut on bounded-degree graphs, and a lower bound that depends on the degree.

## Documents

- [AI-generated write-up](writeup.pdf)
- [LaTeX source](writeup.tex)

## Discovered by

ChatGPT Astra 6 and 6.3.

## Communicated by

Alkida Balliu, Dennis Olivetti, Francesco D'Amore, Henrik Lievonen, and Timothé Picavet.

## Confidence

Partly **H**.
We read, verified and understood the proof for maximum degree four.
A previous version of the algorithm for regular graphs of large girth has been verified by humans.

## Assigned to

Alkida Balliu, Dennis Olivetti, Francesco D'Amore, Henrik Lievonen, and Timothé Picavet.
