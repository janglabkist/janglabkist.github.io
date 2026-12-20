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
      Jaeson leads Jang Lab at the Brain Science Institute, KIST, and is an Assistant Professor at UST.<br>
      We study humans and AI side by side, from number sense to sycophancy.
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
      <li><span>2025–</span> <div>Assistant Professor<br>Division of Bio-Medical Science, UST</div></li>
      <li><span>2024–</span> <div>Senior Researcher (PI)<br>Brain Science Institute, KIST</div></li>
      <li><span>2022–2024</span> <div>Postdoctoral Researcher, Brown University<br>(Advisor: Thomas Serre)</div></li>
      <li><span>2020–2021</span> Research Scientist, Looxid Labs</li>
    </ul>
  </div>
  <div>
    <h4>Education</h4>
    <ul class="cv-list">
      <li><span>2020</span> <div>Ph.D., Bio and Brain Engineering, KAIST<br>(Advisor: Se-Bum Paik)</div></li>
      <li><span>2016</span> <div>M.S., Bio and Brain Engineering, KAIST<br>(Advisor: Se-Bum Paik)</div></li>
      <li><span>2014</span> B.S., Bio and Brain Engineering and Mathematical Sciences, KAIST</li>
    </ul>
  </div>
</div>

<h2>Members</h2>

<div class="people-grid">
  {% for p in site.data.people.members %}
    <div class="person">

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
