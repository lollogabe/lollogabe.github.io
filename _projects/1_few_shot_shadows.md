---
layout: page
title: Learned priors for few-shot classical shadows
description: Neural estimators that learn a prior over a Hamiltonian family, trading a little bias for a large variance reduction when only a few measurement shots are available.
img: assets/img/projects/shadows_bias_variance.png
importance: 1
category: research
context: "Ongoing research &middot; with Prof. Stefano Giagu and collaborators &middot; manuscript in preparation"
---

<p><em>Ongoing research with Prof. Stefano Giagu and collaborators, Sapienza University of Rome &middot; manuscript in preparation</em></p>

Classical shadows estimate many properties of a quantum state from randomized measurements.
The estimator is unbiased, but with few shots its variance dominates the error.
We are developing neural estimators that learn a prior over a family of Hamiltonians, trading a small bias for a much lower variance.
The prior is not tied to specific observables: the estimators generalize to observables not seen during training.

**My role:** I lead the development of the method and the numerical experiments.

**Computing resources:** awarded an ISCRA-C allocation on the Leonardo supercomputer (CINECA).

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/shadows_bias_variance.png" title="Bias-variance trade-off" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Median-of-means shadow estimators are nearly unbiased but noisy. A learned estimator pools information across states of a Hamiltonian family to reduce the variance.
</div>
