---
layout: page
permalink: /publications/
title: publications
description: "* equal contribution, † co-corresponding authors"
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<div class="publications">

<h2 class="pub-period">At KIST</h2>

{% bibliography --query @*[period=kist] %}

<h2 class="pub-period">Before KIST</h2>

{% bibliography --query @*[period=prekist] %}

</div>
