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
    <h3>Jaeson Jang, Ph.D. <span class="ko">장재선</span></h3>
    <p class="role">Principal Investigator</p>
    <p>
      Jaeson leads Jang Lab at the Brain Science Institute, KIST, and is an Assistant Professor at UST. He studies humans and AI side by side, from
      number sense to large language models.
    </p>
    <p>
      <a href="mailto:jaesonjang@kist.re.kr">jaesonjang@kist.re.kr</a> ·
      <a href="https://scholar.google.com/citations?user=2f7KAdQAAAAJ">Google Scholar</a>
    </p>
  </div>
</div>

<div class="cv-cols">
  <div>
    <h4>Positions</h4>
    <ul class="cv-list">
      <li><span>2025–</span> Assistant Professor, Division of Bio-Medical Science, UST</li>
      <li><span>2024–</span> Senior Researcher (PI), Brain Science Institute, KIST</li>
      <li><span>2022–2024</span> Postdoctoral Researcher, Brown University (Thomas Serre)</li>
      <li><span>2020–2021</span> Research Scientist, Looxid Labs</li>
    </ul>
  </div>
  <div>
    <h4>Education</h4>
    <ul class="cv-list">
      <li><span>2020</span> Ph.D., Bio and Brain Engineering, KAIST (Se-Bum Paik)</li>
      <li><span>2016</span> M.S., Bio and Brain Engineering, KAIST</li>
      <li><span>2014</span> B.S., Bio and Brain Engineering and Mathematical Sciences, KAIST</li>
    </ul>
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
