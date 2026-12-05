---
layout: page
title: DPS with Cauchy noise
description: Diffusion Posterior Sampling, re-implemented and extended to heavy-tailed (Cauchy) measurement noise.
img: assets/img/projects/dps_cauchy_rec.png
importance: 1
---

Re-implementation of Diffusion Posterior Sampling (DPS) from
[Chung et al., _Diffusion Posterior Sampling for General Noisy Inverse Problems_ (ICLR 2023)](https://arxiv.org/abs/2209.14687),
a method that solves imaging inverse problems by sampling from the posterior with a pretrained diffusion model.
I derived an extension of DPS to inverse problems corrupted by **Cauchy noise**, a heavy-tailed noise that the original Gaussian and Poisson likelihoods do not cover.

<div class="row mt-3">
  <div class="col-sm-4 text-center">
    <img src="{{ '/assets/img/projects/dps_cauchy_measure.png' | relative_url }}" class="img-fluid rounded" alt="Measurement with Cauchy noise">
    <div class="caption">Measurement (Cauchy noise)</div>
  </div>
  <div class="col-sm-4 text-center">
    <img src="{{ '/assets/img/projects/dps_cauchy_rec.png' | relative_url }}" class="img-fluid rounded" alt="Reconstruction">
    <div class="caption">Reconstruction</div>
  </div>
  <div class="col-sm-4 text-center">
    <img src="{{ '/assets/img/projects/dps_cauchy_truth.png' | relative_url }}" class="img-fluid rounded" alt="Ground truth">
    <div class="caption">Ground truth</div>
  </div>
</div>

- Code: [github.com/a-lagier/DPS-Cauchy](https://github.com/a-lagier/DPS-Cauchy)
- Report: [report.pdf](https://github.com/a-lagier/DPS-Cauchy/blob/main/report.pdf)
