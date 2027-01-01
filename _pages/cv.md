---
layout: default
permalink: /cv/
title: CV
nav: true
nav_order: 3
description: Shangyu Wu’s academic CV, including work experience, education, awards, reviewing, and granted patents.
---

{% assign cv = site.data.resume %}

<div class="sw">
  <div class="sw-heading">
    <h1>Curriculum vitae</h1>
    <a class="sw-download" href="{{ site.data.socials.cv_pdf | relative_url }}" download>Download CV (PDF) <span aria-hidden="true">↓</span></a>
  </div>
  <p class="sw-meta">{{ cv.basics.name }} &nbsp;·&nbsp; <a href="mailto:{{ cv.basics.email }}">{{ cv.basics.email }}</a></p>
  <div class="sw-section"><h2>Work experience</h2></div>
  {% for job in cv.work %}
  <div class="sw-row">
    <div class="sw-date">{% if job.startDate.size == 7 %}{{ job.startDate | append: '-01' | date: '%b %Y' }}{% else %}{{ job.startDate | date: '%-d %b %Y' }}{% endif %} – {% if job.endDate %}{{ job.endDate | date: '%-d %b %Y' }}{% else %}Present{% endif %}</div>
    <div><h3>{{ job.position }}</h3><p>{{ job.name }}, {{ job.location }}</p>{% if job.summary %}<p class="sw-note">{{ job.summary }}</p>{% endif %}</div>
  </div>
  {% endfor %}
  <div class="sw-section"><h2>Education</h2></div>
  {% for degree in cv.education %}
  <div class="sw-row">
    <div class="sw-date">{{ degree.startDate }} – {{ degree.endDate }}</div>
    <div>
      <h3>{{ degree.studyType }} in {{ degree.area }}</h3>
      <p>{{ degree.institution }}</p>
      {% if degree.advisors %}<p class="sw-note">Advisors &nbsp; {{ degree.advisors }}</p>{% endif %}
      {% if degree.advisor %}<p class="sw-note">Advisor &nbsp; {{ degree.advisor }}</p>{% endif %}
      {% if degree.dissertation %}<p class="sw-note">Dissertation &nbsp; <a href="{{ degree.url }}">{{ degree.dissertation }}</a></p>{% endif %}
    </div>
  </div>
  {% endfor %}
  <div class="sw-section"><h2>Selected publications</h2><a href="{{ '/publications/' | relative_url }}">View papers <span aria-hidden="true">→</span></a></div>
  <div class="sw-row"><div class="sw-date">2022 – 2026</div><p><a href="{{ '/publications/' | relative_url }}">Ten papers</a> on inference, retrieval, mobile agents, and storage systems.</p></div>
  <div class="sw-section"><h2>Awards</h2></div>
  {% for award in cv.awards %}
  <div class="sw-row">
    <div class="sw-date">{{ award.date }}</div>
    <div><h3><a href="{{ award.url }}">{{ award.title }}</a></h3><p>{{ award.awarder }}{% if award.summary %} · {{ award.summary }}{% endif %}</p></div>
  </div>
  {% endfor %}
  <div class="sw-section"><h2>Peer review</h2></div>
  {% for item in cv.reviewing %}
  <div class="sw-row"><h3>{{ item.role }}</h3><p>{{ item.venues | join: ' · ' }}</p></div>
  {% endfor %}
  <div class="sw-section"><h2>Granted patents</h2></div>
  {% for patent in cv.patents %}
  <div class="sw-row">
    <div class="sw-date">{{ patent.id }}<small>{{ patent.date | date: '%-d %b %Y' }}</small></div>
    <div><h3><a href="{{ patent.url }}">{{ patent.title }}</a></h3><p class="sw-note">{{ patent.inventors | replace: 'Shangyu Wu', '<strong>Shangyu Wu</strong>' }}</p></div>
  </div>
  {% endfor %}
</div>
