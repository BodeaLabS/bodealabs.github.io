---
layout: page
title: publications
permalink: /publications/
nav: true
nav_order: 3
---

<style>
.post-title, .post-header, .post-description { display: none !important; }
.publications h2.bibliography { display: none; }
.publications .abbr { display: none; }
.publications .periodical, .publications .periodical em { color: var(--global-theme-color); font-weight: 700; }
.publications .periodical { margin-bottom: 0.15rem; }
.publications .title { font-weight: 600; }
.pub-all { margin: 0 0 2rem; display: flex; flex-wrap: wrap; gap: 0.75rem; }
.pub-all a { display: inline-block; padding: 0.5rem 1.2rem; border: 1.5px solid var(--global-theme-color); border-radius: 6px; background: var(--global-theme-color); color: #fff !important; text-decoration: none !important; font-weight: 700; transition: all 0.2s; }
.pub-all a:hover { transform: translateY(-2px); box-shadow: 0 6px 16px rgba(0,0,0,0.25); }
.lab-tag { display: inline-block; margin-right: 0.4rem; padding: 0.1rem 0.5rem; border-radius: 4px; font-size: 0.7rem; font-weight: 700; letter-spacing: 0.03em; color: #fff; vertical-align: middle; }
.pub-all .lab-tag { margin: 0 0.5rem 0 0; padding: 0.1rem 0.5rem; font-size: 0.7rem; font-weight: 700; letter-spacing: 0.03em; line-height: 1.4; color: #fff !important; text-decoration: none !important; vertical-align: middle; }
.lab-tag.cnd { background: #A87600; }
.lab-tag.mng { background: #C0272D; }
.publications .links a { border: none !important; background: none !important; box-shadow: none !important; padding: 0 !important; color: var(--global-text-color) !important; font-weight: 400; text-decoration: underline !important; text-underline-offset: 3px; cursor: pointer; }
.publications .periodical .links { display: inline; margin-left: 0.6rem; }
.publications .links a::after { content: " \2197"; }
.pub-heading { margin: 0 0 1rem; }
</style>

<div class="pub-all">
<a href="https://scholar.google.com/citations?user=n7b6d94AAAAJ&amp;hl=en&amp;view_op=list_works&amp;sortby=pubdate" target="_blank" rel="noopener"><span class="lab-tag cnd">CND</span> Liviu: full list on Google Scholar →</a>
<a href="https://scholar.google.com/citations?hl=en&amp;user=g_jV6cYAAAAJ&amp;view_op=list_works&amp;sortby=pubdate" target="_blank" rel="noopener"><span class="lab-tag mng">MNG</span> Gabriela: full list on Google Scholar →</a>
</div>

<h2 class="pub-heading">Selected publications</h2>

<div class="publications">
{% bibliography --query @*[selected=true] %}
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
