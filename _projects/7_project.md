---
layout: page
title: Multiple Kresling Designs for One Target Energy Curve
description: Inverse design of Kresling origami with a multi-branch physics-informed neural network (submitted to a journal).
img: assets/img/publication_preview/kresling_pinn_journal.png
importance: 3
category: Origami Metamaterials
related_publications: true
---

**Status:** Submitted to a journal, 27 Nov 2026  
**Paper:** *Multiple Kresling Origami Designs for One Target Energy Curve: Inverse Design with a Multi-Branch Physics-Informed Neural Network.* {% cite nguyennhu2026multiple %}  
**Authors:** Thinh Nguyen-Nhu, Sy-Ngoc Nguyen, Phuong Thao Thai*, Chien Truong-Quoc* (* corresponding authors)  
**Affiliation:** AiRA Lab and Origami Technology Lab, HUST

<div style="width:80%;margin:0 auto">
{% include figure.liquid loading="eager" path="assets/img/publication_preview/kresling_pinn_journal.png" class="img-fluid rounded z-depth-1" alt="Kresling model, target energy curve and multiple designs" caption="(a) Kresling model, its spring representation, and monostable and bistable energy curves. (b) A target energy curve and the multiple designs found for n = 5 to 12." %}
</div>

### Problem
Different Kresling geometries can produce nearly the same energy curve, so the inverse design problem has more than one answer. A standard network returns a single design.

### Approach
- **Model.** A Kresling cell is represented by stretching and folding springs, giving monostable or bistable elastic energy curves.
- **Inverse design.** From one target energy curve, a multi-branch physics-informed network (labelled Deflation-PINN in the figure) searches for several designs.
- **Result shown.** Distinct designs for polygons with n = 5 to 12 sides that share the same target curve.
