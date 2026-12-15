# An LCL with logarithmic deterministic volume

## Context

In the deterministic VOLUME model, the cost of computing one vertex's output is the number of distinct vertices visited. The algorithm knows $n$ and has polynomially bounded unique IDs.

## New result

There is a locally checkable labeling problem (LCL) with deterministic VOLUME complexity $\Theta(\log n)$. It has no input labels and is defined on all finite simple graphs of maximum degree at most three.

## Prior work

[Rosenbaum and Suomela, PODC 2020, Question 7.1](https://arxiv.org/pdf/1907.08160#page=36) asked whether an LCL can have deterministic volume in $\omega(\log^* n) \cap o(n)$ and conjectured that the answer is no. This gives a positive answer to the [open question](https://jukkasuomela.fi/open/#volume).

## Documents

- [AI-generated write-up](writeup.pdf)
- [LaTeX source](writeup.tex)

## Discovered by

GPT-6.3 in Codex

## Communicated by

[Jukka Suomela](https://jukkasuomela.fi)

## Confidence

Both bounds have been formalized in Lean 4 in Palomar style.
