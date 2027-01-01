---
layout: default
permalink: /publications/
title: Publications
nav: true
nav_order: 2
description: Selected publications by Shangyu Wu on large language models, retrieval, mobile systems, and storage. Includes author lists, paper links, and BibTeX.
---

<div class="sw">
  <div class="sw-heading">
    <h1>Selected publications</h1>
    <a class="sw-download" href="{{ '/assets/bib/shangyu-wu.bib' | relative_url }}" download>Download BibTeX <span aria-hidden="true">↓</span></a>
  </div>
  <p class="sw-meta">2022–2026 &nbsp;·&nbsp; <a href="{{ site.data.socials.dblp_url }}">Full record on DBLP <span aria-hidden="true">↗</span></a></p>
  <p class="sw-metrics"><strong>617</strong> total citations &nbsp;·&nbsp; h-index <strong>9</strong> &nbsp;·&nbsp; i10-index <strong>9</strong> <span>As of 20 December 2026</span></p>
  <p class="sw-key">* Co-first author &nbsp;&nbsp; † Corresponding author</p>
  <div class="sw-pubs">
    {% bibliography --query @*[selected=true]* %}
  </div>
</div>
