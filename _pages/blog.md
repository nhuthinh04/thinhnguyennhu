---
layout: page
permalink: /blog/
title: Blog
description: Occasional notes on research, learning, and life as a student researcher.
nav: true
nav_order: 5
---

<style>
  .blog-intro { color: var(--global-text-color-light); margin-bottom: 1.5rem; }
  .blog-list { list-style: none; padding: 0; margin: 0; }
  .blog-list li { padding: 1.1rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .blog-list h3 { margin: 0 0 0.3rem; font-size: 1.2rem; line-height: 1.3; }
  .blog-list p { margin: 0 0 0.3rem; font-size: 0.95rem; }
  .blog-meta { font-size: 0.85rem; color: var(--global-text-color-light); }
  .blog-meta a { color: inherit; }
  .blog-tag { margin-left: 0.6rem; }
</style>

<p class="blog-intro">
  Occasional notes on what I am learning, research experiences, and personal reflections. Written in my own words, not as polished papers.
</p>

{%- if site.posts.size == 0 %}
<p>No posts yet. Check back soon.</p>
{%- else %}
<ul class="blog-list">
  {%- for post in site.posts %}
  {%- assign read_time = post.content | number_of_words | divided_by: 200 | plus: 1 %}
  <li>
    <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    {%- if post.description %}
    <p>{{ post.description }}</p>
    {%- endif %}
    <div class="blog-meta">
      {{ post.date | date: "%b %-d, %Y" }} · {{ read_time }} min read
      {%- for tag in post.tags %}
      <a class="blog-tag" href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}"><i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}</a>
      {%- endfor %}
    </div>
  </li>
  {%- endfor %}
</ul>
{%- endif %}
