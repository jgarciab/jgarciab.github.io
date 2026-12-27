---
layout: default
title: Research
nav_key: research
permalink: /research/
redirect_from:
  - /projects/machine-learning-social-science/
  - /projects/networks-and-inequality/
  - /projects/taxation-and-economic-crime/
  - /projects/odissei-social-data-science/
  - /projects/corporate-networks/
  - /projects/stochasticity-genetic-networks/
---

# Research

<p class="lead">I study how networks shape inequality, polarization, and economic power, using population registers, digital traces, and corporate records.</p>

{% assign current = site.data.research | where: "status", "current" %}
{% assign previous = site.data.research | where: "status", "previous" %}

{% for item in current %}{% include research_box.html item=item %}{% endfor %}

<h2>Earlier work</h2>
{% for item in previous %}{% include research_box.html item=item %}{% endfor %}

<h2>Grants</h2>
<ul class="rows">
  {% for grant in site.data.grants %}
  <li>
    <span>{% if grant.url %}<a href="{{ grant.url }}">{{ grant.name }}</a>{% else %}{{ grant.name }}{% endif %}<br>
    <span class="meta">{{ grant.funder }} · {{ grant.role }}{% if grant.amount %} · {{ grant.amount }}{% endif %}</span></span>
    <span class="years">{{ grant.period }}</span>
  </li>
  {% endfor %}
</ul>
