---
layout: about
title: About
permalink: /
subtitle: AI Researcher · <a href="https://hust.edu.vn/" target="_blank">Hanoi University of Science and Technology (HUST)</a>

selected_papers: false # publications live on their own page
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered explicitly below, right after the introduction
---

<style>
  /* Hero */
  .hero { display: grid; grid-template-columns: minmax(0, 1fr) 250px; gap: 2.2rem; align-items: center; margin: 0.4rem 0 2.2rem; }
  .hero-text p { margin-bottom: 0.9rem; }
  .hero-text .lead { font-size: 1.12rem; line-height: 1.6; }
  .hero-photo { order: 2; }
  .hero-img picture { display: block; }
  .hero-img figure { margin: 0; }
  .hero-img img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 18px; box-shadow: 0 10px 28px rgba(0, 0, 0, 0.14); }
  .hero-affil { margin-top: 0.8rem; text-align: center; font-size: 0.85rem; line-height: 1.5; color: var(--global-text-color-light); }
  .hero-links { margin-top: 1.1rem; }
  .hero-links a { display: inline-block; margin: 0 0.45rem 0.5rem 0; padding: 0.38rem 1rem; border: 1px solid var(--global-theme-color); border-radius: 999px; font-size: 0.9rem; text-decoration: none; transition: background 0.15s, color 0.15s; }
  .hero-links a:hover { background: var(--global-theme-color); color: #fff; text-decoration: none; }
  .hero-links a.primary { background: var(--global-theme-color); color: #fff; }
  .hero-links a.primary:hover { opacity: 0.88; }
  @media (max-width: 720px) {
    .hero { grid-template-columns: 1fr; gap: 1.2rem; }
    .hero-photo { order: -1; }
    .hero-img { width: 150px; margin: 0 auto; }
    .hero-img img { border-radius: 50%; }
    .hero-text .lead { font-size: 1.05rem; }
  }

  /* Section headings */
  .post article h2 { margin-top: 2.4rem; padding-bottom: 0.35rem; border-bottom: 1px solid var(--global-divider-color); font-size: 1.6rem; }

  /* Research direction */
  .dir-flow { display: flex; flex-wrap: wrap; gap: 0.35rem 0.5rem; align-items: center; justify-content: center; margin: 0.9rem 0 1.2rem; }
  .dir-flow span { padding: 0.25rem 0.75rem; border-radius: 999px; background: rgba(0, 0, 0, 0.045); font-size: 0.9rem; font-weight: 500; }
  .dir-flow i { font-style: normal; color: var(--global-text-color-light); }
  .dir-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1rem; margin-bottom: 1.2rem; }
  .dir-card { padding: 0.95rem 1rem; border: 1px solid var(--global-divider-color); border-top: 3px solid var(--global-theme-color); border-radius: 8px; background: var(--global-card-bg-color, #fff); }
  .dir-card.next { border-style: dashed; border-top-style: solid; }
  .dir-card .tag { font-size: 0.72rem; letter-spacing: 0.06em; text-transform: uppercase; color: var(--global-text-color-light); }
  .dir-card .obj { margin: 0.15rem 0 0.45rem; font-weight: 600; font-size: 1.02rem; }
  .dir-card .q { margin: 0; font-size: 0.9rem; line-height: 1.5; }
  @media (max-width: 720px) { .dir-grid { grid-template-columns: 1fr; } }

  /* News and highlights */
  figure.hl { width: 80%; margin: 0.8rem auto 1.4rem; }
  figure.hl img, figure.hl video { display: block; width: 100%; height: auto; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  figure.hl figcaption { margin-top: 0.4rem; font-size: 0.85rem; color: var(--global-text-color-light); }
  .ac-news { list-style: none; padding: 0; margin: 0 0 0.6rem; }
  .ac-news li { display: flex; gap: 1rem; padding: 0.45rem 0; border-bottom: 1px dashed var(--global-divider-color); }
  .ac-news .d { flex: 0 0 5.2rem; font-weight: 600; font-size: 0.92rem; color: var(--global-theme-color); }
  .hl-meta { font-size: 0.9rem; color: var(--global-text-color-light); margin: -0.4rem 0 0.6rem; }
</style>

<div class="hero">
  <div class="hero-text">
    <p class="lead">I am an AI researcher working on the <strong>computational design of complex, reconfigurable structures across scales</strong>, at the interface of <strong>physics-informed machine learning</strong> and <strong>computational mechanics</strong>.</p>
    <p>I am an M.Sc. student in Mechatronics Engineering and a Research Assistant at <a href="https://aira-hust.github.io/AiRA/">AiRA Lab</a>, Hanoi University of Science and Technology (HUST). I build learning-based models that are constrained by the governing physics, so that they can be used to understand, design, and control structures and systems such as origami metamaterials, DNA origami nanotechnology, and composite structures.</p>
    <p>As a science-oriented person, my long-term vision is to develop intelligent systems and structures that learn from the fundamental principles of physics, biology, and engineering. My ultimate goal is to build physics-grounded AI models that enable the understanding, design, and control of next-generation smart systems.</p>
    <div class="hero-links">
      <a class="primary" href="{{ '/assets/pdf/CV_Thinh.pdf' | relative_url }}">CV (PDF)</a>
      <a href="{{ '/publications/' | relative_url }}">Publications</a>
      <a href="{{ '/blog/' | relative_url }}">Blog</a>
      <a href="mailto:nhuthinh2004@gmail.com">Email</a>
    </div>
  </div>
  <div class="hero-photo">
    <div class="hero-img">
      {% include figure.liquid loading="eager" path="assets/img/prof_pic.jpg" alt="Thinh Nguyen-Nhu" cache_bust=true %}
    </div>
    <div class="hero-affil">AiRA Lab<br>Hanoi University of Science and Technology<br>Hanoi, Vietnam</div>
  </div>
</div>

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

<div class="dir-flow"><span>Design</span><i>→</i><span>Structure</span><i>→</i><span>Energy landscape</span><i>→</i><span>Dynamics</span><i>→</i><span>Function</span></div>

<div class="dir-grid">
  <div class="dir-card">
    <div class="tag">Macro</div>
    <div class="obj">Kresling origami, composite laminates</div>
    <p class="q">How does geometry create multistability and nonlinear dynamics?</p>
  </div>
  <div class="dir-card">
    <div class="tag">Nano</div>
    <div class="obj">DNA origami</div>
    <p class="q">How do geometry and thermal fluctuations shape conformational energy landscapes?</p>
  </div>
  <div class="dir-card next">
    <div class="tag">Molecular · long-term</div>
    <div class="obj">Proteins</div>
    <p class="q">How can sequence and geometry be designed to produce desired structures and functions?</p>
  </div>
</div>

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
