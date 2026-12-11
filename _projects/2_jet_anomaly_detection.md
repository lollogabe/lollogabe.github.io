---
layout: page
title: Unsupervised anomaly detection on boosted jets
description: An autoencoder trained only on background finds top-quark jets in simulated LHC calorimeter images through its latent-space geometry.
img: assets/img/projects/ae_mahalanobis.png
importance: 2
category: projects
context: "Machine Learning for Physics, Sapienza &middot; 2025"
---

<p><em>Course project &middot; Machine Learning for Physics, Sapienza University of Rome &middot; 2025</em></p>

Searching for top-quark jets hidden among QCD jets in simulated LHC data, represented as 100&times;100 calorimeter images, with an autoencoder trained on background only.

**Result:** the Mahalanobis distance of the latent-space representations shows two distinct peaks in both the high- and low-anomaly datasets.
A UMAP analysis of the latent space confirms this: anomalous jets are mapped into a separate cluster, in proportions consistent with each sample's anomaly content (large for the high-anomaly sample, small for the low-anomaly one).
The reconstruction loss, the standard anomaly score for autoencoders, was not as sensitive.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/ae_mahalanobis.png" title="Latent-space anomaly score" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/ae_umap.png" title="UMAP of the latent space" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Left: Mahalanobis distance in latent space for training and held-out background (Train, Test) and for the low- and high-anomaly samples; the dashed line is the threshold at 10% false-positive rate on training data. Right: UMAP projection of the latent space, where jets from the high-anomaly sample form a separate cluster.
</div>
