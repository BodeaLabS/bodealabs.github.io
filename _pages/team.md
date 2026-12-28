---
layout: page
title: team
permalink: /team/
nav: true
nav_order: 4
---

<style>
.post-title, .post-header { display: none !important; }
.tm-cols { display: grid; grid-template-columns: repeat(2, 1fr); gap: 2rem 2.5rem; max-width: 760px; margin: 1.5rem auto 3rem; align-items: center; grid-auto-flow: dense; }
@media (max-width: 760px) { .tm-cols { grid-template-columns: 1fr; } .tm-col .tm-person { grid-column: 1 !important; } }
.tm-col { display: contents; }
.tm-col:first-child .tm-person { grid-column: 1; }
.tm-col:last-child .tm-person { grid-column: 2; }
.tm-person > div:last-child { flex: 1; min-width: 0; }
.tm-col:first-child .tm-person { flex-direction: row-reverse; }
@media (max-width: 760px) { .tm-col:first-child .tm-person { flex-direction: row; } }
.tm-head { text-align: center; margin-top: 2rem; }
.tm-pi { position: relative; padding: 1rem; border: 1px solid var(--global-divider-color); border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.12); cursor: pointer; transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease; }
.tm-pi:hover { transform: translateY(-5px) rotate(-0.4deg); box-shadow: 0 10px 24px rgba(0,0,0,0.25); border-color: var(--global-theme-color); }
.tm-pi .tm-name a::after { content: ""; position: absolute; inset: 0; z-index: 1; border-radius: 12px; }
.tm-pi .tm-links, .tm-pi .tm-email { position: relative; z-index: 2; }
.tm-pi .tm-lab { display: flex; align-items: center; gap: 0.5rem; margin: 0.2rem 0 0.5rem; }
.tm-pi .lab-pill { flex: 1; padding: 0.35rem 0.8rem; font-size: 1rem; }
.tm-person { display: flex; align-items: center; gap: 1.25rem; }
.tm-person img, .tm-ph { width: 130px; height: 130px; flex: none; border-radius: 6px; object-fit: cover; }
.tm-ph { display: flex; align-items: center; justify-content: center; font-size: 2rem; font-weight: 600; color: var(--global-text-color); background: rgba(128,128,128,0.2); }
.tm-name { margin: 0 0 0.25rem; font-size: 1.1rem; font-weight: 600; letter-spacing: 0.04em; text-transform: uppercase; line-height: 1.25; color: var(--global-theme-color); }
.tm-name a { color: var(--global-theme-color) !important; text-decoration: underline !important; text-underline-offset: 4px; }
.tm-name a:hover { opacity: 0.75; }
.tm-person > a { display: flex; flex: none; }
.tm-title { margin: 0 0 0.3rem; font-size: 0.9rem; }
.tm-lab { margin: 0 0 0.3rem; font-size: 0.9rem; }
.tm-email { margin: 0 0 0.3rem; font-size: 0.85rem; }
.tm-links { margin: 0; font-size: 0.85rem; }
.tm-links a { text-decoration: underline; text-underline-offset: 3px; }
.tm-links a::after { content: " \2197"; }
.tm-links span { opacity: 0.5; margin: 0 0.4rem; }
</style>

<img src="/assets/img/Team_banner.jpg" alt="The Bodea Labs team" style="display: block; width: 100%; max-width: 650px; height: auto; margin: 0 auto 1rem; border-radius: 10px;">

<h2 class="tm-head">Principal Investigators</h2>

<div class="tm-cols">
<div class="tm-col">
<div class="tm-person tm-pi">
<a href="/team/liviu/"><img src="/assets/img/Liviu-photo.jpg" alt="Dr. Liviu-Gabriel Bodea"></a>
<div>
<p class="tm-name"><a href="/team/liviu/">Dr. Liviu-Gabriel Bodea</a></p>
<p class="tm-title">Senior Research Fellow</p>
<p class="tm-lab"><span class="lab-pill">CNDynamics Lab</span> Head</p>
<p class="tm-email">✉ liviu.bodea (at) utas.edu.au</p>
<p class="tm-links"><a href="https://scholar.google.com/citations?user=n7b6d94AAAAJ&amp;hl=en" target="_blank" rel="noopener">Google Scholar</a><span>|</span><a href="https://www.linkedin.com/in/liviu-gabriel-bodea/" target="_blank" rel="noopener">LinkedIn</a></p>
</div>
</div>
</div>
<div class="tm-col">
<div class="tm-person tm-pi">
<a href="/team/gabriela/"><img src="/assets/img/Gabriela-photo.jpg" alt="Dr. Gabriela O. Bodea"></a>
<div>
<p class="tm-name"><a href="/team/gabriela/">Dr. Gabriela O. Bodea</a></p>
<p class="tm-title">Senior Lecturer</p>
<p class="tm-lab"><span class="lab-pill mng">MNG Lab</span> Head</p>
<p class="tm-email">✉ gabriela.bodea (at) utas.edu.au</p>
<p class="tm-links"><a href="https://scholar.google.com/citations?user=g_jV6cYAAAAJ&amp;hl=en" target="_blank" rel="noopener">Google Scholar</a><span>|</span><a href="https://www.linkedin.com/in/gabriela-bodea-7a29334b/" target="_blank" rel="noopener">LinkedIn</a></p>
</div>
</div>
</div>
</div>

<h2 class="tm-head">Current Team</h2>

<div class="tm-cols">
<div class="tm-col">
<div class="tm-person">
<div class="tm-ph">PM</div>
<div>
<p class="tm-name">Pouria Mosaddeghi</p>
<p class="tm-title">PhD Student</p>
<p class="tm-lab"><span class="lab-pill">CNDynamics Lab</span></p>
<p class="tm-email">✉ pouria.mosaddeghi (at) utas.edu.au</p>
</div>
</div>
<div class="tm-person">
<div class="tm-ph">RW</div>
<div>
<p class="tm-name">Rochelle Woodland</p>
<p class="tm-title">PhD Student</p>
<p class="tm-lab"><span class="lab-pill">CNDynamics Lab</span></p>
</div>
</div>
<div class="tm-person">
<img src="/assets/img/SurbhiAgrawal-photo.jpg" alt="Surbhi Agarwal">
<div>
<p class="tm-name">Surbhi Agarwal</p>
<p class="tm-title">Research Assistant</p>
<p class="tm-lab"><span class="lab-pill">CNDynamics Lab</span></p>
</div>
</div>
</div>
<div class="tm-col">
<div class="tm-person">
<div class="tm-ph">MF</div>
<div>
<p class="tm-name">Mitra Farahmandnezhad</p>
<p class="tm-title">PhD Student</p>
<p class="tm-lab"><span class="lab-pill mng">MNG Lab</span></p>
<p class="tm-email">✉ mitra.farahmandnezhad (at) utas.edu.au</p>
</div>
</div>
<div class="tm-person">
<img src="/assets/img/JennySmith-photo.jpg" alt="Jenny Smith">
<div>
<p class="tm-name">Jenny Smith</p>
<p class="tm-title">Research Assistant</p>
<p class="tm-lab"><span class="lab-pill mng">MNG Lab</span></p>
</div>
</div>
</div>
</div>

<h2 class="tm-head">Alumni</h2>

<p style="text-align:center;"><em>(coming soon)</em></p>
