---
layout: page
title: Blog
permalink: /blog/
description: >-
  Blog of Tien Nguyen Dinh: notes on quantum optics, quantum error correction,
  superconducting qubits and numerical physics, plus essays in English and Vietnamese.
---

What I talk about when I talk about physics. Posts come in two flavours:
**non-relativistic** (physics, maths and code) and **relativistic** (everything else).

{% assign sections = "non-relativistic|Non-relativistic|Physics, maths and code;relativistic|Relativistic|Essays, stories and the rest" | split: ";" %}
{% assign date_format = site.minima.date_format | default: "%b %-d, %Y" %}
{% for s in sections %}
{% assign parts = s | split: "|" %}{% assign key = parts[0] %}
<h2 id="{{ parts[0] }}" class="post-list-heading">{{ parts[1] }} <small class="section-note">· {{ parts[2] }}</small></h2>
<ul class="post-list">
{%- for post in site.categories[key] %}
  {%- assign y = post.date | date: "%Y" | plus: 0 %}
  <li>
    <span class="post-meta">{% if y > 1999 %}{{ post.date | date: date_format }}{% else %}Old notebook{% endif %}{% if post.lang == "vi" %} · Tiếng Việt{% endif %}</span>
    <h3><a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
    {%- if post.description %}<p class="post-excerpt">{{ post.description | escape }}</p>{% endif %}
  </li>
{%- endfor %}
</ul>
{% endfor %}

<p class="rss-subscribe">Subscribe <a href="{{ '/feed.xml' | relative_url }}">via RSS</a>.</p>
