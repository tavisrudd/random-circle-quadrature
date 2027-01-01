# Sharp Thresholds for Positive Quadrature on the Circle After Random Sampling and Adversarial Erasures

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25503343-blue.svg)](https://doi.org/10.5281/zenodo.25503343) · Originally published 2026-12-21 ([10.5281/zenodo.25503344](https://doi.org/10.5281/zenodo.25503344))

Tavis Rudd · December 2026

[Manuscript (PDF)](https://tavisrudd.github.io/random-circle-quadrature/main.pdf) · [TeX source](main.tex) · [Build](#building-the-paper)

## Overview

Five equally spaced points on the circle integrate every trigonometric
polynomial of degree at most three with equal weights. Shift one point
by four hundredths of a turn. Every gap is still shorter than a
quarter turn, yet no choice of weights restores exact integration.

Now sample $M$ points independently and uniformly. After seeing them,
an adversary may erase up to $h$ points. How many draws suffice to
integrate every trigonometric polynomial of degree at most $k$ exactly
against uniform probability using positive weights on the survivors?

We prove a sharp threshold. When $h/\log k$ tends to a finite $a$,
the threshold is $C(a)k\log k$, where $C(0)=1$ and for $a>0$ the
constant $C(a)>a$ solves $C-a+a\log(a/C)=1$. When $h/\log k$ tends
to infinity, the threshold is $kh$. A fixed fraction above the threshold,
with high probability every allowed deletion admits weights comparable
to $1/M$ on every survivor. A fixed fraction below it, with high
probability some deletion prevents even nonnegative weights.

The longest arc that can be emptied predicts the threshold. To prove
that enough nodes remain, we control the total length of long gaps
in each short arc and rotate a regular grid separately in each arc.

For nonnegative rules with no individual weight bounds, we also
prove two more precise statements. Write $n=k+1$. For fixed $h$ and
$M/n=\log M+h\log\log M+x$ with bounded $x$, the test that no surviving gap exceeds $1/n$ decides
feasibility for every allowed deletion simultaneously with high
probability. The probability of success against all such deletions is
$\exp(-e^{-x}/h!)+o(1)$. The least number of deletions that defeat
quadrature equals the smallest count in an open arc of length $1/n$
except with probability at most $Cn^3/M$.

## Building the paper

With Nix flakes enabled, run `make check` in this directory to rebuild
in a temporary directory and compare the PDF byte for byte. Run
`make update` to regenerate the tracked PDF.

## AI assistance

This project was developed with extensive assistance from OpenAI Codex and
Anthropic Claude. Under the author's direction, the systems assisted with
proof exploration, literature research, exact computation, verification,
and manuscript drafting and revision. The author checked the resulting
arguments, computations, code, and cited sources, reviewed and edited all
AI-assisted material, and assumes responsibility for all content.

## Citation

Tavis Rudd, *Sharp Thresholds for Positive Quadrature on the Circle After Random Sampling and Adversarial Erasures*, December 2026.

## License

Creative Commons Attribution 4.0 International. [License text](LICENSE)
