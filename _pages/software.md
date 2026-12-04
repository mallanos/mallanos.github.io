---
permalink: /software/
title: "Software"
classes: wide software-page
---

Open-source scientific software I have contributed to, developed with the [Forli Lab](https://forlilab.org/) at Scripps Research and the LIDeB group at the National University of La Plata.

<div class="software-grid">
{% for s in site.data.software %}
  {% assign multi = s.papers.size | minus: 1 %}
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
      {% for r in s.repos %}<a href="{{ r.url }}" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> {{ r.label }}</a>{% endfor %}
      {% if s.website %}<a href="{{ s.website }}" target="_blank" rel="noopener"><i class="fas fa-globe" aria-hidden="true"></i> Website</a>{% endif %}
      {% if s.docs %}<a href="{{ s.docs }}" target="_blank" rel="noopener"><i class="fas fa-book" aria-hidden="true"></i> Docs</a>{% endif %}
      {% for p in s.papers %}<a href="https://doi.org/{{ p.doi }}" target="_blank" rel="noopener"><i class="fas fa-file-alt" aria-hidden="true"></i> Paper{% if multi > 0 %} [{{ p.pub }}]{% endif %}</a>{% endfor %}
      <span class="software-card__pubs"><i class="fas fa-list" aria-hidden="true"></i> Publication{% if multi > 0 %}s{% endif %}
        {% for p in s.papers %}<a href="{{ '/publications/' | relative_url }}#pub-{{ p.pub }}">[{{ p.pub }}]</a>{% endfor %}</span>
    </div>
  </div>
{% endfor %}
</div>
