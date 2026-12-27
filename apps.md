---
layout: default
title: Apps
nav_key: apps
permalink: /apps/
---

# Apps

<p>Interactive apps for teaching core ideas in prediction, network science, and computational social science.</p>

<div class="apps-grid">
  {% for item in site.data.apps %}
    {% include app_tile.html item=item %}
  {% endfor %}
</div>
