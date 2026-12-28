---
layout: page
title: our research
permalink: /research/
description: Research themes of the CNDynamics and MNG labs at the University of Tasmania.
nav: true
nav_order: 2
---

<style>
.rs-intro{font-size:1.05rem;line-height:1.6;max-width:760px;margin:0 auto 1.5rem;text-align:center;}
.rs-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.25rem;margin:1.5rem 0;}
.rs-card{border:1.5px solid rgba(128,128,128,0.3);border-radius:12px;padding:1.25rem;display:flex;flex-direction:column;gap:0.5rem;transition:all 0.2s;}
.rs-card:hover{border-color:rgba(128,128,128,0.7);transform:translateY(-3px);}
.rs-card h3{margin:0;font-size:1.15rem;font-weight:700;}
.rs-lab{margin:0;font-size:0.85rem;font-weight:700;color:var(--global-theme-color);}
.rs-card p{margin:0;font-size:0.95rem;line-height:1.5;}
.rs-btn{align-self:flex-start;margin-top:0.4rem;padding:0.35rem 0.9rem;border:1.5px solid currentColor;border-radius:6px;font-size:0.9rem;text-decoration:none;}
@media (max-width:700px){.rs-grid{grid-template-columns:1fr;}}
</style>

<p class="rs-intro">Our two labs approach the brain from complementary angles: how its immune cells adapt and fail, and how its genome is regulated during development and disease. Together, we aim to identify the mechanisms that drive neurodevelopmental and neurodegenerative conditions.</p>

<div class="rs-grid">
<div class="rs-card">
<p class="rs-lab">CNDynamics Lab</p>
<h3>Microglial metabolism and protein homeostasis</h3>
<p>How microglia adapt their metabolism, protein homeostasis and cellular responses in the healthy brain and in conditions such as Alzheimer's disease, frontotemporal dementia and multiple sclerosis.</p>
<a class="rs-btn" href="/cndynamics/">Visit lab →</a>
</div>
<div class="rs-card">
<p class="rs-lab">CNDynamics Lab</p>
<h3>Multi-omic and imaging datasets for AI</h3>
<p>We build multi-omic and imaging datasets for AI approaches and validate their predictions, to identify which microglial states drive disease.</p>
<a class="rs-btn" href="/cndynamics/">Visit lab →</a>
</div>
<div class="rs-card">
<p class="rs-lab">MNG Lab</p>
<h3>Retrotransposons in neural development</h3>
<p>How mobile genetic elements are regulated during neural development, and what they do to neural cells.</p>
<a class="rs-btn" href="/mng/">Visit lab →</a>
</div>
<div class="rs-card">
<p class="rs-lab">MNG Lab</p>
<h3>Retrotransposons in the diseased brain</h3>
<p>The mechanisms that link retrotransposon activity to brain development and disease.</p>
<a class="rs-btn" href="/mng/">Visit lab →</a>
</div>
</div>

{% comment %}
To show the project cards, delete this line, the closing endcomment line below, and the nine placeholder files in the _projects folder.

<h2 style="margin-top:2rem;">Projects</h2>

<div class="projects">
{% assign sorted_projects = site.projects | sort: "importance" %}
<div class="row row-cols-1 row-cols-md-3">
{% for project in sorted_projects %}
  {% include projects.liquid %}
{% endfor %}
</div>
</div>
{% endcomment %}
