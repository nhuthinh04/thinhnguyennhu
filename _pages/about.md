---
layout: about
title: About
permalink: /
subtitle: AI Researcher · <a href="https://hust.edu.vn/" target="_blank">Hanoi University of Science and Technology (HUST)</a>

selected_papers: false # publications live on their own page
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news is rendered explicitly below
---

<style>
  /* Hero */
  .hero { display: grid; grid-template-columns: minmax(0, 1fr) 230px; gap: 2.2rem; align-items: center; margin: 0.4rem 0 2rem; }
  .hero-text p { margin-bottom: 0.9rem; }
  .hero-text .lead { margin-bottom: 0.5rem; font-size: 1.25rem; line-height: 1.5; font-weight: 400; }
  .hero-text .keywords { margin-bottom: 1.1rem; font-size: 0.88rem; color: var(--global-text-color-light); }
  .hero-photo { order: 2; }
  .hero-img picture { display: block; }
  .hero-img figure { margin: 0; }
  .hero-img img { display: block; width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 4px; }
  .hero-affil { margin-top: 0.5rem; font-size: 0.82rem; line-height: 1.4; color: var(--global-text-color-light); }
  .hero-links a { margin-right: 1.2rem; }
  @media (max-width: 720px) {
    .hero { grid-template-columns: 1fr; gap: 1rem; }
    .hero-photo { order: -1; }
    .hero-img { width: 140px; }
    .hero-text .lead { font-size: 1.12rem; }
  }

  /* Section headings */
  .post article h2 { margin-top: 2.2rem; padding-bottom: 0.3rem; border-bottom: 1px solid var(--global-divider-color); font-size: 1.6rem; }
  .sec-link { margin: -0.2rem 0 0; font-size: 0.9rem; }

  /* Research direction */
  .dir-flow { margin: 0.8rem 0 1rem; text-align: center; font-weight: 500; }
  .dir-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.5rem; margin-bottom: 1.2rem; }
  .dir-card { padding-top: 0.6rem; border-top: 1px solid var(--global-divider-color); }
  .dir-card .tag { font-size: 0.8rem; color: var(--global-text-color-light); }
  .dir-card .obj { margin: 0.1rem 0 0.35rem; font-weight: 600; }
  .dir-card .q { margin: 0; font-size: 0.92rem; line-height: 1.5; }
  .dir-note { font-size: 0.95rem; }

  /* Selected work */
  .work-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.6rem 1.4rem; margin: 1.2rem 0 0.8rem; }
  .work-card .thumb { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: contain; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  .work-card h3 { margin: 0.6rem 0 0.15rem; font-size: 1rem; line-height: 1.35; font-weight: 600; }
  .work-card .meta { margin: 0 0 0.3rem; font-size: 0.8rem; color: var(--global-text-color-light); }
  .work-card .desc { margin: 0; font-size: 0.9rem; line-height: 1.5; }

  /* News */
  .ac-news { list-style: none; padding: 0; margin: 0 0 0.6rem; }
  .ac-news li { display: flex; gap: 1rem; margin-bottom: 0.45rem; }
  .ac-news .d { flex: 0 0 5.2rem; font-weight: 600; font-size: 0.92rem; }

  /* Education and honors */
  .edu-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0 2.2rem; }
  .edu-grid h3 { margin: 1rem 0 0.5rem; font-size: 1.1rem; font-weight: 600; }
  .edu-grid ul { margin: 0; padding-left: 1.1rem; }
  .edu-grid li { margin-bottom: 0.5rem; font-size: 0.95rem; line-height: 1.5; }

  @media (max-width: 720px) {
    .dir-grid, .edu-grid { grid-template-columns: 1fr; gap: 1rem; }
    .work-grid { grid-template-columns: 1fr; }
  }
  @media (min-width: 721px) and (max-width: 900px) { .work-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
</style>

<div class="hero">
  <div class="hero-text">
    <p class="lead">Computational design of complex, reconfigurable structures across scales, from origami metamaterials to DNA origami.</p>
    <p class="keywords">Physics-informed machine learning · Nonlinear dynamics · Inverse design · DNA origami</p>
    <p>M.Sc. student in Mechatronics Engineering and Research Assistant at <a href="https://aira-hust.github.io/AiRA/">AiRA Lab</a>, HUST. I build learning models constrained by the governing physics to understand, design, and control structures such as origami metamaterials, DNA origami, and composite laminates, with the long-term goal of physics-grounded AI for next-generation smart systems.</p>
    <p class="hero-links"><a href="{{ '/assets/pdf/CV_Thinh.pdf' | relative_url }}">CV (PDF)</a><a href="{{ '/publications/' | relative_url }}">Publications</a><a href="{{ '/blog/' | relative_url }}">Blog</a><a href="mailto:nhuthinh2004@gmail.com">Email</a></p>
  </div>
  <div class="hero-photo">
    <div class="hero-img">
      {% include figure.liquid loading="eager" path="assets/img/prof_pic.jpg" alt="Thinh Nguyen-Nhu" cache_bust=true %}
    </div>
    <div class="hero-affil">AiRA Lab, HUST · Hanoi, Vietnam</div>
  </div>
</div>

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

<p class="dir-note">Current focus: learning-assisted inverse design of Kresling origami, extended to the molecular scale with coarse-grained oxDNA simulations. <a href="{{ '/blog/2026/one-problem-across-scales/' | relative_url }}">Read the full story on the blog</a>.</p>

## Selected Work

<div class="work-grid">
  <div class="work-card">
    <a href="{{ '/projects/1_project/' | relative_url }}"><img class="thumb" src="{{ '/assets/img/research/thesis_kresling_pinn.png' | relative_url }}" alt="Kresling geometry, PINN architecture and loss function" loading="lazy"></a>
    <h3><a href="{{ '/projects/1_project/' | relative_url }}">Inverse Design of Kresling Origami via PINNs</a></h3>
    <p class="meta">B.Sc. thesis · VPMS Award</p>
    <p class="desc">A physics-informed network identifies Kresling design parameters from a target energy curve.</p>
  </div>
  <div class="work-card">
    <a href="{{ '/projects/7_project/' | relative_url }}"><img class="thumb" src="{{ '/assets/img/publication_preview/kresling_pinn_journal.png' | relative_url }}" alt="Kresling model, target energy curve and multiple designs" loading="lazy"></a>
    <h3><a href="{{ '/projects/7_project/' | relative_url }}">Multiple Kresling Designs for One Target Energy Curve</a></h3>
    <p class="meta">Submitted to a journal · Nov 2026</p>
    <p class="desc">A multi-branch network recovers several distinct designs that share one energy curve.</p>
  </div>
  <div class="work-card">
    <a href="{{ '/projects/2_project/' | relative_url }}"><img class="thumb" src="{{ '/assets/img/publication_preview/kresling_vibration.png' | relative_url }}" alt="Kresling vibration model, bifurcation diagram and basins of attraction" loading="lazy"></a>
    <h3><a href="{{ '/projects/2_project/' | relative_url }}">Nonlinear Dynamics of Kresling Origami</a></h3>
    <p class="meta">ICEMA25 · SSRN preprint</p>
    <p class="desc">Forced vibration, bifurcation diagrams, and basins of attraction.</p>
  </div>
  <div class="work-card">
    <a href="{{ '/projects/5_project/' | relative_url }}"><img class="thumb" src="{{ '/assets/img/research/composite_pinn.png' | relative_url }}" alt="Laminated plate setup, optimization loop and optimized topology" loading="lazy"></a>
    <h3><a href="{{ '/projects/5_project/' | relative_url }}">PINN for Composite Laminates</a></h3>
    <p class="meta">Ongoing · Nafosted project</p>
    <p class="desc">Mesh-free analysis and topology optimization of laminated plates.</p>
  </div>
  <div class="work-card">
    <a href="{{ '/projects/6_project/' | relative_url }}"><video class="thumb" src="{{ '/assets/video/kresling_array_4cell.mp4' | relative_url }}" autoplay loop muted playsinline preload="metadata"></video></a>
    <h3><a href="{{ '/projects/6_project/' | relative_url }}">Magnetically Actuated Kresling Origami</a></h3>
    <p class="meta">In preparation · ICOMMA 2027</p>
    <p class="desc">Bar-and-hinge model with magnetic actuation, including addressable arrays and stacks.</p>
  </div>
</div>

<p class="sec-link"><a href="{{ '/projects/' | relative_url }}">All research</a> · <a href="{{ '/publications/' | relative_url }}">Publications</a></p>

## News

<ul class="ac-news">
{%- assign news_items = site.news | sort: "date" | reverse %}
{%- for item in news_items limit: 3 %}
<li><span class="d">{{ item.date | date: "%b %Y" }}</span><span>{{ item.content | remove: "<p>" | remove: "</p>" | strip }}</span></li>
{%- endfor %}
</ul>

<p class="sec-link"><a href="{{ '/news/' | relative_url }}">All news</a></p>

## Education and Honors

<div class="edu-grid">
  <div>
    <h3>Education</h3>
    <ul>
      <li><strong>M.Sc., Mechatronics Engineering</strong>, Hanoi University of Science and Technology (HUST), 11/2026 – present</li>
      <li><strong>B.Sc., Mechatronics Engineering</strong>, HUST, 10/2022 – 08/2026. GPA 3.69 / 4.0. Thesis: <em>Modeling and Inverse Design of Kresling Origami via Physics-Informed Neural Networks</em></li>
    </ul>
  </div>
  <div>
    <h3>Honors and Awards</h3>
    <ul>
      <li>Certificate of Merit for Outstanding Graduate, HUST (university-wide; CPA &gt; 3.6, Training Score &gt; 90), 2026</li>
      <li>VPMS Award for Graduation Thesis with Scientific Value, 2026</li>
      <li>Outstanding Creative Idea Award, 43rd HUST Annual Student Research Conference, 2026</li>
      <li>Academic Encouragement Scholarship, HUST (semesters 2023.2, 2024.1, 2024.2, 2025.2)</li>
    </ul>
  </div>
</div>
