---
permalink: /software/
title: "Software"
classes: wide software-page
---

Open-source scientific software I have contributed to, developed with the [Forli Lab](https://forlilab.org/) at Scripps Research and the LIDeB group at the National University of La Plata.

<div class="software-grid">
{% for s in site.data.software %}
  <div class="software-card" id="{{ s.id }}">
    <div class="software-card__logo">
      {% if s.logo %}
        <img src="{{ s.logo | relative_url }}" alt="{{ s.name }} logo" loading="lazy">
      {% else %}
        <span class="software-card__badge">{{ s.name }}</span>
      {% endif %}
    </div>
    <h3 class="software-card__name">{{ s.name }}</h3>
    <p class="software-card__desc">{{ s.description }}</p>
    <div class="software-card__links">
      <a href="{{ s.repo }}" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
      {% if s.docs %}<a href="{{ s.docs }}" target="_blank" rel="noopener"><i class="fas fa-book" aria-hidden="true"></i> Docs</a>{% endif %}
      <a href="https://doi.org/{{ s.doi }}" target="_blank" rel="noopener"><i class="fas fa-file-alt" aria-hidden="true"></i> Paper</a>
      <a href="{{ '/publications/' | relative_url }}#pub-{{ s.pub }}"><i class="fas fa-list" aria-hidden="true"></i> Publication [{{ s.pub }}]</a>
    </div>
  </div>
{% endfor %}
</div>
