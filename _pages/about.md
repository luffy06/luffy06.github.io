---
layout: default
title: About
permalink: /
description: Shangyu Wu, postdoctoral researcher in computer science at MBZUAI. I study efficient language model inference, retrieval, and storage systems.
---

<div class="sw">
  <section class="sw-hero" aria-labelledby="sw-name">
    <div>
      <h1 id="sw-name">Shangyu Wu</h1>
      <p class="sw-byline">Postdoctoral Associate I in Computer Science</p>
      <p class="sw-affiliation">Mohamed bin Zayed University of Artificial Intelligence<br>Abu Dhabi, United Arab Emirates</p>
      <div class="sw-links">
        <a href="mailto:{{ site.data.socials.email }}">{{ site.data.socials.email }}</a>
        <a href="https://orcid.org/{{ site.data.socials.orcid_id }}">ORCID</a>
        <a href="{{ site.data.socials.dblp_url }}">DBLP</a>
        <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
        <a href="{{ site.data.socials.cv_pdf | relative_url }}" download>CV (PDF) <span aria-hidden="true">↓</span></a>
      </div>
    </div>
    {% include memory-stack.liquid %}
  </section>
  <div class="sw-intro">
    <p>I study how to run large language models efficiently when memory and compute are limited. My research spans KV cache management, retrieval-augmented generation, and mobile agents. I also work on learned indexes and flash storage.</p>
    <p>I work with Prof. Chun Jason Xue at MBZUAI. I earned my PhD in Computer Science at City University of Hong Kong in 2025, advised by Prof. Chun Jason Xue and Prof. Tei-Wei Kuo.</p>
  </div>
  <section aria-labelledby="highlights">
    <div class="sw-section"><h2 id="highlights">Research highlights</h2><a href="{{ '/publications/' | relative_url }}">Selected publications <span aria-hidden="true">→</span></a></div>
    <div class="sw-row">
      <h3>Efficient inference</h3>
      <p>How many layers does a language model need for a given input? <a href="{{ '/publications/' | relative_url }}#huang2026raee">RAEE</a> uses information from similar examples to guide early exits. <a href="{{ '/publications/' | relative_url }}#du2025flexinfer">FlexInfer</a> explores how to run language models on devices with limited memory.</p>
    </div>
    <div class="sw-row">
      <h3>Retrieval</h3>
      <p><a href="{{ '/publications/' | relative_url }}#wu2024refusion">ReFusion</a> integrates retrieved representations into language models. Our <a href="{{ '/publications/' | relative_url }}#wu2026ragsurvey">survey of retrieval-augmented generation</a> examines how NLP systems retrieve information and how researchers evaluate them.</p>
    </div>
    <div class="sw-row">
      <h3>Data systems</h3>
      <p><a href="{{ '/publications/' | relative_url }}#wu2022nfl">NFL</a> uses distribution transformation to make learned indexes more robust. <a href="{{ '/publications/' | relative_url }}#li2026coldcode">ColdCode</a> explores how encoding infrequently accessed data can improve the reliability and lifetime of 3D NAND flash.</p>
    </div>
  </section>
  <section aria-labelledby="recognition">
    <div class="sw-section"><h2 id="recognition">Recognition</h2><a href="{{ '/cv/' | relative_url }}">View CV <span aria-hidden="true">→</span></a></div>
    <div class="sw-row"><h3>ACM RACS 2026</h3><p>Our paper <a href="{{ '/publications/' | relative_url }}#li2026hbfsim">HBFSim</a>, on simulating high-bandwidth flash in memory hierarchies for large language models, received the <strong>Best Paper Award</strong>.</p></div>
  </section>
</div>
