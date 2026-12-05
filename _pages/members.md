---
permalink: /members/
title: "Members"
toc: true
#sidebar:
#  nav: "docs"
---

{% include member-style.html %}

{% comment %} Generated from _data/members.yml -- edit that file to add or change members. {% endcomment %}
{% for sec in site.data.members.sections %}
{%- unless sec.page == "alumni" %}
{% include member-section.html %}
{%- endunless %}
{% endfor %}

<div class="container"><p class="to-alumni"><a href="/alumni/">Alumni &rarr;</a></p></div>

<script src="/assets/js/easteregg.js"></script>
