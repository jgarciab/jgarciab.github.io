---
layout: default
title: CV
nav_key: cv
permalink: /cv/
---

<div class="cv">
<h1>CV</h1>
<p><a href="https://www.overleaf.com/read/kjsspxbkgdtk">Full CV</a> · <a href="https://scholar.google.nl/citations?user=vdV5FNsAAAAJ&hl=en">Google Scholar</a></p>

{% for section in site.data.cv %}
<h2>{{ section.title }}</h2>
{% if section.type == "map" %}
<dl class="cv-map">
  {% for item in section.contents %}<dt>{{ item.name }}</dt><dd>{{ item.value }}</dd>{% endfor %}
</dl>
{% elsif section.render == "yearly_items" %}
<ul class="cv-awards">
  {% for item in section.contents %}
  <li><strong>{{ item.year }}</strong>
    <ul>
      {% for award in item.items %}
      <li>{% if award.url %}{{ award.text_before }}<a href="{{ award.url }}">{{ award.link_text }}</a>{{ award.text_after }}{% else %}{{ award }}{% endif %}</li>
      {% endfor %}
    </ul>
  </li>
  {% endfor %}
</ul>
{% elsif section.render == "rows" %}
<ul class="rows">
  {% for item in section.contents %}
  <li><span>{% if item.url %}{{ item.text_before }}<a href="{{ item.url }}">{{ item.link_text }}</a>{{ item.text_after }}{% else %}{{ item.text }}{% endif %}</span><span class="years">{{ item.year }}</span></li>
  {% endfor %}
</ul>
{% else %}
<ul class="entries">
  {% for item in section.contents %}
  <li class="entry">
    <h3>{{ item.title }}<span class="years">{{ item.year }}</span></h3>
    <p class="meta">{{ item.institution }}</p>
    {% if item.description_format == "paragraph" %}<p>{{ item.description | join: " " }}</p>
    {% elsif item.description %}<ul>{% for desc in item.description %}<li>{{ desc }}</li>{% endfor %}</ul>{% endif %}
  </li>
  {% endfor %}
</ul>
<h2>Teaching</h2>
<ul class="rows">
  {% for item in site.data.teaching_main %}
  <li><span><a href="{{ item.url }}">{{ item.title }}</a>, {{ item.institution }}</span><span class="years">{{ item.years }}</span></li>
  {% endfor %}
</ul>
{% endif %}
{% endfor %}
</div>
