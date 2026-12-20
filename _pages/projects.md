---
layout: page
title: research
permalink: /research/
description:
nav: true
nav_order: 1
---

<div class="research-list">
  {% for r in site.data.research %}
    <div class="research-item">
      <h3><span class="research-topic">{{ r.topic }}</span> {{ r.question }}</h3>
      <p>{{ r.text | replace: ". ", ".<br>" }}</p>
    </div>
  {% endfor %}
</div>
