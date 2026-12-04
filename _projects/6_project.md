---
layout: page
title: Magnetically Actuated Kresling Origami Dynamics
description: Spatial dynamic modeling of magnetically actuated Kresling origami with a bar-and-hinge framework and the Newton-Physics engine.
video: assets/video/kresling_magnetic.mp4
importance: 5
category: Origami Metamaterials
related_publications: true
---

**Status:** In preparation for ICOMMA 2027 · {% cite nguyen2026spatial %}  
**Affiliation:** Origami Technology Lab, HUST

<video src="{{ '/assets/video/kresling_magnetic.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Simulation of a Kresling cell with a permanent magnet (moment m, pointing S → N) fixed to its top plate, under an external magnetic field.</em></p>

### Problem
Embedding magnetic moments in origami facets allows wireless, untethered actuation by an external field. Modeling the resulting three-dimensional multi-body dynamics needs a structural model that is accurate for folding and fast enough for dynamic simulation.

### Approach
- **Spatial bar-and-hinge network.** Panel stretching, facet bending, and crease folding are represented by bars and hinges.
- **Magnetic actuation.** Torques and forces from distributed magnetic moments in an external field are coupled to the structural model.
- **Newton-Physics simulation.** The model is implemented in the open-source Newton-Physics engine.
