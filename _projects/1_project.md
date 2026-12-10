---
layout: page
title: Inverse Design of Kresling Origami via PINNs
description: B.Sc. thesis on physics-informed inverse design of Kresling origami from a target energy curve.
img: assets/img/research/thesis_kresling_pinn.png
importance: 1
category: Origami Metamaterials
related_publications: true
---

<style>
  /* Reserve space for lazy-loaded videos so the page does not jump when they load. */
  video[data-src*="kresling_forced_vibration"] { aspect-ratio: 1536 / 540; }
  video[data-src*="kresling_pinn_training"] { aspect-ratio: 2 / 1; }
  video[data-src*="kresling_single"], video[data-src*="kresling_array"], video[data-src*="kresling_stack"] { aspect-ratio: 700 / 640; }
</style>

<script>
  // Load videos only when they scroll near the viewport (saves bandwidth on first load).
  document.addEventListener("DOMContentLoaded", function () {
    var vids = document.querySelectorAll("video[data-src]");
    function load(v) { v.src = v.dataset.src; v.removeAttribute("data-src"); var p = v.play(); if (p && p.catch) p.catch(function () {}); }
    if (!("IntersectionObserver" in window)) { vids.forEach(load); return; }
    var io = new IntersectionObserver(function (es) { es.forEach(function (e) { if (e.isIntersecting) { io.unobserve(e.target); load(e.target); } }); }, { rootMargin: "300px" });
    vids.forEach(function (v) { io.observe(v); });
  });
</script>


**Status:** B.Sc. graduation thesis (VPMS Award) · Related published work: {% cite vuong2026gradient %}  
**Affiliation:** Origami Technology Lab and AiRA Lab, HUST

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/research/thesis_kresling_pinn.png" class="img-fluid rounded z-depth-1" alt="Kresling geometry, PINN architecture and loss function" caption="Kresling geometry (left), network architecture (top right), and loss function (bottom right)." %}
</div>

### Problem
A Kresling cell couples axial compression with rotation of its top polygon, and its elastic energy can be monostable or bistable. Choosing the design parameters that reproduce a desired energy curve is an inverse problem.

### Approach
- **Network.** The input is the axial displacement u. Two hidden layers with Tanh activation and a Sigmoid output give the rotation angle φ of the top polygon. The number of polygon sides n is fixed.
- **Design parameters.** The stiffness parameters k<sub>r</sub> and k<sub>s</sub> and the geometric parameters θ<sub>0</sub> and r are treated as the quantities to identify.
- **Loss.** A target-energy loss compares the model energy with the target curve. A physics loss penalizes ∂U/∂φ, the equilibrium condition, and the total loss combines both terms with weights.

### Training animation
<video data-src="{{ '/assets/video/kresling_pinn_training.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Energy convergence (left) and the Kresling configuration (right) during PINN training.</em></p>
