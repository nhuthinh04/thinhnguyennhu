---
layout: page
title: PINN for Composite Laminates - Analysis and Topology Optimization
description: Physics-informed neural networks for structural analysis and topology optimization of composite laminates under first-order shear deformation theory.
img: assets/img/research/composite_pinn.png
importance: 4
category: AI for Science and Engineering
giscus_comments: false
---

**Status:** Ongoing  
**Funding:** Nafosted project (Composite PINN)  
**Collaboration:** ICMAM Lab Collaborative, Ho Chi Minh City University of Technology (HCMUT)

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/research/composite_pinn.png" class="img-fluid rounded z-depth-1" alt="Setup, optimization loop and optimized topology of a laminated plate" caption="Topology optimization of a laminated plate with a physics-informed network (DPNN). Left: plate with a point load and clamped edges, parameterized by material constants, ply angles, and ply thicknesses. Centre: the optimization loop. Right: optimized topology for ply angles [0, 30, 60, 90] degrees." %}
</div>

### Problem
Laminated composite plates are widely used where high strength-to-weight and stiffness-to-weight ratios matter. Analyzing and optimizing their deflection, stress, and stability means solving coupled partial differential equations under shear-deformation theories, usually with mesh-based solvers.

### Approach
- **First-order shear deformation theory (FSDT).** The kinematic relations, equilibrium equations, and boundary conditions enter the loss function directly.
- **Mesh-free structural analysis.** A physics-informed network predicts the response of multidirectional laminates without a mesh.
- **Topology optimization.** The network is embedded in an optimization loop that updates the material layout until it converges to an optimized topology for a given stacking sequence, as shown above.
