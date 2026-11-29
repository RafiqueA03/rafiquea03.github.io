---
layout: page
permalink: /experience/
title: experience
description: Teaching and research experience.
nav: true
nav_order: 5
---

## Teaching

I am a **Graduate Teaching Assistant (GTA)** at Northeastern University London. I give lectures, run lab sessions and mark exams.

{% include courses.liquid %}

<br>

## Research & work experience

{% for e in site.data.cv.cv.sections.Experience %}

<div class="card mt-3 p-3">
  <div class="d-flex flex-wrap justify-content-between">
    <h3 class="mb-1" style="font-size:1.15rem;font-weight:600">{{ e.position }}</h3>
    <span class="text-muted">
      {{ e.start_date | append: '-01' | date: '%b %Y' }} –
      {% if e.end_date == 'present' %}present{% else %}{{ e.end_date | append: '-01' | date: '%b %Y' }}{% endif %}
    </span>
  </div>
  <div class="mb-2">
    {% if e.url %}<a href="{{ e.url }}">{{ e.company }}</a>{% else %}{{ e.company }}{% endif %}
    <span class="text-muted"> · {{ e.location }}</span>
  </div>
  {% if e.highlights %}
  <ul class="mb-0">
    {% for h in e.highlights %}<li>{{ h | markdownify | remove: '<p>' | remove: '</p>' }}</li>{% endfor %}
  </ul>
  {% endif %}
</div>
{% endfor %}
