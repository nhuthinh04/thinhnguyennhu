---
layout: about
title: About
permalink: /
subtitle: AI Researcher · <a href="https://hust.edu.vn/" target="_blank">Hanoi University of Science and Technology (HUST)</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>AiRA Lab</p>
    <p>Hanoi University of Science and Technology</p>
    <p>Hanoi, Vietnam</p>

selected_papers: false # publications live on their own page
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered explicitly below, right after the introduction
---

<style>
  figure.hl { width: 80%; margin: 0.8rem auto 1.4rem; }
  figure.hl img, figure.hl video { display: block; width: 100%; height: auto; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  figure.hl figcaption { margin-top: 0.4rem; font-size: 0.85rem; color: var(--global-text-color-light); }
  .ac-news { list-style: none; padding: 0; margin: 0 0 0.4rem; }
  .ac-news li { display: flex; gap: 1rem; margin-bottom: 0.45rem; }
  .ac-news .d { flex: 0 0 5.2rem; font-weight: 600; font-size: 0.92rem; }
  .hl-meta { font-size: 0.9rem; color: var(--global-text-color-light); margin: -0.4rem 0 0.6rem; }
</style>

I am an AI researcher working on the **computational design of complex, reconfigurable structures across scales**, at the interface of **physics-informed machine learning** and **computational mechanics**. I am an M.Sc. student in Mechatronics Engineering and a Research Assistant at [AiRA Lab](https://aira-hust.github.io/AiRA/), Hanoi University of Science and Technology (HUST). I build learning-based models that are constrained by the governing physics, so that they can be used to understand, design, and control structures and systems such as origami metamaterials, DNA origami nanotechnology, and composite structures.

As a science-oriented person, my long-term vision is to develop intelligent systems and structures that learn from the fundamental principles of physics, biology, and engineering. My ultimate goal is to build physics-grounded AI models that enable the understanding, design, and control of next-generation smart systems.

[CV (PDF)]({{ '/assets/pdf/CV_Thinh.pdf' | relative_url }}) · [Publications]({{ '/publications/' | relative_url }}) · [Email](mailto:nhuthinh2004@gmail.com)

## News

<ul class="ac-news">
{%- assign news_items = site.news | sort: "date" | reverse %}
{%- for item in news_items limit: 5 %}
<li><span class="d">{{ item.date | date: "%b %Y" }}</span><span>{{ item.content | remove: "<p>" | remove: "</p>" | strip }}</span></li>
{%- endfor %}
</ul>

<a href="{{ '/news/' | relative_url }}">All news</a>

## Research Interests

- **Applied machine learning:** physics-informed machine learning (PIML) and generative AI for scientific discovery and inverse problems
- **Structures:** inverse design and nonlinear dynamics of origami structures, and topology optimization of composite laminates through physics-informed learning
- **Bio-physics:** molecular dynamics (oxDNA, cadnano) and metadynamics, statistical mechanics of energy landscapes, and machine learning for predicting and designing DNA origami structures

## Research Direction

Across scales I study the same problem: how a structure's geometry shapes its energy landscape, and through it its dynamics and function. The reverse direction, inverse design, asks which structure produces a desired function.

<p style="text-align:center"><strong>Design → Structure → Energy landscape → Dynamics → Function</strong></p>

| Scale | Object | Guiding question |
| ----- | ------ | ---------------- |
| Macro | Kresling origami, composite laminates | How does geometry create multistability and nonlinear dynamics? |
| Nano | DNA origami | How do geometry and thermal fluctuations shape conformational energy landscapes? |
| Molecular (long-term) | Proteins | How can sequence and geometry be designed to produce desired structures and functions? |

My current thesis-level work centers on Kresling origami: can learning-assisted inverse design find structures with target nonlinear and reconfigurable dynamics? I am extending the same pipeline (geometry, simulation, surrogate model, inverse design) to the molecular scale with coarse-grained oxDNA simulations. See the [blog]({{ '/blog/' | relative_url }}) for occasional notes on this thread.

## Research Highlights

### 1. Inverse Design of Kresling Origami via PINNs

<p class="hl-meta">B.Sc. thesis · VPMS Award · <a href="{{ '/projects/1_project/' | relative_url }}">details</a></p>

A physics-informed neural network maps the axial displacement of a Kresling cell to the rotation of its top polygon. Training combines a target-energy loss with a physics loss on the equilibrium condition ∂U/∂φ, so that design parameters can be identified from a target energy curve.

<figure class="hl">
  <img src="{{ '/assets/img/research/thesis_kresling_pinn.png' | relative_url }}" alt="Kresling geometry, PINN architecture and loss function of the thesis work" data-zoomable loading="lazy">
  <figcaption>Kresling geometry, network architecture, and loss function.</figcaption>
</figure>

<figure class="hl">
  <video src="{{ '/assets/video/kresling_pinn_training.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video>
  <figcaption>Energy convergence (left) and the Kresling configuration (right) during PINN training.</figcaption>
</figure>

### 2. Nonlinear Dynamics of Kresling Origami

<p class="hl-meta">ICEMA25 · SSRN preprint · <a href="{{ '/projects/2_project/' | relative_url }}">details</a></p>

Forced vibration of a Kresling cell, modeled with springs and dampers. A backbone-interpolated cell mapping method and the shooting method give bifurcation diagrams, phase portraits, and basins of attraction.

<figure class="hl">
  <img src="{{ '/assets/img/publication_preview/kresling_vibration.png' | relative_url }}" alt="Kresling vibration model, method, bifurcation diagram, phase portraits and basins of attraction" data-zoomable loading="lazy">
  <figcaption>Model, method, bifurcation diagram, phase portraits, and basins of attraction.</figcaption>
</figure>

<figure class="hl">
  <video src="{{ '/assets/video/kresling_forced_vibration.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video>
  <figcaption>3D simulation of the Kresling structure (left) and its axial height over time under harmonic excitation (right).</figcaption>
</figure>

### 3. Multiple Kresling Designs for One Target Energy Curve

<p class="hl-meta">Submitted to a journal · 27 Nov 2026 · <a href="{{ '/projects/7_project/' | relative_url }}">details</a></p>

A multi-branch physics-informed neural network recovers several distinct Kresling designs that share one target energy curve, shown here for polygons with n = 5 to 12 sides.

<figure class="hl">
  <img src="{{ '/assets/img/publication_preview/kresling_pinn_journal.png' | relative_url }}" alt="Kresling model, target energy curve and multiple designs from the multi-branch PINN" data-zoomable loading="lazy">
  <figcaption>Model, target energy curve, and the multiple designs found.</figcaption>
</figure>

### 4. PINN for Composite Laminates

<p class="hl-meta">ICMAM Lab collaboration · ongoing · <a href="{{ '/projects/5_project/' | relative_url }}">details</a></p>

Topology optimization of laminated plates with a physics-informed network, based on first-order shear deformation theory.

<figure class="hl">
  <img src="{{ '/assets/img/research/composite_pinn.png' | relative_url }}" alt="Laminated plate setup, optimization loop and optimized topology" data-zoomable loading="lazy">
  <figcaption>Laminated plate setup, optimization loop, and optimized topology for ply angles [0, 30, 60, 90] degrees.</figcaption>
</figure>

### 5. Magnetically Actuated Kresling Origami

<p class="hl-meta">In preparation for ICOMMA 2027 · <a href="{{ '/projects/6_project/' | relative_url }}">details</a></p>

A spatial bar-and-hinge model coupled with magnetic actuation, simulated in the open-source Newton-Physics engine.

<figure class="hl">
  <video src="{{ '/assets/video/kresling_magnetic.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="metadata"></video>
  <figcaption>Simulation of a Kresling cell with a permanent magnet (moment m, pointing S → N) fixed to its top plate, under an external magnetic field.</figcaption>
</figure>

## Education

- **M.Sc., Mechatronics Engineering**, Hanoi University of Science and Technology (HUST), 11/2026 – present
- **B.Sc., Mechatronics Engineering**, HUST, 10/2022 – 08/2026. GPA 3.69 / 4.0. Thesis: *Modeling and Inverse Design of Kresling Origami via Physics-Informed Neural Networks*

### Honors and Awards

- Certificate of Merit for Outstanding Graduate, HUST (University-wide; CPA > 3.6, Training Score > 90), 2026
- VPMS Award for Graduation Thesis with Scientific Value, 2026
- Outstanding Creative Idea Award, 43rd HUST Annual Student Research Conference, 2026
- Academic Encouragement Scholarship, HUST (semesters 2023.2, 2024.1, 2024.2, 2025.2)

## Contact

Email: [nhuthinh2004@gmail.com](mailto:nhuthinh2004@gmail.com) · AiRA Lab, Hanoi University of Science and Technology, Hanoi, Vietnam
