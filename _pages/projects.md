---
layout: page
title: Research
permalink: /projects/
description: Research projects on physics-informed machine learning, origami metamaterials, and scientific computing.
nav: true
nav_order: 1
display_categories: [Origami Metamaterials, AI for Science and Engineering, Robotics and Control]
---

<style>
  .proj-row { display: grid; grid-template-columns: 240px 1fr; gap: 1.2rem; align-items: start; padding: 1rem 0; border-top: 1px solid var(--global-divider-color); }
  .proj-thumb { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: contain; background: #fff; border: 1px solid var(--global-divider-color); border-radius: 4px; }
  .proj-text h3 { margin: 0 0 0.35rem; font-size: 1.1rem; line-height: 1.3; }
  .proj-text p { margin: 0; font-size: 0.93rem; }
  @media (max-width: 640px) { .proj-row { grid-template-columns: 1fr; } }
</style>

<div class="projects">
{%- for category in page.display_categories %}
<h2 class="category">{{ category }}</h2>
{%- assign sorted_projects = site.projects | where: "category", category | sort: "importance" %}
{%- for project in sorted_projects %}
<div class="proj-row">
<div class="proj-media">
{%- if project.img %}
<a href="{{ project.url | relative_url }}"><img class="proj-thumb" src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" loading="lazy"></a>
{%- endif %}
</div>
<div class="proj-text">
<h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
<p>{{ project.description }}</p>
</div>
</div>
{%- endfor %}
{%- endfor %}
</div>
