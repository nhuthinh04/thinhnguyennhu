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
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5
---

<style>
  .ac-lead { font-size: 1.05rem; line-height: 1.7; }
  .ac-stats { display: flex; flex-wrap: wrap; gap: 0.6rem; margin: 1.1rem 0 0.4rem; }
  .ac-stat { flex: 1 1 150px; border: 1px solid var(--global-divider-color); border-left: 3px solid var(--global-theme-color); border-radius: 4px; padding: 0.55rem 0.8rem; background: var(--global-card-bg-color); }
  .ac-stat b { display: block; font-size: 1.05rem; color: var(--global-theme-color); }
  .ac-stat span { font-size: 0.8rem; color: var(--global-text-color-light); }
  .ac-actions { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 1rem 0 0.5rem; }
  .ac-actions a { border: 1px solid var(--global-theme-color); border-radius: 4px; padding: 0.35rem 0.9rem; font-size: 0.9rem; text-decoration: none; }
  .ac-actions a.primary { background: var(--global-theme-color); color: var(--global-bg-color); }
  .ac-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1.1rem; margin: 1rem 0 1.5rem; clear: both; }
  .ac-card { display: flex; flex-direction: column; border: 1px solid var(--global-divider-color); border-radius: 6px; overflow: hidden; background: var(--global-card-bg-color); }
  .ac-card img { width: 100%; aspect-ratio: 8 / 5; object-fit: contain; background: #fff; border-bottom: 1px solid var(--global-divider-color); }
  .ac-card .body { padding: 0.8rem 0.95rem 0.9rem; display: flex; flex-direction: column; flex: 1; }
  .ac-card h4 { font-size: 1rem; margin: 0 0 0.35rem; line-height: 1.3; }
  .ac-card h4 a { text-decoration: none; }
  .ac-card p { font-size: 0.86rem; line-height: 1.5; margin: 0 0 0.6rem; color: var(--global-text-color); }
  .ac-card .tag { margin-top: auto; font-size: 0.75rem; letter-spacing: 0.02em; color: var(--global-text-color-light); }
  .ac-edu { margin: 0.3rem 0 1rem; }
  .ac-edu dt { font-weight: 600; margin-top: 0.7rem; }
  .ac-edu dd { margin-left: 0; color: var(--global-text-color-light); font-size: 0.93rem; }
</style>

<p class="ac-lead">
I am an AI researcher working at the interface of <b>physics-informed machine learning</b> and <b>computational mechanics</b>. I am an M.Sc. student in Mechatronics Engineering and a Research Assistant at <a href="https://aira-hust.github.io/AiRA/">AiRA Lab</a>, Hanoi University of Science and Technology (HUST). My goal is to build learning-based models that are constrained by the governing physics, so that they can be used to <b>understand, design, and control</b> mechanical metamaterials and nanoscale structures. Kresling origami is my main testbed.
</p>

<p>
I am seeking <b>Ph.D. positions and scholarships</b> in physics-informed and scientific machine learning, and I welcome contact from prospective advisors.
</p>

<div class="ac-stats">
  <div class="ac-stat"><b>4 papers</b><span>2 published conference papers, 1 submitted preprint, 1 in preparation</span></div>
  <div class="ac-stat"><b>GPA 3.69 / 4.0</b><span>B.Sc., Mechatronics Engineering, HUST</span></div>
  <div class="ac-stat"><b>VPMS Award</b><span>Graduation thesis with scientific value</span></div>
</div>

<div class="ac-actions">
  <a class="primary" href="{{ '/assets/pdf/CV_Thinh.pdf' | relative_url }}" target="_blank">Curriculum Vitae (PDF)</a>
  <a href="{{ '/publications/' | relative_url }}">Publications</a>
  <a href="{{ '/projects/' | relative_url }}">Research</a>
  <a href="mailto:nhuthinh2004@gmail.com">Contact</a>
</div>

## Research Interests

My long-term vision is to develop intelligent systems and structures that learn from the fundamental principles of physics, biology, and engineering. My work currently centers on:

- **Physics-informed machine learning (PIML)** and generative AI for scientific discovery and inverse problems
- **Inverse design of origami structures** and their engineering applications
- **Topology optimization of composite laminates** through physics-informed learning
- **Molecular dynamics and AI-driven design of DNA origami** (oxDNA, cadnano, tacoxDNA)

## Research Highlights

<div class="ac-grid">
  <div class="ac-card">
    <img src="{{ '/assets/img/publication_preview/kresling_inverse_design.png' | relative_url }}" alt="Schematic of physics-informed inverse design of Kresling origami" loading="lazy">
    <div class="body">
      <h4><a href="{{ '/projects/1_project/' | relative_url }}">Inverse Design of Kresling Origami via PINNs</a></h4>
      <p>Neural surrogates and physics-informed learning for multi-solution inverse design against target stiffness and multistable responses.</p>
      <div class="tag">B.Sc. thesis · VPMS Award · ISRM 2026</div>
    </div>
  </div>
  <div class="ac-card">
    <img src="{{ '/assets/img/publication_preview/kresling_nonlinear_dynamics.png' | relative_url }}" alt="Schematic of multistable energy landscape and forced nonlinear dynamics" loading="lazy">
    <div class="body">
      <h4><a href="{{ '/projects/2_project/' | relative_url }}">Global Dynamics and Bifurcation of Kresling Origami</a></h4>
      <p>A five-parameter energy framework for coupled axial–torsional motion, with phase portraits, Poincaré maps, and bifurcation analysis under harmonic excitation.</p>
      <div class="tag">ICEMA25 · SSRN preprint</div>
    </div>
  </div>
  <div class="ac-card">
    <img src="{{ '/assets/img/publication_preview/kresling_magnetic_actuation.png' | relative_url }}" alt="Schematic of the bar-and-hinge model of magnetically actuated Kresling origami" loading="lazy">
    <div class="body">
      <h4><a href="{{ '/projects/6_project/' | relative_url }}">Magnetically Actuated Kresling Origami</a></h4>
      <p>A spatial bar-and-hinge model coupled with magnetic actuation, simulated in the open-source Newton-Physics engine to capture snapping transitions.</p>
      <div class="tag">ICOMMA 2027 · in preparation</div>
    </div>
  </div>
  <div class="ac-card">
    <img src="{{ '/assets/img/research/dna_origami_workflow.png' | relative_url }}" alt="Schematic of the DNA origami design, simulation and learning pipeline" loading="lazy">
    <div class="body">
      <h4><a href="{{ '/projects/4_project/' | relative_url }}">Molecular Dynamics and AI for DNA Origami</a></h4>
      <p>Coarse-grained molecular dynamics with oxDNA and learning-based models for property prediction and inverse nanodesign.</p>
      <div class="tag">AiRA Lab · ongoing</div>
    </div>
  </div>
  <div class="ac-card">
    <img src="{{ '/assets/img/research/composite_laminate_topology_optimization.png' | relative_url }}" alt="Setup, optimization loop and optimized topology of a laminated plate" loading="lazy">
    <div class="body">
      <h4><a href="{{ '/projects/5_project/' | relative_url }}">PINN for Composite Laminates</a></h4>
      <p>Physics-informed analysis and topology optimization of laminated plates under first-order shear deformation theory.</p>
      <div class="tag">ICMAM Lab collaboration · ongoing</div>
    </div>
  </div>
</div>

## Education

<dl class="ac-edu">
  <dt>M.Sc., Mechatronics Engineering <span style="font-weight:400">· 11/2026 – present</span></dt>
  <dd>Hanoi University of Science and Technology (HUST), Hanoi, Vietnam</dd>
  <dt>B.Sc., Mechatronics Engineering <span style="font-weight:400">· 10/2022 – 08/2026</span></dt>
  <dd>
    Hanoi University of Science and Technology (HUST), Hanoi, Vietnam<br>
    GPA 3.69 / 4.0 · Thesis: <i>Modeling and Inverse Design of Kresling Origami via Physics-Informed Neural Networks</i>
  </dd>
</dl>

**Honors and awards**

- Certificate of Merit for Outstanding Graduate, HUST (University-wide; CPA > 3.6, Training Score > 90), 2026
- VPMS Award for Graduation Thesis with Scientific Value, 2026
- Outstanding Creative Idea Award, 43rd HUST Annual Student Research Conference, 2026
- Academic Encouragement Scholarship, HUST (semesters 2023.2, 2024.1, 2024.2, 2025.2)

## Contact

Email: [nhuthinh2004@gmail.com](mailto:nhuthinh2004@gmail.com) · AiRA Lab, Hanoi University of Science and Technology, Hanoi, Vietnam
