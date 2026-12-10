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

<style>
  .vgrid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 0.8rem; margin: 0.8rem 0 1.4rem; }
  .vgrid.two { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .vgrid figure { margin: 0; }
  .vgrid video { display: block; width: 100%; height: auto; border-radius: 4px; }
  .vgrid figcaption { margin-top: 0.35rem; font-size: 0.8rem; line-height: 1.4; color: var(--global-text-color-light); }
  @media (max-width: 720px) { .vgrid, .vgrid.two { grid-template-columns: 1fr; } }
</style>

**Single cell**

<div class="vgrid">
  <figure><video src="{{ '/assets/video/kresling_single_pulse.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Single cell, bistable switching. Two field pulses (B = 85 mT along y, then B = (70, −49) mT) take the cell open → folded → open.</figcaption></figure>
  <figure><video src="{{ '/assets/video/kresling_single_rotating.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Single cell under a rotating field: the cell oscillates around its folded state.</figcaption></figure>
  <figure><video src="{{ '/assets/video/kresling_single_inplane.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Single cell under an in-plane rotating field: the top plate tilts and the cell bends in 3D.</figcaption></figure>
</div>

**Arrays and stacks**

<div class="vgrid">
  <figure><video src="{{ '/assets/video/kresling_array_4cell.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Array of four cells with moment directions μ = 0°, 45°, 90°, 135°. Nine field pulses fold or open each cell selectively.</figcaption></figure>
  <figure><video src="{{ '/assets/video/kresling_stack_2layer.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Stack of two layers with a 135° moment offset. The layers twist in opposite directions and are addressed independently (states 00 to 11).</figcaption></figure>
  <figure><video src="{{ '/assets/video/kresling_array_2x2.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video><figcaption>Two columns by two layers with the moment rotated by φ = 150° between columns. All four layers are controlled separately.</figcaption></figure>
</div>

### Problem
Embedding magnetic moments in origami facets allows wireless, untethered actuation by an external field. Modeling the resulting three-dimensional multi-body dynamics needs a structural model that is accurate for folding and fast enough for dynamic simulation.

### Approach
- **Spatial bar-and-hinge network.** Panel stretching, facet bending, and crease folding are represented by bars and hinges.
- **Magnetic actuation.** Torques and forces from distributed magnetic moments in an external field are coupled to the structural model.
- **Newton-Physics simulation.** The model is implemented in the open-source Newton-Physics engine.
- **Addressable arrays.** Because the field direction relative to each magnetic moment sets the torque, a sequence of field pulses can fold or open individual cells in arrays and stacks. In simulation, 27 of 27 pulses in the three configurations above reached the intended state.
