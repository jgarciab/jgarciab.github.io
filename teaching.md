---
layout: default
title: Teaching
nav_key: teaching
permalink: /teaching/
---

# Teaching

<p class="lead">I teach network science, machine learning, digital data, and visualization, from bachelor's courses to workshops for professionals.</p>

<ul class="entries">
  {% for item in site.data.teaching_main %}
  <li class="entry">
    <h3><a href="{{ item.url }}">{{ item.title }}</a><span class="years">{{ item.years }}</span></h3>
    {% if item.description %}<p>{{ item.description }}</p>{% endif %}
    <p class="meta">{{ item.level }} · {{ item.institution }}</p>
  </li>
  {% endfor %}
</ul>

## Interactive apps

I build small browser apps that make core ideas visible, such as [community detection](https://javier.science/marimo_community_detection/), [the bias–variance tradeoff](https://javier.science/marimo_bias_variance_app/), and [Schelling segregation](https://javier.science/marimo_schelling/). [See all {{ site.data.apps | size }} apps](/apps/).

## Other courses and workshops

<ul class="rows">
  {% for item in site.data.teaching_other %}
  <li><span><a href="{{ item.url }}">{{ item.title }}</a>{% if item.institution %}, {{ item.institution }}{% endif %}</span><span class="years">{{ item.years }}</span></li>
  {% endfor %}
</ul>
