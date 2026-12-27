---
layout: default
title: Team
nav_key: people
permalink: /people/
---

# Team

<p class="lead">The people I work with day to day.</p>

{% assign current = site.data.people | where: "status", "current" %}
{% assign previous = site.data.people | where: "status", "previous" %}
{% assign other = site.data.other_master_students | sort: "period" | reverse %}

<ul class="entries">
  {% for person in current %}
  <li class="entry person">
    {% if person.photo %}<img class="person-photo" src="{{ person.photo | relative_url }}" alt="">{% else %}<span class="person-photo person-badge" aria-hidden="true">{{ person.badge }}</span>{% endif %}
    <div>
      <h3><a href="{{ person.link }}">{{ person.name }}</a><span class="years">{{ person.period }}</span></h3>
      <p>{{ person.position }}. {{ person.topic }}</p>
      {% if person.note %}<p class="meta">{{ person.note }}</p>{% endif %}
    </div>
  </li>
  {% endfor %}
</ul>

<h2>Former</h2>
<ul class="rows">
  {% for person in previous %}
  <li>
    <span>{% if person.link %}<a href="{{ person.link }}">{{ person.name }}</a>{% else %}{{ person.name }}{% endif %}<br>
    <span class="meta">{{ person.position }}. {{ person.note }}</span></span>
    <span class="years">{{ person.period }}</span>
  </li>
  {% endfor %}
</ul>

<h2>Other supervision</h2>
<ul class="rows">
  {% for item in other %}
  <li>
    <span>{{ item.label }}<br>
    <span class="meta">{% if item.thesis_title %}Thesis: {{ item.thesis_title }}.{% else %}{{ item.note }}{% endif %}</span></span>
    <span class="years">{{ item.period }}</span>
  </li>
  {% endfor %}
</ul>
