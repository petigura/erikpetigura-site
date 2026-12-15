---
title: Research
permalink: /research/
banner: /assets/img/b25591_90c56.jpg
subtitle: Understanding the diversity of planets in the universe
---

<div class="cards">
{% for r in site.data.research %}
  <a class="card" href="{{ r.url | relative_url }}">
    <img src="{{ r.image | relative_url }}" alt="" loading="lazy">
    <strong>{{ r.title }}</strong>
    <span>{{ r.summary }}</span>
  </a>
{% endfor %}
</div>
