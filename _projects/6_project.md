---
layout: page
title: Magnetically Actuated Kresling Origami Dynamics
description: Spatial dynamic modeling of magnetically actuated Kresling origami with a bar-and-hinge framework and the Newton-Physics engine.
img: assets/img/publication_preview/kresling_magnetic_actuation.png
importance: 3
category: Origami Metamaterials
related_publications: true
---

**Status:** In preparation for ICOMMA 2027 · {% cite nguyen2026spatial %}  
**Affiliation:** Origami Technology Lab, HUST

{% include figure.liquid loading="eager" path="assets/img/publication_preview/kresling_magnetic_actuation.png" class="img-fluid rounded z-depth-1" alt="Schematic of bar-and-hinge model and magnetised Kresling origami" caption="Bar-and-hinge representation and magnetic actuation. Conceptual schematic, not simulation output." %}

### Problem
Embedding magnetic moments in origami facets allows wireless, untethered, and fast actuation by an external field. Modeling the resulting three-dimensional multi-body dynamics requires a structural model that is accurate enough for folding and fast enough for dynamic simulation.

### Approach
- **Spatial bar-and-hinge network.** Panel stretching, facet bending, and crease folding are represented by bars and hinges.
- **Magnetic actuation.** Torques and forces from distributed magnetic moments in a time-varying external field are coupled to the structural model.
- **Newton-Physics simulation.** The model is implemented in the open-source Newton-Physics engine to study snapping transitions, dynamic deployment, and switching between stable states.

### Outcome
Work in progress, targeted at the International Conference on Modern Mechanics and Applications (ICOMMA 2027): {% cite nguyen2026spatial %}.
