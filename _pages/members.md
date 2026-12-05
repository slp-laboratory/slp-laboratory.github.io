---
permalink: /members/
title: "Members"
toc: true
#sidebar:
#  nav: "docs"
---

<style>
  .container { width: 100%; max-width: 1300px; margin: 10px auto; padding: 10px 8px 60px; }
  .container h1 {
    margin: 40px 0 18px; padding: 2px 0 2px 12px; font-size: 24px; color: #0b2545;
    border-left: 5px solid #8b0029; border-bottom: none;
  }
  .container h1 .count { font-size: 0.7em; color: #5b6472; font-weight: 700; }
  .profile { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 22px; }
  .student {
    background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; overflow: hidden;
    transition: transform .18s ease, box-shadow .18s ease;
  }
  .student { position: relative; }
  .student.has-role { border: 2px solid #d4a017; box-shadow: 0 0 0 3px rgba(242,193,78,.25); }
  .role-badge {
    position: absolute; top: 10px; left: 10px; z-index: 1;
    font-size: 12px; font-weight: 800; color: #4a2c00; white-space: nowrap;
    background: linear-gradient(180deg,#fde68a 0%,#f2c14e 45%,#d4a017 100%);
    border: 1px solid #b8860b; border-radius: 999px; padding: 3px 10px;
    box-shadow: 0 2px 6px rgba(0,0,0,.25), inset 0 1px 0 rgba(255,255,255,.8);
  }
  .student:hover { transform: translateY(-4px); box-shadow: 0 12px 28px rgba(11,37,69,0.14); }
  .student img { width: 100%; aspect-ratio: 3 / 4; height: auto; object-fit: cover; display: block; }
  .info { padding: 14px 16px 16px; }
  .name { font-size: 17px; font-weight: 800; color: #0b2545; }
  .email { margin-top: 4px; font-size: 13px; color: #4b5563; word-break: break-all; }
  .program { margin-top: 2px; font-size: 13px; font-weight: 700; color: #8b0029; }
  .links { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 8px; }
  .links a, .links span { display: inline-flex; align-items: center; justify-content: center; width: 32px; height: 32px;
    border-radius: 50%; font-size: 15px; text-decoration: none; transition: transform .15s, box-shadow .15s; }
  .links a.on { color: #fff; box-shadow: 0 2px 6px rgba(11,37,69,.2); }
  .links a.on:hover { transform: translateY(-2px); box-shadow: 0 4px 10px rgba(11,37,69,.3); }
  .links a.sch { background: #4285f4; }
  .links a.home { background: #0b2545; }
  .links a.li { background: #0a66c2; }
  .links a.cv { background: #8b0029; }
  .links a.gh { background: #24292f; }
  .links span.off { color: #c4c9d1; background: #f3f4f6; border: 1px dashed #d1d5db; cursor: default; }
  .alum .now { color: #047857; font-weight: 700; }
  .alum a { color: #0b2545; margin-left: 2px; }
  .info ul { margin: 10px 0 0; padding: 0; list-style: none; display: flex; flex-wrap: wrap; gap: 6px; }
  .container .info li {
    font-size: 12px !important; font-weight: 600; color: #1d4ed8; background: #eff6ff;
    border: 1px solid #bfdbfe; border-radius: 999px; padding: 2px 10px; margin: 0;
  }
  .container > ul { padding-left: 20px; }
  .container > ul li { font-size: 15px !important; margin: 4px 0; }
</style>

{% comment %} Generated from _data/members.yml -- edit that file to add or change members. {% endcomment %}
{% for sec in site.data.members.sections %}
<div class="container"{% if sec.anchor %} id="{{ sec.anchor }}"{% endif %}>
  {%- if sec.style == "cards" %}
  <h1>{{ sec.title }} <span class="count">({{ sec.members | size }})</span></h1>
  <div class="profile">
    {%- for m in sec.members %}
    <div class="student{% if m.role %} has-role{% endif %}" data-nosnippet>
      {%- if m.role %}<span class="role-badge">&#9733; {{ m.role }}</span>{% endif %}
      <img src="{{ m.photo | relative_url }}" alt="{{ m.name }}" loading="lazy">
      <div class="info">
        <div class="name{% if m.easter %} easter-trigger" data-sequence="{{ m.easter.sequence }}" data-img="{{ m.easter.img }}{% endif %}">{{ m.name }}{% if m.name_ko %} ({{ m.name_ko }}){% endif %}</div>
        {%- if m.program or m.since %}<div class="program">{{ m.program }}{% if m.program and m.since %} &middot; {% endif %}{% if m.since %}since {{ m.since }}{% endif %}</div>{% endif %}
        <div class="email"><strong>Email</strong>: {{ m.email }}</div>
        {%- comment -%} Scholar / Homepage / LinkedIn / CV icons are always shown: colored + linked when the
            member gave the URL in _data/members.yml, grey (inactive) otherwise. GitHub only when given. {%- endcomment %}
        <div class="links">
          {%- if m.scholar %}<a class="on sch" href="{{ m.scholar }}" title="Google Scholar"><i class="fas fa-graduation-cap"></i></a>{% else %}<span class="off" title="Google Scholar (not provided)"><i class="fas fa-graduation-cap"></i></span>{% endif %}
          {%- if m.homepage %}<a class="on home" href="{{ m.homepage }}" title="Personal homepage"><i class="fas fa-home"></i></a>{% else %}<span class="off" title="Homepage (not provided)"><i class="fas fa-home"></i></span>{% endif %}
          {%- if m.linkedin %}<a class="on li" href="{{ m.linkedin }}" title="LinkedIn"><i class="fab fa-linkedin-in"></i></a>{% else %}<span class="off" title="LinkedIn (not provided)"><i class="fab fa-linkedin-in"></i></span>{% endif %}
          {%- if m.cv %}<a class="on cv" href="{{ m.cv }}" title="CV"><i class="fas fa-file-alt"></i></a>{% else %}<span class="off" title="CV (not provided)"><i class="fas fa-file-alt"></i></span>{% endif %}
          {%- if m.github %}<a class="on gh" href="{{ m.github }}" title="GitHub"><i class="fab fa-github"></i></a>{% endif %}
        </div>
        <ul>
          {%- for i in m.interests %}
          <li>{{ i }}</li>
          {%- endfor %}
        </ul>
      </div>
    </div>
    {%- endfor %}
  </div>
  {%- else %}
  <h1>{{ sec.title }}</h1>
  <ul>
    {%- for i in sec.items %}
    {%- if i.name or i.name_ko %}
    <li class="alum"><b>{% if i.name_ko %}{{ i.name_ko }}{% if i.name %} ({{ i.name }}){% endif %}{% else %}{{ i.name }}{% endif %}</b>
      {%- if i.degree %} &ndash; {{ i.degree }}{% if i.year %}, {{ i.year }}{% endif %}{% endif %}
      {%- if i.thesis %} &middot; <em>{{ i.thesis }}</em>{% endif %}
      {%- if i.now %} <span class="now">&rarr; {{ i.now }}</span>{% endif %}
      {%- if i.email %} &middot; {{ i.email }}{% endif %}
      {%- if i.homepage %} <a href="{{ i.homepage }}"><i class="fas fa-home"></i></a>{% endif %}
      {%- if i.linkedin %} <a href="{{ i.linkedin }}"><i class="fab fa-linkedin"></i></a>{% endif %}
      {%- if i.github %} <a href="{{ i.github }}"><i class="fab fa-github"></i></a>{% endif %}</li>
    {%- else %}
    <li>{{ i }}</li>
    {%- endif %}
    {%- endfor %}
  </ul>
  {%- endif %}
</div>
{% endfor %}

<script src="/assets/js/easteregg.js"></script>
