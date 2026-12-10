---
layout: page
title: Magnetically Actuated Kresling Origami Dynamics
description: Spatial dynamic modeling of magnetically actuated Kresling origami with a bar-and-hinge framework and the Newton-Physics engine.
video: assets/video/kresling_array_4cell.mp4
importance: 5
category: Origami Metamaterials
related_publications: true
---

**Status:** In preparation for ICOMMA 2027 · {% cite nguyen2026spatial %}  
**Affiliation:** Origami Technology Lab, HUST

<video src="{{ '/assets/video/kresling_array_4cell.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Array of four Kresling cells with magnetic moment directions μ = 0°, 45°, 90°, 135°. A sequence of nine field pulses folds or opens each cell selectively according to its moment direction.</em></p>

<video src="{{ '/assets/video/kresling_stack_2layer.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Stack of two Kresling layers with a 135° offset between their moment directions. The two layers twist in opposite directions and are addressed independently, reaching all four states 00 to 11.</em></p>

<video src="{{ '/assets/video/kresling_array_2x2.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata" style="display:block;width:80%;height:auto;margin:0 auto;border-radius:4px"></video>
<p style="font-size:0.85rem;width:80%;margin:0.3rem auto 1.5rem"><em>Two columns by two layers with the moment direction rotated by φ = 150° between columns. Each of the four layers is still controlled separately.</em></p>

### Problem
Embedding magnetic moments in origami facets allows wireless, untethered actuation by an external field. Modeling the resulting three-dimensional multi-body dynamics needs a structural model that is accurate for folding and fast enough for dynamic simulation.

### Approach
- **Spatial bar-and-hinge network.** Panel stretching, facet bending, and crease folding are represented by bars and hinges.
- **Magnetic actuation.** Torques and forces from distributed magnetic moments in an external field are coupled to the structural model.
- **Newton-Physics simulation.** The model is implemented in the open-source Newton-Physics engine.
- **Addressable arrays.** Because the field direction relative to each magnetic moment sets the torque, a sequence of field pulses can fold or open individual cells in arrays and stacks. In simulation, 27 of 27 pulses in the three configurations above reached the intended state.
