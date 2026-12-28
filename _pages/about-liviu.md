---
layout: page
title: Dr. Liviu-Gabriel Bodea
permalink: /team/liviu/
nav: false
---

<style>
.post-title, .post-header, .post-description { display: none !important; }
.cd-banner { width: 100%; border-radius: 12px; overflow: hidden; margin: 0 0 1.25rem; }
.cd-banner img { width: 100%; aspect-ratio: 6.8 / 1; object-fit: cover; display: block; }
.cd-head { text-align: center; margin: 0 0 1.5rem; }
.cd-head .cd-full { display: block; margin-top: 0.5rem; font-size: 1.15rem; font-weight: 700; }
.cd-sec { text-align: center; margin: 2.25rem 0 1rem; }
.cd-text { max-width: 760px; margin: 0 auto; }
.cd-text p { margin: 0 0 1rem; }
.cd-themes { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1.25rem; max-width: 760px; margin: 1.25rem auto 0; }
@media (max-width: 700px) { .cd-themes { grid-template-columns: 1fr; } }
.cd-theme { border: 1.5px solid rgba(128,128,128,0.3); border-radius: 12px; padding: 1.1rem 1.25rem; }
.cd-theme b { display: block; margin-bottom: 0.4rem; color: var(--global-theme-color); }
.cd-theme p { margin: 0; font-size: 0.95rem; }
.cd-pi { position: relative; display: flex; align-items: center; gap: 1.25rem; max-width: 560px; margin: 0 auto; padding: 1rem 1.25rem; border: 1.5px solid rgba(128,128,128,0.3); border-radius: 12px; cursor: pointer; transition: all 0.2s; }
.cd-pi:hover { border-color: rgba(128,128,128,0.7); transform: translateY(-3px); }
.cd-pi img { width: 130px; height: 130px; object-fit: cover; border-radius: 6px; flex-shrink: 0; }
.cd-pi .cd-name a { color: var(--global-theme-color); font-weight: 700; text-transform: uppercase; text-decoration: none; }
.cd-pi .cd-name a::after { content: ""; position: absolute; inset: 0; }
.cd-pi p { margin: 0.2rem 0; font-size: 0.9rem; }
.cd-pi .cd-links a { position: relative; z-index: 2; color: var(--global-theme-color); font-weight: 700; text-decoration: underline; text-underline-offset: 3px; }
.cd-pi .cd-links a::after { content: " \2197"; }
@media (max-width: 560px) { .cd-pi { flex-direction: column; text-align: center; } }
.cd-team { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; max-width: 760px; margin: 0 auto; text-align: center; }
@media (max-width: 700px) { .cd-team { grid-template-columns: 1fr; } }
.cd-member { border: 1.5px solid rgba(128,128,128,0.3); border-radius: 12px; padding: 0.9rem 1rem; }
.cd-member img, .cd-ph { display: block; width: 110px; height: 110px; margin: 0 auto 0.6rem; border-radius: 6px; object-fit: cover; }
.cd-ph { display: flex; align-items: center; justify-content: center; font-size: 1.8rem; font-weight: 600; color: var(--global-text-color); background: rgba(128,128,128,0.2); }
.cd-member b { display: block; color: var(--global-theme-color); text-transform: uppercase; font-size: 0.95rem; }
.cd-member span { font-size: 0.9rem; }
.cd-btns { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.75rem; margin: 2rem 0 1rem; }
.cd-btns a { display: inline-block; padding: 0.5rem 1.2rem; border: 1.5px solid var(--global-theme-color); border-radius: 6px; background: var(--global-theme-color); color: #fff !important; text-decoration: none !important; font-weight: 700; transition: all 0.2s; }
.cd-btns a:hover { transform: translateY(-2px); box-shadow: 0 6px 16px rgba(0,0,0,0.25); }
.cd-btns a.alt { background: none; color: var(--global-theme-color) !important; }
.cd-btns a.alt:hover { background: var(--global-theme-color); color: #fff !important; }
.lab-tag { display: inline-block; margin-right: 0.4rem; padding: 0.1rem 0.5rem; border-radius: 4px; font-size: 0.7rem; font-weight: 700; letter-spacing: 0.03em; color: #fff; vertical-align: middle; }
.lab-tag.cnd { background: #A87600; }
.lab-tag.mng { background: #C0272D; }
.publications h2.bibliography { display: none; }
.publications .abbr { display: none; }
.publications .periodical, .publications .periodical em { color: var(--global-theme-color); font-weight: 700; }
.publications .periodical { margin-bottom: 0.15rem; }
.publications .periodical .links { display: inline; margin-left: 0.6rem; }
.publications .title { font-weight: 600; }
.publications .links a { border: none !important; background: none !important; box-shadow: none !important; padding: 0 !important; color: var(--global-text-color) !important; font-weight: 400; text-decoration: underline !important; text-underline-offset: 3px; cursor: pointer; }
.publications .links a::after { content: " \2197"; }
.bp-top { display: grid; grid-template-columns: 240px 1fr; gap: 1.75rem; align-items: center; max-width: 760px; margin: 0 auto 1rem; }
@media (max-width: 700px) { .bp-top { grid-template-columns: 1fr; text-align: center; } }
.bp-top img { width: 100%; max-width: 240px; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 10px; margin: 0 auto; display: block; }
.bp-name { margin: 0 0 0.3rem; font-size: 1.6rem; font-weight: 700; color: var(--global-theme-color); text-transform: uppercase; }
.bp-top p { margin: 0.25rem 0; }
.bp-links a { color: var(--global-theme-color); font-weight: 700; text-decoration: underline; text-underline-offset: 3px; margin-right: 0.9rem; }
.bp-links a::after { content: " \2197"; }
.bp-tags { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.6rem; max-width: 760px; margin: 1rem auto 0; }
.bp-tags span { border: 1.5px solid rgba(128,128,128,0.3); border-radius: 999px; padding: 0.25rem 0.9rem; font-size: 0.9rem; }
.bp-list { max-width: 760px; margin: 0 auto; padding-left: 1.2rem; }
.bp-list li { margin-bottom: 0.6rem; }
</style>

<div class="bp-top">
<img src="/assets/img/Liviu-photo.jpg" alt="Dr. Liviu-Gabriel Bodea">
<div>
<p class="bp-name">Dr. Liviu-Gabriel Bodea</p>
<p>Senior Research Fellow</p>
<p><span class="lab-pill">CNDynamics Lab</span> Head</p>
<p>Menzies Institute for Medical Research, University of Tasmania</p>
<p>Office 437c, 15-17 Liverpool Street, Hobart TAS 7000, Australia</p>
<p>✉ liviu.bodea (at) utas.edu.au</p>
<p class="bp-links"><a href="https://scholar.google.com/citations?user=n7b6d94AAAAJ&amp;hl=en" target="_blank" rel="noopener">Google Scholar</a><a href="https://www.linkedin.com/in/liviu-gabriel-bodea/" target="_blank" rel="noopener">LinkedIn</a></p>
</div>
</div>

<h2 class="cd-sec">Biography</h2>

<div class="cd-text">
<p>Liviu is a Senior Research Fellow and head of the Cellular Neuroimmunometabolism Dynamics (CNDynamics) Lab at the Menzies Institute for Medical Research, University of Tasmania, where he is building an independent research group. He also holds an Honorary Senior Research Fellowship at the University of Queensland.</p>
<p>He completed his undergraduate studies in Romania and earned his PhD (Dr. rer. nat.) at the University of Bonn under Prof. Harald Neumann, working on microglia physiology, with first-author papers in Cell and the Journal of Neuroscience. He was then recruited to Australia by Prof. Jürgen Götz as the Peter Hilton Early Career Fellow in Ageing Dementia Research at the Queensland Brain Institute, where he secured an NHMRC Project Grant, an NHMRC Ideas Grant and a Dementia Australia Research Foundation Mid-Career Fellowship, and published in Aging Cell, EMBO Journal and Nature Reviews Neuroscience. He later led the Microglia Metabolic Reprogramming and Proteostasis Research Team within Assoc. Prof. Karin Borges' lab at the University of Queensland, before joining Menzies.</p>
<p>His research spans microglial biology, protein homeostasis, metabolic reprogramming and retrotransposon activation across neurological conditions, including Alzheimer's disease, frontotemporal dementia, Parkinson's disease and multiple sclerosis. He has developed and analysed in vivo and in vitro models, from stable cell lines and primary cultures to in-house CRISPR-generated mouse models. He has 27 peer-reviewed publications and has attracted about AU$2.4 million in funding, and he is Co-Chair of the Australasian Neuroscience Society Communications Committee.</p>
</div>

<h2 class="cd-sec">Research interests</h2>

<div class="bp-tags">
<span>Microglia</span><span>Protein homeostasis</span><span>Metabolic reprogramming</span><span>Retrotransposons</span><span>Alzheimer's disease</span><span>Frontotemporal dementia</span><span>Parkinson's disease</span><span>Multiple sclerosis</span>
</div>

<h2 class="cd-sec">Selected publications</h2>

<div class="publications">
{% bibliography --query @*[liviu_selected=true] %}
</div>

<div class="cd-btns">
<a href="/publications/">our publications</a>
<a href="/cndynamics/">CNDynamics lab</a>
<a class="alt" href="/team/">meet the team</a>
<a class="alt" href="/join-us/">join us</a>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  var labs = {
"quek2026editorial":"CND",
"burgener2025caspase":"CND",
"albornoz2025complement":"MNG",
"keshvari2024reversible":"CND",
"leinenga2024scanning":"CND",
"bodea2024line":"CND+MNG",
"bodea2024dreadd":"CND",
"madrid2024muscarinic":"MNG",
"leinenga2023transcriptional":"CND",
"middeldorp2023neuron":"CND",
"carlisle2023three":"CND",
"gerdes2023locus":"MNG",
"bodea2023editorial":"MNG",
"rasmussen2022early":"CND+MNG",
"milner2022isolation":"CND",
"billon2022somatic":"MNG",
"evans2021novo":"CND",
"bajracharya2021tau":"CND",
"evans2021altered":"CND",
"tolve2021bcl11a":"MNG",
"smits2021sarscov2":"MNG",
"evans2020cell":"CND",
"benetatos2020pten":"CND",
"leinenga2020delivery":"CND",
"linnartz2019trem2":"CND",
"evans2019decreased":"CND",
"polanco2018amyloid":"CND",
"gotz2018rodent":"CND",
"bodea2018retrotransposon":"MNG",
"bodea2017accelerated":"CND",
"richardson2017heritable":"MNG",
"kempen2017neuronal":"MNG",
"bodea2016tau":"CND",
"capurro2015computational":"CND",
"bodea2015establishing":"MNG",
"upton2015ubiquitous":"MNG",
"bodea2014neurodegeneration":"CND",
"bodea2014reelin":"MNG",
"zhang2013integrated":"CND",
"kopatz2013siglec":"CND",
"cojocaru2013water":"CND",
"barry2013meeting":"MNG",
"linnartz2012microglial":"CND",
"bodea2012organotypic":"MNG",
"blaess2011temporal":"MNG",
"dinu2011adapted":"MNG",
"dragomir2007effect":"CND+MNG"
  };
  document.querySelectorAll(".publications .title").forEach(function (title) {
    var box = title.parentNode;
    box.style.display = "flex";
    box.style.flexDirection = "column";
    var per = box.querySelector(".periodical");
    var au = box.querySelector(".author");
    var links = box.querySelector(".links");
    if (per) { per.style.order = 1; }
    title.style.order = 2;
    if (au) { au.style.order = 3; }
    if (links && per) { per.appendChild(links); }
    else if (links) { links.style.order = 4; }
    var holder = box.id ? box : title.closest("[id]");
    var key = holder ? holder.id : null;
    if (key && labs[key] && per) {
      var frag = document.createDocumentFragment();
      labs[key].split("+").forEach(function (lab) {
        var tag = document.createElement("span");
        tag.className = "lab-tag " + lab.toLowerCase();
        tag.textContent = lab;
        frag.appendChild(tag);
      });
      per.insertBefore(frag, per.firstChild);
    }
  });
  document.querySelectorAll(".publications a[href*='doi.org']").forEach(function (a) {
    if (a.textContent.trim().length <= 20) { a.textContent = "link"; }
  });
});
</script>
