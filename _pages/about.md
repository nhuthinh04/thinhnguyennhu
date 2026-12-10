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
  /* Reserve space for lazy-loaded videos so the page does not jump when they load. */
  video[data-src*="kresling_forced_vibration"] { aspect-ratio: 1536 / 540; }
  video[data-src*="kresling_pinn_training"] { aspect-ratio: 2 / 1; }
  video[data-src*="kresling_single"], video[data-src*="kresling_array"], video[data-src*="kresling_stack"] { aspect-ratio: 700 / 640; }
</style>

<script>
  // Load videos only when they scroll near the viewport (saves bandwidth on first load).
  document.addEventListener("DOMContentLoaded", function () {
    var vids = document.querySelectorAll("video[data-src]");
    function load(v) { v.src = v.dataset.src; v.removeAttribute("data-src"); var p = v.play(); if (p && p.catch) p.catch(function () {}); }
    if (!("IntersectionObserver" in window)) { vids.forEach(load); return; }
    var io = new IntersectionObserver(function (es) { es.forEach(function (e) { if (e.isIntersecting) { io.unobserve(e.target); load(e.target); } }); }, { rootMargin: "300px" });
    vids.forEach(function (v) { io.observe(v); });
  });
</script>


<style>
  /* Hero */
  .hero { display: grid; grid-template-columns: minmax(0, 1fr) 240px; gap: 2.2rem; align-items: start; margin: 0.4rem 0 2rem; }
  .hero-text p { margin-bottom: 0.9rem; }
  .hero-text .lead { font-size: 1.1rem; line-height: 1.6; }
  .hero-photo { order: 2; }
  .hero-img picture { display: block; }
  .hero-img figure { margin: 0; }
  .hero-img img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 4px; }
  .hero-affil { margin-top: 0.6rem; font-size: 0.85rem; line-height: 1.5; color: var(--global-text-color-light); }
  .hero-links a { margin-right: 1.2rem; }
  @media (max-width: 720px) {
    .hero { grid-template-columns: 1fr; gap: 1rem; }
    .hero-photo { order: -1; }
    .hero-img { width: 140px; }
  }

  /* Section headings */
  .post article h2 { margin-top: 2.2rem; padding-bottom: 0.3rem; border-bottom: 1px solid var(--global-divider-color); font-size: 1.6rem; }

  /* Research direction */
  .dir-flow { margin: 0.8rem 0 1rem; text-align: center; font-weight: 500; }
  .dir-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.5rem; margin-bottom: 1.2rem; }
  .dir-card { padding-top: 0.6rem; border-top: 1px solid var(--global-divider-color); }
  .dir-card .tag { font-size: 0.8rem; color: var(--global-text-color-light); }
  .dir-card .obj { margin: 0.1rem 0 0.35rem; font-weight: 600; }
  .dir-card .q { margin: 0; font-size: 0.92rem; line-height: 1.5; }
  @media (max-width: 720px) { .dir-grid { grid-template-columns: 1fr; gap: 1rem; } }

  /* News and highlights */
  figure.hl { width: 80%; margin: 0.8rem auto 1.4rem; }
  figure.hl img, figure.hl video { display: block; width: 100%; height: auto; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  figure.hl figcaption { margin-top: 0.4rem; font-size: 0.85rem; color: var(--global-text-color-light); }
  .ac-news { list-style: none; padding: 0; margin: 0 0 0.6rem; }
  .ac-news li { display: flex; gap: 1rem; margin-bottom: 0.45rem; }
  .ac-news .d { flex: 0 0 5.2rem; font-weight: 600; font-size: 0.92rem; }
  .vgrid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 0.8rem; margin: 0.8rem 0 1.4rem; }
  .vgrid.two { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .vgrid figure { margin: 0; }
  .vgrid video { display: block; width: 100%; height: auto; border-radius: 4px; }
  .vgrid figcaption { margin-top: 0.35rem; font-size: 0.8rem; line-height: 1.4; color: var(--global-text-color-light); }
  @media (max-width: 720px) { .vgrid, .vgrid.two { grid-template-columns: 1fr; } }
  .hl-meta { font-size: 0.9rem; color: var(--global-text-color-light); margin: -0.4rem 0 0.6rem; }
</style>

<div class="hero">
  <div class="hero-text">
    <p class="lead">I am an AI researcher working on the <strong>computational design of complex, reconfigurable structures across scales</strong>, at the interface of <strong>physics-informed machine learning</strong> and <strong>computational mechanics</strong>.</p>
    <p>I am an M.Sc. student in Mechatronics Engineering and a Research Assistant at <a href="https://aira-hust.github.io/AiRA/">AiRA Lab</a>, Hanoi University of Science and Technology (HUST). I build learning models constrained by the governing physics to understand, design, and control structures such as origami metamaterials, DNA origami, and composite laminates. My long-term goal is physics-grounded AI for the next generation of smart systems.</p>
    <p class="hero-links"><a href="{{ '/assets/pdf/CV_Thinh.pdf' | relative_url }}">CV (PDF)</a><a href="{{ '/publications/' | relative_url }}">Publications</a><a href="{{ '/blog/' | relative_url }}">Blog</a><a href="mailto:nhuthinh2004@gmail.com">Email</a></p>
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

Across scales I ask one question: how does a structure's geometry shape its energy landscape, and through it its dynamics and function? Inverse design asks the reverse.

<p class="dir-flow">Design → Structure → Energy landscape → Dynamics → Function</p>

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
  <div class="dir-card">
    <div class="tag">Molecular (long-term)</div>
    <div class="obj">Proteins</div>
    <p class="q">How can sequence and geometry be designed to produce desired structures and functions?</p>
  </div>
</div>

Current focus: learning-assisted inverse design of Kresling origami, extended to the molecular scale with coarse-grained oxDNA simulations. [Read the full story on the blog]({{ '/blog/2026/one-problem-across-scales/' | relative_url }}).

## Research Highlights

### 1. Inverse Design of Kresling Origami via PINNs

<p class="hl-meta">B.Sc. thesis · VPMS Award · <a href="{{ '/projects/1_project/' | relative_url }}">details</a></p>

A physics-informed neural network maps the axial displacement of a Kresling cell to the rotation of its top polygon. Training combines a target-energy loss with a physics loss on the equilibrium condition ∂U/∂φ, so that design parameters can be identified from a target energy curve.

<figure class="hl">
  <img src="{{ '/assets/img/research/thesis_kresling_pinn.png' | relative_url }}" alt="Kresling geometry, PINN architecture and loss function of the thesis work" data-zoomable loading="lazy">
  <figcaption>Kresling geometry, network architecture, and loss function.</figcaption>
</figure>

<figure class="hl">
  <video data-src="{{ '/assets/video/kresling_pinn_training.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none"></video>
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
  <video data-src="{{ '/assets/video/kresling_forced_vibration.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none"></video>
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

A spatial bar-and-hinge model coupled with magnetic actuation, simulated in the open-source Newton-Physics engine. Pulsed fields can address individual cells in arrays and stacks.

<div class="vgrid two">
  <figure><video data-src="{{ '/assets/video/kresling_single_pulse.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none"></video><figcaption>Single cell switching between open and folded states under two field pulses.</figcaption></figure>
  <figure><video data-src="{{ '/assets/video/kresling_array_4cell.mp4' | relative_url }}" controls autoplay loop muted playsinline preload="none"></video><figcaption>Array of four cells with different moment directions, each addressed selectively.</figcaption></figure>
</div>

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
