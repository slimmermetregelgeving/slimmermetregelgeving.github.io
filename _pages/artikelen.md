---
title: "Artikelen"
permalink: /artikelen/
layout: posts
entries_layout: list
redirect_from: /kennis/
---

{% for theme in site.data.navigation.footer_themes -%}
{%- assign key = theme.title | downcase -%}
<a href="{{ theme.url | relative_url }}" class="btn btn--inverse btn--small">{{ theme.title }} ({{ site.categories[key].size | default: 0 }})</a>
{% endfor %}
