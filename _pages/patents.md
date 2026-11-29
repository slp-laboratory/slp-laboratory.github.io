---
permalink: /patents/
title: "Patents"
---

<style>
  .pat-wrap { max-width: 1500px; margin: 0 auto; padding: 20px 24px 80px; color: #222; }
  .pat-summary { display: flex; flex-wrap: wrap; gap: 10px; margin: 0 0 24px; }
  .pat-summary span { padding: 6px 14px; border-radius: 999px; font-size: 14px; font-weight: 700; background: #f5f7fb; border: 1px solid #c7d7ea; color: #0b2545; }
  .year-head { font-size: 24px; font-weight: 800; color: #0b2545; margin: 30px 0 6px; padding: 4px 0 4px 12px; border-left: 5px solid #8b0029; border-bottom: none; }
  .pat-item { display: flex; gap: 22px; align-items: flex-start; padding: 18px 0; border-bottom: 1px solid #e5e7eb; }
  .pat-badge { flex: 0 0 140px; text-align: center; color: #fff; font-family: Arial, sans-serif; font-weight: 800; font-size: 15px; padding: 18px 6px; border-radius: 6px; background: linear-gradient(135deg, #0b2545, #1d4ed8); }
  .pat-badge.kr { background: linear-gradient(135deg, #5c0a24, #b91c4a); }
  .pat-badge.app { background: linear-gradient(135deg, #374151, #6b7280); }
  .pat-info { flex: 1; }
  .pat-title { font-size: 17px; font-weight: 700; color: #111; margin: 0 0 4px; line-height: 1.45; }
  .pat-authors { font-size: 14px; color: #374151; margin: 0; }
  .pat-no { font-size: 14px; font-style: italic; color: #555; margin: 2px 0 0; }
  .pi-author { color: #0056b3; font-weight: bold; }
  @media (max-width: 640px) {
    .pat-item { flex-direction: column; gap: 10px; }
    .pat-badge { flex: none; padding: 6px 12px; }
  }
  .pat-no-id { display: inline-block; font-family: Arial, sans-serif; font-size: 13px; font-weight: 800; color: #fff; border-radius: 4px; padding: 1px 7px; margin-right: 6px; vertical-align: 2px; white-space: nowrap; background: #1d4ed8; }
  .pat-no-id.kr { background: #b91c4a; }
  .pat-no-id.app { background: #6b7280; }
  .year-n { font-size: 0.7em; font-weight: 700; color: #5b6472; }
  .year-count { font-size: 14px; color: #374151; margin: 4px 0 6px 17px; }
</style>

{% comment %} Generated from _data/patents.yml -- edit that file to add or change patents. {% endcomment %}
{% assign pats = site.data.patents %}
{% assign n_us = pats | where: "kind", "us" | size %}
{% assign n_kr = pats | where: "kind", "kr" | size %}
{% assign n_app = pats | where: "kind", "app" | size %}
{% assign c_us = n_us %}{% assign c_kr = n_kr %}{% assign c_app = n_app %}
<div class="pat-wrap">
  <div class="pat-summary">
    <span>US Patents Issued: {{ n_us }}</span>
    <span>Korea Patents Issued: {{ n_kr }}</span>
    <span>US Patent Applications: {{ n_app }}</span>
  </div>
{% assign years = pats | group_by: "year" %}
{% for y in years %}
  {%- assign yu = y.items | where: "kind", "us" | size -%}
  {%- assign yk = y.items | where: "kind", "kr" | size -%}
  {%- assign ya = y.items | where: "kind", "app" | size %}
    <h2 class="year-head">{{ y.name }} <span class="year-n">({{ y.size }} Patent{% if y.size > 1 %}s{% endif %})</span></h2>
    {%- capture pline -%}{% if yu > 0 %}, US: {{ yu }}{% endif %}{% if yk > 0 %}, KR: {{ yk }}{% endif %}{% if ya > 0 %}, US-App: {{ ya }}{% endif %}{%- endcapture %}
    <p class="year-count">{{ pline | remove_first: ", " }}</p>
{% for p in y.items %}
    {%- case p.kind -%}
      {%- when "kr" -%}{% assign lab = "KR Patent" %}{% assign code = "KR" %}{% assign num = c_kr %}{% assign c_kr = c_kr | minus: 1 %}
      {%- when "app" -%}{% assign lab = "US Application" %}{% assign code = "US-App" %}{% assign num = c_app %}{% assign c_app = c_app | minus: 1 %}
      {%- else -%}{% assign lab = "US Patent" %}{% assign code = "US" %}{% assign num = c_us %}{% assign c_us = c_us | minus: 1 %}
    {%- endcase %}
    {%- assign inv = p.inventors | replace: "{", '<span class="pi-author">' | replace: "}", "</span>" %}
    <div class="pat-item">
      <span class="pat-badge {{ p.kind }}">{{ lab }}</span>
      <div class="pat-info">
        <p class="pat-title"><span class="pat-no-id {{ p.kind }}">[{{ code }}-{{ num }}]</span> {{ p.title }}</p>
        <p class="pat-authors">{{ inv }}</p>
        <p class="pat-no">{{ p.number }}, {{ p.date }}{% if p.url %} <a href="{{ p.url }}">[Lens]</a>{% endif %}</p>
      </div>
    </div>
{% endfor %}
{% endfor %}
</div>
