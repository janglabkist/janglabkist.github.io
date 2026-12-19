---
layout: page
title: research
permalink: /research/
description:
nav: true
nav_order: 1
---

<div class="research-grid">
  {% for r in site.data.research %}
    <div class="research-card">
      <h3>{{ r.topic }}<br>{{ r.question }}</h3>
      <p>{{ r.text }}</p>
    </div>
  {% endfor %}
</div>
