---
layout: page
title: Global Dynamics and Bifurcation of Kresling Origami
description: Forced vibration, bifurcation, and basins of attraction of Kresling origami.
img: assets/img/publication_preview/kresling_vibration.png
importance: 2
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


**Status:** Published: {% cite nguyen2025dynamic %} · Submitted preprint: {% cite nguyen2026comprehensive %}  
**Affiliation:** Origami Technology Lab, HUST

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/publication_preview/kresling_vibration.png" class="img-fluid rounded z-depth-1" alt="Kresling vibration model, method and results" caption="(a) Dynamic model with springs and dampers. (b) Solution method. (c) Bifurcation diagram versus forcing amplitude. (d) Phase portraits. (e) Basins of attraction." %}
</div>

<video data-src="{{ '/assets/video/kresling_forced_vibration.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>3D simulation of the Kresling structure (left) and its axial height over time under harmonic excitation (right).</em></p>

### Problem
A multistable Kresling cell driven by a harmonic force can stay in one stable state, jump between states, or respond chaotically. Mapping these regimes is needed to use the cell as a dynamic metamaterial.

### Approach
- **Dynamic model.** Springs and dampers represent stretching and folding of the creases of a Kresling cell under a force F(t).
- **Solution method.** A backbone-interpolated cell mapping method provides estimates, and the shooting method refines them into periodic solutions.
- **Results.** The analysis produces a bifurcation diagram against forcing amplitude, phase portraits of coexisting responses, and basins of attraction.
