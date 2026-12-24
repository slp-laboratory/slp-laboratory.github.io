---
permalink: /projects/
title: "Projects"
---

<style>
  .proj-wrap {
    max-width: 1500px;
    margin: 0 auto;
    padding: 20px 24px 80px;
    color: #222;
  }
  .proj-legend {
    margin: 0 0 18px 5px;
    padding-left: 10px;
    border-left: 3px solid #0056b3;
    font-size: 0.92rem;
    color: #555;
  }
  .proj-legend p { margin: 4px 0; }
  .proj-filter { display: flex; flex-wrap: wrap; gap: 10px; margin: 0 0 18px; }
  .proj-filter button {
    border: 1px solid #c7d7ea;
    background: #fff;
    color: #0b2545;
    border-radius: 999px;
    padding: 9px 20px;
    font-size: 16.5px;
    font-weight: 600;
    cursor: pointer;
  }
  .proj-filter button.active { background: #0b2545; color: #fff; border-color: #0b2545; }

  .year-head {
    font-size: 26px;
    font-weight: 800;
    color: #0b2545;
    margin: 30px 0 0;
    padding: 4px 0 4px 12px;
    border-left: 5px solid #8b0029;
    border-bottom: none;
  }
  .year-n { font-size: 0.7em; font-weight: 700; color: #5b6472; }
  .year-count { font-size: 14px; color: #374151; margin: 4px 0 6px 17px; }

  .proj-item {
    display: flex;
    gap: 28px;
    align-items: flex-start;
    padding: 26px 0;
    border-bottom: 1px solid #e5e7eb;
  }
  .proj-thumb {
    flex: 0 0 220px;
    width: 220px;
    height: 150px;
    border-radius: 6px;
    object-fit: cover;
    border: 1px solid #d1d5db;
    background: #e5e7eb;
  }
  .proj-info { flex: 1; display: flex; flex-direction: column; gap: 6px; }
  .proj-meta { margin: 0; display: flex; flex-wrap: wrap; gap: 6px; align-items: center; }
  .proj-no, .proj-kind, .proj-status {
    display: inline-block;
    font-family: Arial, sans-serif;
    font-size: 14px;
    font-weight: 800;
    border-radius: 5px;
    padding: 3px 10px;
    white-space: nowrap;
  }
  .proj-no { color: #fff; min-width: 34px; text-align: center; font-size: 15px; }
  .proj-no.gov { background: #1d4ed8; }
  .proj-no.industry { background: #c2410c; }
  .proj-no.contract { background: #047857; }
  .proj-kind.gov { color: #1d4ed8; background: #eff6ff; border: 1px solid #bfdbfe; }
  .proj-kind.industry { color: #c2410c; background: #fff7ed; border: 1px solid #fed7aa; }
  .proj-kind.contract { color: #047857; background: #ecfdf5; border: 1px solid #a7f3d0; }
  .proj-role { display:inline-block; font-family:Arial,sans-serif; font-size:15px; font-weight:800; border-radius:5px; padding:4px 12px; white-space:nowrap; }
  .proj-rolerow { margin: 2px 0 0; }
  .proj-legend .proj-role { font-size:12.5px; padding:2px 8px; }
  .proj-role.pi { color:#5c3a00; background:linear-gradient(135deg,#fde68a,#f2c14e); border:1px solid #d4a017; }
  .proj-role.copi { color:#374151; background:linear-gradient(135deg,#f3f4f6,#cbd5e1); border:1px solid #94a3b8; }
  .proj-role.pl { color:#fff; background:linear-gradient(135deg,#d6a27a,#a0522d); border:1px solid #8b4513; }
  .proj-role.member { color:#4b5563; background:#fff; border:1px solid #d1d5db; font-weight:700; }
  .proj-status.on { color: #b91c1c; background: #fef2f2; border: 1px solid #fecaca; }
  .proj-status.off { color: #6b7280; background: #f3f4f6; border: 1px solid #e5e7eb; }
  .proj-title { font-size: 17px; font-weight: 700; color: #111; line-height: 1.45; margin: 0; }
  .proj-tag { font-size: 14px; font-weight: 600; color: #374151; margin: 0; }
  .proj-grant { font-size: 14px; color: #374151; margin: 0; }
  .proj-grant code { font-family: Consolas, Menlo, monospace; font-size: 14px; color: #0b2545; background: #f3f4f6; border: 1px solid #e5e7eb; border-radius: 4px; padding: 1px 6px; }
  .proj-period { font-size: 14px; font-style: italic; color: #555; margin: 0; }
  .proj-wrap .hidden { display: none; }
  /* Click a thumbnail to open it large. */
  img.proj-thumb { cursor: zoom-in; }
  .proj-lightbox { position: fixed; inset: 0; z-index: 10000; display: none; align-items: center; justify-content: center;
    padding: 24px; background: rgba(10, 15, 30, .82); cursor: zoom-out; }
  .proj-lightbox.open { display: flex; }
  .proj-lightbox img { max-width: min(1400px, 95vw); max-height: 90vh; background: #fff; border-radius: 6px;
    box-shadow: 0 10px 40px rgba(0,0,0,.5); }
  .proj-lightbox .lb-close { position: absolute; top: 14px; right: 22px; color: #fff; font-size: 38px; line-height: 1;
    background: none; border: 0; cursor: pointer; }

  @media (max-width: 640px) {
    .proj-item { flex-direction: column; gap: 12px; }
    .proj-thumb { width: 100%; flex: none; height: 180px; }
  }
</style>

{% comment %} Generated from _data/projects.yml -- edit that file to add or change projects. {% endcomment %}
{% assign today = site.time | date: "%Y-%m-%d" %}
{% assign projs = site.data.projects %}
{% assign total = projs | size %}
{% assign n_gov = projs | where: "kind", "gov" | size %}
{% assign n_ind = projs | where: "kind", "industry" | size %}
{% assign n_con = projs | where: "kind", "contract" | size %}
{% assign n_pi = projs | where: "role", "pi" | size %}
{% assign n_copi = projs | where: "role", "copi" | size %}
{% assign n_on = 0 %}{% for p in projs %}{% if p.end >= today %}{% assign n_on = n_on | plus: 1 %}{% endif %}{% endfor %}
<div class="proj-wrap">
  <div class="proj-legend">
    <p><span class="proj-no gov">#</span> <b>정부과제</b> (Government R&amp;D: NRF, IITP, TIPA 등) &nbsp;
       <span class="proj-no industry">#</span> <b>산학과제</b> (Industry-funded) &nbsp;
       <span class="proj-no contract">#</span> <b>연구용역과제</b> (Research contracts)</p>
    <p>김찬우 교수의 역할: <span class="proj-role pi">&#9733; 연구책임자 · PI</span> 과제 전체 책임 &nbsp;
       <span class="proj-role copi">공동연구기관 책임자 · Co-PI</span> 고려대(공동연구기관) 책임 &nbsp;
       <span class="proj-role pl">세부과제 책임자 · Project Leader (PL)</span> &nbsp;
       <span class="proj-role member">참여연구원 · Participating Researcher</span></p>
    <p>Projects are numbered in order of start date (oldest = 1) and grouped by start year.</p>
  </div>

  <div class="proj-filter">
    <button class="active" data-filter="all">All ({{ total }})</button>
    <button data-filter="gov">정부과제 · Government ({{ n_gov }})</button>
    <button data-filter="industry">산학과제 · Industry ({{ n_ind }})</button>
    <button data-filter="contract">연구용역과제 · Contract ({{ n_con }})</button>
    <button data-filter="pi">연구책임자 · PI ({{ n_pi }})</button>
    <button data-filter="copi">공동연구기관 책임자 · Co-PI ({{ n_copi }})</button>
    <button data-filter="ongoing">진행중 · Ongoing ({{ n_on }})</button>
  </div>

  <div class="proj-list">
{% assign num = total %}
{% assign years = projs | group_by_exp: "p", "p.start | slice: 0, 4" %}
{% for y in years %}
  {%- assign yg = y.items | where: "kind", "gov" | size -%}
  {%- assign yi = y.items | where: "kind", "industry" | size -%}
  {%- assign yc = y.items | where: "kind", "contract" | size %}
    <h2 class="year-head" data-year="{{ y.name }}">{{ y.name }} <span class="year-n">({{ y.size }} Project{% if y.size > 1 %}s{% endif %})</span></h2>
    {%- capture pline -%}{% if yg > 0 %}, 정부과제 (Government): {{ yg }}{% endif %}{% if yi > 0 %}, 산학과제 (Industry): {{ yi }}{% endif %}{% if yc > 0 %}, 연구용역과제 (Contract): {{ yc }}{% endif %}{%- endcapture %}
    <p class="year-count">{{ pline | remove_first: ", " }}</p>
{% for p in y.items %}
    {%- case p.kind -%}
      {%- when "industry" -%}{% assign kl = "산학과제" %}
      {%- when "contract" -%}{% assign kl = "연구용역과제" %}
      {%- else -%}{% assign kl = "정부과제" %}
    {%- endcase %}
    <div class="proj-item" data-kind="{{ p.kind }}"{% if p.role %} data-role="{{ p.role }}"{% endif %}>
      {% if p.image %}<img class="proj-thumb" src="{{ p.image | relative_url }}" alt="{{ p.title | escape }}" loading="lazy">{% else %}<div class="proj-thumb"></div>{% endif %}
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no {{ p.kind }}">{{ num }}</span><span class="proj-kind {{ p.kind }}">{{ kl }}</span>{% if p.end >= today %}<span class="proj-status on">진행중 · Ongoing</span>{% else %}<span class="proj-status off">종료 · Completed</span>{% endif %}</p>
        {% if p.role %}<p class="proj-rolerow">{%- case p.role -%}
          {%- when "pi" -%}<span class="proj-role pi">&#9733; 연구책임자 · PI</span>
          {%- when "copi" -%}<span class="proj-role copi">공동연구기관 책임자 · Co-PI</span>
          {%- when "pl" -%}<span class="proj-role pl">세부과제 책임자 · Project Leader (PL)</span>
          {%- when "member" -%}<span class="proj-role member">참여연구원 · Participating Researcher</span>
        {%- endcase -%}</p>{% endif %}
        <p class="proj-title">{{ p.title }}</p>
        <p class="proj-tag">{{ p.sponsor }}</p>
        {% if p.grant_no %}<p class="proj-grant">과제번호 · Grant No. <code>{{ p.grant_no }}</code></p>{% endif %}
        <p class="proj-period">{{ p.start | replace: "-", "." }} &ndash; {{ p.end | replace: "-", "." }}</p>
      </div>
    </div>
    {%- assign num = num | minus: 1 %}
{% endfor %}
{% endfor %}
  </div>
</div>

<script>
  (function () {
    var btns = document.querySelectorAll('.proj-filter button');
    var list = document.querySelector('.proj-list');
    function apply(f) {
      list.querySelectorAll('.proj-item').forEach(function (it) {
        var ok = f === 'all' || it.getAttribute('data-kind') === f ||
                 (f === 'ongoing' && it.querySelector('.proj-status.on')) ||
                 ((f === 'pi' || f === 'copi') && it.getAttribute('data-role') === f);
        it.classList.toggle('hidden', !ok);
      });
      list.querySelectorAll('.year-head').forEach(function (h) {
        var el = h.nextElementSibling, any = false;
        while (el && !el.classList.contains('year-head')) {
          if (el.classList.contains('proj-item') && !el.classList.contains('hidden')) any = true;
          el = el.nextElementSibling;
        }
        h.classList.toggle('hidden', !any);
        var c = h.nextElementSibling;
        if (c && c.classList.contains('year-count')) c.classList.toggle('hidden', !any);
      });
    }
    btns.forEach(function (b) {
      b.addEventListener('click', function () {
        btns.forEach(function (x) { x.classList.remove('active'); });
        b.classList.add('active');
        apply(b.getAttribute('data-filter'));
      });
    });
  })();
</script>

<div class="proj-lightbox" role="dialog" aria-modal="true" aria-label="Enlarged figure"><button class="lb-close" type="button" aria-label="Close">&times;</button><img alt=""></div>
<script>
  (function () {
    var box = document.querySelector('.proj-lightbox'), big = box.querySelector('img');
    function close() { box.classList.remove('open'); big.removeAttribute('src'); document.body.style.overflow = ''; }
    document.querySelectorAll('img.proj-thumb').forEach(function (im) {
      im.addEventListener('click', function () {
        big.src = im.currentSrc || im.src; big.alt = im.alt;
        box.classList.add('open'); document.body.style.overflow = 'hidden';
      });
    });
    box.addEventListener('click', close);
    document.addEventListener('keydown', function (e) { if (e.key === 'Escape' && box.classList.contains('open')) close(); });
  })();
</script>
