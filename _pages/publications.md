---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
You can also find my articles on [Google Scholar]({{ site.author.googlescholar }}).
{% endif %}

{% include base_path %}

{% for category in site.data.publications %}
## {{ category.name }}

<ul class="publication-list">
{% for publication in category.entries %}
  {% assign publication_url = publication.url %}
  {% if publication.doi %}
    {% assign publication_url = publication.doi | prepend: "https://doi.org/" %}
  {% elsif publication.pdf %}
    {% assign publication_url = publication.pdf | prepend: base_path %}
  {% endif %}
  <li>
    <p>
      <strong>{% if publication_url %}<a href="{{ publication_url | escape }}">{{ publication.title | escape }}</a>{% else %}{{ publication.title | escape }}{% endif %}</strong><br>
      {{ publication.authors | escape }}{% if publication.year %} ({{ publication.year }}){% endif %}.<br>
      {% if publication.venue %}<em>{{ publication.venue | escape }}</em>.{% endif %}
      {% if publication.status %}<em>{{ publication.status | escape }}</em>.{% endif %}
      {% if publication.doi %}<a href="https://doi.org/{{ publication.doi | escape }}">{{ publication.doi_label | default: "DOI" | escape }}</a>{% endif %}
      {% if publication.pdf %}{% if publication.doi %} &middot; {% endif %}<a href="{{ base_path }}{{ publication.pdf | escape }}">PDF</a>{% endif %}
      {% if publication.award %}<br><em>{{ publication.award | escape }}</em>{% endif %}
    </p>
  </li>
{% endfor %}
</ul>

{% endfor %}
