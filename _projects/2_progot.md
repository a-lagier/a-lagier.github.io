---
layout: page
title: ProgOT
description: Progressive entropic optimal transport solvers, re-implemented, with further experiments on synthetic and single-cell data.
importance: 2
---

Re-implementation of ProgOT from
[Kassraie et al., _Progressive Entropic Optimal Transport Solvers_ (NeurIPS 2024)](https://arxiv.org/abs/2406.05061),
a class of entropic optimal transport solvers that reduces the effect of the entropic regularization parameter by moving progressively from source to target.
The code reproduces the paper's experiments, on the Mix3ToMix10 benchmark and on the sci-Plex single-cell dataset, and adds further experiments to better understand the behavior of the method.

- Code: [github.com/a-lagier/ProgOT](https://github.com/a-lagier/ProgOT)
- Report: [report.pdf](https://github.com/a-lagier/ProgOT/blob/main/report.pdf)
