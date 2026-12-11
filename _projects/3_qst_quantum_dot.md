---
layout: page
title: Quantum state tomography & Bell test of quantum-dot entangled photons
description: Reconstructing the two-photon density matrix of polarization-entangled pairs from a quantum dot, and violating the CHSH inequality.
img: assets/img/projects/qst_setup.png
importance: 1
category: projects
context: "Nanophotonics Lab (Prof. R. Trotta), Sapienza &middot; 2026"
github: https://github.com/lollogabe/QST_Nanophotonics_LAB
---

<p><em>Nanophotonics Lab (Prof. R. Trotta), Sapienza University of Rome &middot; 2026 &middot; team of 4</em></p>

Polarization-entangled photon pairs from the biexciton–exciton cascade of a GaAs quantum dot.
We reconstructed the two-photon density matrix from 16 tomographic projections using maximum-likelihood estimation and Monte Carlo error propagation, and tested the CHSH inequality.

**Results:** fidelity to $$\vert\Phi^+\rangle$$ 0.945 ± 0.001, concurrence 0.939 ± 0.002, CHSH $$S = 2.597 \pm 0.006$$ (classical bound violated by more than 100σ).

**My role:** built the optical setup, acquired the measurements, analyzed the data.

**Code:** [github.com/lollogabe/QST_Nanophotonics_LAB](https://github.com/lollogabe/QST_Nanophotonics_LAB)

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/qst_setup.png" title="Tomography setup" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Notch filters split the biexciton (XX) and exciton (X) photons into two arms. Each arm projects polarization with a quarter-wave plate, a half-wave plate and a polarizer before coincidence detection with SNSPDs.
</div>

<div class="row justify-content-sm-center mt-4">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/qst_density_matrix.png" title="MLE density matrix" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Real and imaginary parts of the two-photon density matrix reconstructed by maximum-likelihood estimation. The four real peaks at |HH⟩⟨HH|, |VV⟩⟨VV| and their coherences are the signature of the Bell state |Φ⁺⟩.
</div>
