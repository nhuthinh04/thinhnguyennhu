---
layout: page
title: Inverse Design of Kresling Origami via PINNs
description: B.Sc. thesis on physics-informed inverse design of Kresling origami from a target energy curve.
img: assets/img/research/thesis_kresling_pinn.png
importance: 1
category: Origami Metamaterials
related_publications: true
---

**Status:** B.Sc. graduation thesis (VPMS Award) · Related published work: {% cite vuong2026gradient %}  
**Affiliation:** Origami Technology Lab and AiRA Lab, HUST

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/research/thesis_kresling_pinn.png" class="img-fluid rounded z-depth-1" alt="Kresling geometry, PINN architecture and loss function" caption="Kresling geometry (left), network architecture (top right), and loss function (bottom right)." %}
</div>

### Problem
A Kresling cell couples axial compression with rotation of its top polygon, and its elastic energy can be monostable or bistable. Choosing the design parameters that reproduce a desired energy curve is an inverse problem.

### Approach
- **Network.** The inputs are the axial displacement u and the design parameters r, θ<sub>0</sub>, k<sub>s</sub> and k<sub>r</sub>. Two hidden layers of 128 Tanh neurons and a Sigmoid output give the rotation angle φ of the top polygon. The number of polygon sides n is fixed.
- **Design parameters.** The stiffness parameters k<sub>r</sub> and k<sub>s</sub> and the geometric parameters θ<sub>0</sub> and r are treated as the quantities to identify.
- **Loss.** A target-energy loss compares the model energy with the target curve. A physics loss penalizes ∂U/∂φ, the equilibrium condition, and the total loss combines both terms with weights.

### Results
- **Forward prediction.** The network reproduces the energy landscape of the bar-and-hinge model with an RMSE of about 0.001 (R² ≈ 0.9999).
- **Inverse design from sparse data.** Using only about 10% of the energy points, with 2% noise added, the design parameters are recovered with R² above 0.99.
- **Bistable programming.** Given two target stable states and a target energy barrier, the network finds parameters that place the stable states and the barrier at the requested values.
- **Monostable case.** The energy curve alone was not enough to identify the right parameters here, so an extra rotation-angle loss was added.

### Limitations
The inverse problem is one-to-many: different parameter sets can give nearly the same energy curve, and the result depends on the initial guess and can end in a local minimum. This is the motivation for the multi-branch network in the submitted paper on multiple Kresling designs for one target energy curve.

### Training animation
<video src="{{ '/assets/video/kresling_pinn_training.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Energy convergence (left) and the Kresling configuration (right) during PINN training.</em></p>
