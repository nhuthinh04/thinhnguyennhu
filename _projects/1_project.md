---
layout: page
title: Inverse Design of Kresling Origami via PINNs
description: Modeling and multi-solution inverse design of Kresling origami using physics-informed neural networks.
img: assets/img/publication_preview/kresling_inverse_design.png
importance: 1
category: Origami Metamaterials
related_publications: true
---

**Status:** B.Sc. graduation thesis (VPMS Award) · Published: {% cite vuong2026gradient %} · Related: {% cite nguyen2025dynamic %}  
**Affiliation:** Origami Technology Lab and AiRA Lab, HUST

{% include figure.liquid loading="eager" path="assets/img/publication_preview/kresling_inverse_design.png" class="img-fluid rounded z-depth-1" alt="Schematic of physics-informed inverse design of Kresling origami" caption="Workflow of physics-informed inverse design. Conceptual schematic, not experimental data." %}

### Problem
Kresling origami is a cylindrical pattern whose axial and rotational motions are coupled and whose energy landscape can be bistable or multistable. Designing a structure with a prescribed mechanical response is an inverse problem with no unique answer: many geometries can produce a similar target response, and classical optimization is expensive and sensitive to initialization.

### Approach
- **Neural surrogate.** A network maps design parameters to the mechanical response, replacing repeated numerical evaluation.
- **Physics-informed loss.** Kinematic constraints, equilibrium conditions, and elastic strain energy enter the training objective, so that predictions stay physically admissible.
- **Gradient-based inverse design.** Gradients through the surrogate are used to search for geometries that meet target stiffness, bistability, and energy-absorption profiles, and to recover multiple admissible solutions rather than a single one.

### Outcome
The surrogate-based inverse design framework is published as {% cite vuong2026gradient %}. The physics-informed formulation is the subject of my B.Sc. thesis.
