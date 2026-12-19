---
layout: page
permalink: /people/
title: people
description:
nav: true
nav_order: 3
---

<div class="pi-card">
  <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Jaeson Jang">
  <div>
    <h3>Jaeson Jang <span class="ko">장재선</span></h3>
    <p class="role">Principal Investigator</p>
    <p>Jaeson leads Jang Lab at the Brain Science Institute, KIST, where the lab studies humans and AI side by side.</p>
    <p><a href="mailto:jaesonjang@kist.re.kr">jaesonjang@kist.re.kr</a></p>
  </div>
</div>

<h2>Members</h2>

<div class="people-grid">
  {% for p in site.data.people.members %}
    <div class="person">
      {% if p.photo %}
        <img class="avatar" src="{{ '/assets/img/' | append: p.photo | relative_url }}" alt="{{ p.name }}">
      {% else %}
        <div class="avatar" aria-hidden="true">{{ p.initials }}</div>
      {% endif %}
      <div class="name">{{ p.name }}</div>
      <div class="role">{{ p.role }}</div>
    </div>
  {% endfor %}
</div>

<h2>Alumni</h2>

<ul class="alumni">
  {% for p in site.data.people.alumni %}
    <li>
      <b>{{ p.name }}</b> · {{ p.role }}, {{ p.period }}
    </li>
  {% endfor %}
</ul>
