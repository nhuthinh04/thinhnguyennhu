---
layout: page
title: Global Dynamics and Bifurcation of Kresling Origami
description: Forced vibration, bifurcation, and basins of attraction of Kresling origami.
img: assets/img/publication_preview/kresling_vibration.png
importance: 2
category: Origami Metamaterials
related_publications: true
---

**Status:** Published: {% cite nguyen2025dynamic %} · Submitted preprint: {% cite nguyen2026comprehensive %}  
**Affiliation:** Origami Technology Lab, HUST

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/publication_preview/kresling_vibration.png" class="img-fluid rounded z-depth-1" alt="Kresling vibration model, method and results" caption="(a) Dynamic model with springs and dampers. (b) Solution method. (c) Bifurcation diagram versus forcing amplitude. (d) Phase portraits. (e) Basins of attraction." %}
</div>

<video src="{{ '/assets/video/kresling_forced_vibration.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>3D simulation of the Kresling structure (left) and its axial height over time under harmonic excitation (right).</em></p>

### Problem
A multistable Kresling cell driven by a harmonic force can stay in one stable state, jump between states, or respond chaotically. Mapping these regimes is needed to use the cell as a dynamic metamaterial.

### Approach
- **Dynamic model.** A two-degree-of-freedom bar-and-hinge model of a bistable Kresling cell, with axial and rotational motion, viscous dampers, and perfectly inelastic contact between the panels, under a harmonic force F(t).
- **Solution method.** Direct integration, the shooting method, and a backbone-interpolated cell mapping method are combined in a hybrid bifurcation analysis: cell mapping provides estimates and shooting refines them into periodic solutions.
- **Results.** The analysis produces a bifurcation diagram against forcing amplitude, phase portraits of coexisting responses, and basins of attraction.

### Key findings
- Several attractors coexist for the same forcing, and chaotic responses appear in some ranges of the forcing amplitude.
- The bifurcation diagram shows remote period-doubling and period reduction (period-6 to period-5 to period-4 solutions).
- Some transient motions look periodic and last for hundreds of forcing periods before settling.

**Acknowledgment:** supported in part by the Asahi Glass Foundation.
