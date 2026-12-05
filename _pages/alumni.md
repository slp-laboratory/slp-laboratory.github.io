---
permalink: /alumni/
title: "Alumni"
---

{% include member-style.html %}

{% comment %} Generated from _data/members.yml (sections with page: alumni). {% endcomment %}
{% for sec in site.data.members.sections %}
{%- if sec.page == "alumni" %}
{% include member-section.html %}
{%- endif %}
{% endfor %}
