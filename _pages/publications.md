---
permalink: /publications/
title: "Publications"
toc: true
---

<style>
  body {
    font-family: 'Georgia', serif;
    margin: 0;
    padding: 0;
    background-color: #ffffff;
    color: #222;
  }

  .page-wrapper {
    max-width: 1500px;
    margin: 0 auto;
    padding: 40px 24px 80px;
  }

  /* ── Section heading ── */
  .section-title {
    font-size: 24px;
    font-weight: 700;
    margin-bottom: 32px;
    color: #111;
  }
  .section-title a {
    color: #2563eb;
    text-decoration: underline;
  }
  .section-title a:hover {
    color: #1d4ed8;
  }

  /* ── Publication list ── */
  .pub-list {
    display: flex;
    flex-direction: column;
    gap: 36px;
  }

  /* Each paper has id = its BibTeX key, so /publications/#kang2027grit jumps to it */
  .pub-item { scroll-margin-top: 24px; }
  .pub-item:target { background: #fffbeb; box-shadow: 0 0 0 8px #fffbeb; border-radius: 4px; transition: background .6s; }
  .pub-item {
    display: flex;
    flex-direction: row;
    align-items: flex-start;
    gap: 28px;
    background: transparent;
  }

  /* ── Thumbnail ── */
  /* Click a thumbnail to open it large. */
  img.pub-thumb { cursor: zoom-in; }
  .pub-lightbox { position: fixed; inset: 0; z-index: 10000; display: none; align-items: center; justify-content: center;
    padding: 24px; background: rgba(10, 15, 30, .82); cursor: zoom-out; }
  .pub-lightbox.open { display: flex; }
  .pub-lightbox img { max-width: min(1400px, 95vw); max-height: 90vh; background: #fff; border-radius: 6px;
    box-shadow: 0 10px 40px rgba(0,0,0,.5); }
  .pub-lightbox .lb-close { position: absolute; top: 14px; right: 22px; color: #fff; font-size: 38px; line-height: 1;
    background: none; border: 0; cursor: pointer; }
  .pub-thumb {
    flex: 0 0 220px;
    width: 220px;
    height: 150px;
    border-radius: 6px;
    object-fit: cover;
    border: 1px solid #d1d5db;
    background: #e5e7eb;
  }

  /* ── Text block ── */
  .pub-info {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .pub-title-ko { display: block; margin-top: 4px; font-size: 0.92em; font-weight: 600; color: #374151; }
  .pub-title {
    font-size: 17px;
    font-weight: 700;
    color: #111;
    line-height: 1.45;
    margin: 0 0 4px;
  }
  .pub-title a {
    color: #1a1a1a;
    text-decoration: underline;
    text-decoration-color: #93c5fd;
  }
  .pub-title a:hover {
    color: #2563eb;
  }

  .pub-authors {
    font-size: 14px;
    color: #374151;
    line-height: 1.5;
    margin: 0;
  }
  /* Bold lab members */
  .pub-authors b {
    font-weight: 700;
    color: #111;
  }

  .pub-venue {
    font-size: 14px;
    font-style: italic;
    color: #555;
    margin: 2px 0 0;
  }

    /* ==========================================================================
       Publication List Typography Styles
       ========================================================================== */

    /* Style for the first authors (Bold + Underline) */
    .first-author {
      color: #000000;
      font-family: "Arial Black", "Impact", "Headline", sans-serif;
      font-weight: bold;
      font-size: 1.1 rem;
      text-decoration: underline;
    }

    /* Style for the Principal Investigator / Professor (Navy Blue + Bold) */
    .pi-author {
      color: #0056b3; 
      font-weight: bold;
    }

    /* Adjust fine spacing for the corresponding author's superscript asterisk */
    .pub-authors sup {
      margin-left: 1px;
      font-size: 1.25em;
      font-weight: 700;
      line-height: 0;
      vertical-align: -0.1em;
      position: relative;
      top: -0.05em;
    }


    /* ==========================================================================
       Publication Legend Section Styles
       ========================================================================== */

    /* Container for the publication legend info */
    .pub-legend-container {
      margin: -10px 0 25px 5px;
      padding-left: 10px;
      border-left: 3px solid #0056b3; /* Accent line matching the PI color */
    }

    /* Typography for each legend line */
    .legend-line {
      margin: 4px 0;
      font-size: 0.92rem;
      color: #555;
      line-height: 1.4;
    }

    /* Highlight style for the asterisk in the legend */
    .legend-star {
      font-weight: bold;
      color: #0056b3;
    }

  /* ── Divider between entries ── */
  .year-head + .pub-item { border-top: none; padding-top: 0; }
  .pub-item + .pub-item {
    padding-top: 36px;
    border-top: 1px solid #d1d5db;
  }

  /* ── Full list & patents sections ── */
  .section-block {
    margin-top: 60px;
  }
  .section-block h1 {
    font-size: 22px;
    font-weight: 700;
    border-bottom: 2px solid #cbd5e1;
    padding-bottom: 8px;
    margin-bottom: 16px;
  }
  .section-block p {
    font-size: 14px;
    color: #444;
  }
  .section-block a {
    color: #2563eb;
  }

  .full-list {
    margin: 10px 0;
    border: 1px solid #e2e8f0;
    border-radius: 6px;
    padding: 8px 14px;
  }
  .full-list summary {
    cursor: pointer;
    font-size: 17px;
    font-weight: 700;
    color: #1e293b;
  }
  .full-list ol {
    margin-top: 10px;
  }
  .full-list li {
    font-size: 14px;
    line-height: 1.55;
    margin-bottom: 8px;
    color: #333;
  }
  .full-list .award {
    color: #b91c1c;
    font-weight: 600;
  }

  .year-head { scroll-margin-top: 20px; }
  .year-head {
    font-size: 20px;
    font-weight: 800;
    color: #0b2545;
    margin: 26px 0 8px;
    padding: 4px 0 4px 12px;
    border-left: 5px solid #8b0029;
    border-bottom: none;
  }
  .year-head.recent {
    font-size: 26px;
    margin: 20px 0 0;
  }
  .kiise {
    vertical-align: middle;
    display: inline-block;
    font-size: 14px;
    font-weight: 700;
    color: #111827;
    background: linear-gradient(180deg,#ffffff 0%,#f1f4f8 18%,#c9d0da 52%,#9ea8b6 82%,#b9c1cc 100%);
    border: 1px solid #6b7280;
    text-shadow: 0 1px 0 rgba(255,255,255,.75);
    box-shadow: inset 0 1px 0 #fff, 0 1px 2px rgba(0,0,0,.2);
    border-radius: 4px;
    padding: 2px 10px;
    line-height: 1.5;
    white-space: nowrap;
  }
  .full-list ul { margin-top: 4px; }

  .pub-thumb-ph {
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #0b2545 0%, #1d4ed8 100%);
    border: none;
  }
  .pub-thumb-ph.journal {
    background: linear-gradient(135deg, #5c0a24 0%, #b91c4a 100%);
  }
  .ph-label {
    color: #fff;
    font-family: Arial, sans-serif;
    font-size: 26px;
    font-weight: 800;
    letter-spacing: 0.04em;
  }
  .ph-label.small { font-size: 20px; }
  .pub-venue .award { color: #b91c1c; font-weight: 700; font-style: normal; white-space: nowrap; }
  .pub-venue .award { display: inline-block; margin-top: 4px; }
  .award-icon { width: 40px; height: 40px; vertical-align: -11px; margin: 0 6px 0 0; }
  .pub-venue .award-note { display: block; margin: 4px 0 6px 46px; font-size: 13.5px; font-style: normal; color: #4b5563; line-height: 1.5; }
  .pub-venue .award-note a { color: #1d4ed8; font-weight: 600; }
  .pub-venue .note { color: #1f2937; font-weight: 400; font-style: normal; }
  .pub-venue .kiise { font-style: normal; }
  /* Gold = KIISE 최우수 / JCR Top 10%, silver (base .kiise) = KIISE 우수 / JCR Top 10–25% */
  .kiise.top { color: #4a2c00; background: linear-gradient(180deg, #fde68a 0%, #f2c14e 45%, #d4a017 100%); border-color: #b8860b; }
  .pub-filter {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
    margin: 0 0 18px;
  }
  .pub-filter button {
    border: 1px solid #c7d7ea;
    background: #fff;
    color: #0b2545;
    border-radius: 999px;
    padding: 9px 20px;
    font-size: 16.5px;
    font-weight: 600;
    cursor: pointer;
  }
  /* Filter buttons share the colors of the [J]/[B]/[C]/[DC] badges, white text. */
  .pub-filter button { --c: #0b2545; background: var(--c); color: #fff; border-color: var(--c); transition: filter .15s, box-shadow .15s; }
  .pub-filter button[data-filter="journal"] { --c: #b91c4a; }
  .pub-filter button[data-filter="book"] { --c: #7c3aed; }
  .pub-filter button[data-filter="conference"] { --c: #1d4ed8; }
  .pub-filter button[data-filter="domestic"] { --c: #047857; }
  .pub-filter button:hover { filter: brightness(1.12); }
  .pub-filter button.active { box-shadow: 0 0 0 3px #fff, 0 0 0 5px var(--c); }
  .pub-filter a { margin-left: auto; font-size: 15.5px; font-weight: 600; color: #1d4ed8; }
  .pub-list .hidden { display: none; }

  .pub-no {
    display: inline-block;
    font-family: Arial, sans-serif;
    font-size: 13px;
    font-weight: 800;
    color: #fff;
    border-radius: 4px;
    padding: 1px 7px;
    margin-right: 6px;
    vertical-align: 2px;
    white-space: nowrap;
  }
  .pub-no.j { background: #b91c4a; }
  .pub-no.c { background: #1d4ed8; }
  .pub-no.b { background: #7c3aed; }
  .pub-no.dc { background: #047857; }
  .pub-links { margin: 8px 0 0; font-size: 14px; display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
  .pub-link {
    display: inline-block;
    font-weight: 700;
    color: #1d4ed8 !important;
    border: 1px solid #93c5fd;
    border-radius: 4px;
    padding: 3px 12px;
    font-size: 14px;
    margin-right: 8px;
    text-decoration: none !important;
  }
  .pub-link:hover { background: #eff6ff; }
  .pub-bib-btn {
    font-size: 14px;
    font-weight: 700;
    color: #374151;
    background: #f3f4f6;
    border: 1px solid #d1d5db;
    border-radius: 4px;
    padding: 3px 12px;
    cursor: pointer;
  }
  .pub-bib-btn:hover { background: #e5e7eb; }
  /* arXiv / Code / Project / Demo / Video / Dataset / Slides buttons */
  .pub-extra { font-size: 14px; font-weight: 700; color: #0b2545 !important; background: #f0f5ff; border: 1px solid #c7d7ea;
    border-radius: 4px; padding: 3px 10px; text-decoration: none !important; white-space: nowrap; }
  .pub-extra:hover { background: #e0ebff; }
  .pub-extra i { margin-right: 3px; }
  /* Direct link to one paper (#bibtex-key); clicking copies the full URL */
  .pub-perma { font-size: 14px; font-weight: 700; color: #374151 !important; background: #fff; border: 1px solid #d1d5db;
    border-radius: 4px; padding: 3px 12px; text-decoration: none !important; }
  .pub-perma:hover { background: #f3f4f6; }
  .pub-perma.done { color: #047857 !important; border-color: #6ee7b7; background: #ecfdf5; }
  .pub-bib {
    position: relative;
    font-family: Menlo, Consolas, monospace;
    font-size: 12px;
    line-height: 1.5;
    white-space: pre-wrap;
    word-break: break-word;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 6px;
    padding: 10px 12px;
    margin: 8px 0 0;
    color: #1f2937;
    font-style: normal;
  }
  .pub-filter a.bib-all { margin-left: auto; }
  .pub-filter a.bib-all + a { margin-left: 12px; }
  .pub-venue .jcr { display: block; margin-top: 4px; color: #222; font-weight: 400; font-style: normal; }
  /* Amber text goes with the gold badges (KIISE 최우수, JCR Top 10%). */
  .pub-venue .jcr.top10, .pub-venue .acc-rate { color: #b45309; font-weight: 700; font-style: normal; }
  .pub-doi {
    font-family: Menlo, Consolas, monospace;
    font-size: 14px;
    font-weight: 600;
    color: #1f2937 !important;
    margin-right: 8px;
    text-decoration: none !important;
  }
  .pub-doi:hover { color: #1d4ed8 !important; text-decoration: underline !important; }
  .rank { font-size: 12px; font-weight: 700; color: #1d4ed8; }
  .rank.top10 { color: #b45309; }

  .year-n { font-size: 0.7em; font-weight: 700; color: #5b6472; }
  .year-count {
    font-size: 14px;
    color: #374151;
    margin: 4px 0 6px 17px;
  }
  .year-count .yc-row { display: flex; align-items: flex-start; gap: 10px; margin: 0 0 6px; font-size: inherit; }
  .year-count .yc-row .kiise { flex: 0 0 200px; text-align: center; box-sizing: border-box; }
  .kiise.plain { color: #4b5563; background: #fff; border-color: #d1d5db; box-shadow: none; font-weight: 600; }
  .year-count .yc-list { line-height: 1.6; padding-top: 1px; }
  @media (max-width: 640px) { .year-count .yc-row { flex-direction: column; gap: 3px; } .year-count .yc-row .kiise { flex: none; } }
  .year-count + .pub-item { border-top: none; padding-top: 0; }

  /* ── Responsive ── */
  @media (max-width: 640px) {
    .pub-item {
      flex-direction: column;
    }
    .pub-thumb {
      width: 100%;
      flex: none;
    }
    .pub-thumb-ph { height: 90px; }
  }
</style>


<div class="page-wrapper">
{% comment %}
  This page is generated from _data/publications.yml.
  To add or edit a paper, edit that file only.
{% endcomment %}
{% assign pubs = site.data.publications %}
{% assign n_j = pubs | where: "type", "journal" | size %}
{% assign n_b = pubs | where: "type", "book" | size %}
{% assign n_c = pubs | where: "type", "conference" | size %}
{% assign n_dc = pubs | where: "type", "domestic" | size %}
{% assign n_jb = n_j | plus: n_b %}
{% assign n_cd = n_c | plus: n_dc %}
{% assign cnt_j = n_j %}{% assign cnt_b = n_b %}{% assign cnt_c = n_c %}{% assign cnt_dc = n_dc %}

  <h1 class="section-title">
    Publications
    <span class="sub-link">
      (<a href="https://scholar.google.com/citations?user=pJoZXxYAAAAJ&hl=en&oi=ao">Google Scholar</a>)
    </span>
  </h1>

  <div class="pub-legend-container">
    <p class="legend-line"><span class="pub-no j">J</span> International journal &nbsp;<span class="pub-no b">B</span> Book chapter &nbsp;<span class="pub-no c">C</span> International conference &nbsp;<span class="pub-no dc">DC</span> Domestic conference (numbered from the oldest)</p>
    <p class="legend-line">Authors with <u><strong>underlined bold text</strong></u> represent the first authors of the publication.</p>
    <p class="legend-line"><span class="kiise top">한국정보과학회 최우수학술대회</span> Korean Institute of Information Scientists and Engineers (KIISE) <b>Top-tier</b> conference (최우수, highest grade)</p>
    <p class="legend-line"><span class="kiise top">JCR Top 10% Journal</span> Journal ranked in the top 10% by JIF in its JCR category</p>
    <p class="legend-line"><span class="kiise q1">JCR Top 10&ndash;25% Journal</span> Journal ranked in the top 10&ndash;25% by JIF in its JCR category (Q1, excluding the top 10%)</p>
    <p class="legend-line"><span class="kiise">한국정보과학회 우수학술대회</span> Korean Institute of Information Scientists and Engineers (KIISE) <b>Excellent</b> conference (우수)</p>
    <p class="legend-line">The superscript asterisk (<span class="legend-star">*</span>) indicates the corresponding author.</p>
  </div>

  <div class="pub-filter" role="tablist">
    <button class="active" data-filter="all">All ({{ pubs | size }})</button>
    <button data-filter="journal">International Journals ({{ n_j }})</button>
    <button data-filter="book">Book Chapters ({{ n_b }})</button>
    <button data-filter="conference">International Conferences ({{ n_c }})</button>
    <button data-filter="domestic">Domestic Conferences ({{ n_dc }})</button>
    <a class="bib-all" href="{{ '/assets/files/slp_publications.bib' | relative_url }}" download>Download all (.bib)</a>
    <a href="{{ '/patents/' | relative_url }}">Patents &rarr;</a>
  </div>

  <div class="pub-list">
{% assign years = pubs | group_by: "year" %}
{% for y in years %}
    <h2 class="year-head recent" id="y{{ y.name }}" data-year="{{ y.name }}">{{ y.name }} <span class="year-n">({{ y.size }} Paper{% if y.size > 1 %}s{% endif %})</span></h2>
    {%- assign venues = y.items | group_by: "short" -%}
    {%- comment -%} Count line order: journals/book chapters (by count), then conferences in the order of
        venue_order, then other conferences (by count), then venues in venue_last. {%- endcomment -%}
    {%- assign venue_order = "INTERSPEECH,EMNLP,EMNLP (Findings),ICASSP,ASRU,SLT,BioCAS,IJCNN" | split: "," -%}
    {%- assign venue_last = "SLT (Challenge Track)" | split: "," -%}
    {%- assign l_top = "" -%}{%- assign l_j10 = "" -%}{%- assign l_good = "" -%}{%- assign l_q1 = "" -%}{%- assign l_other = "" -%}{%- assign l_dom = "" -%}
    {%- for s in (1..y.size) reversed -%}{%- for v in venues -%}{%- assign f = v.items | first -%}
      {%- if v.size == s and f.type == "journal" or v.size == s and f.type == "book" -%}
        {%- capture yc_txt -%}{{ v.name }}{% if f.jcr %}{% assign jt = f.jcr.top | plus: 0 %}<span class="rank{% if jt <= 10 %} top10{% endif %}">({{ f.jcr.top }}%)</span>{% endif %}: {{ v.size }}{%- endcapture -%}{%- include pub-yc-add.html -%}
      {%- endif -%}
    {%- endfor -%}{%- endfor -%}
    {%- for name in venue_order -%}{%- for v in venues -%}{%- assign f = v.items | first -%}
      {%- if v.name == name and f.type != "journal" and f.type != "book" -%}
        {%- assign n_long = 0 -%}{%- for it in v.items -%}{%- if it.venue contains "Long Paper Track" -%}{%- assign n_long = n_long | plus: 1 -%}{%- endif -%}{%- endfor -%}
        {%- capture yc_txt -%}{{ v.name }}: {{ v.size }}{%- if n_long > 0 %} (Long Paper Track-{{ n_long }}, Regular-{{ v.size | minus: n_long }}){%- endif -%}{%- endcapture -%}{%- include pub-yc-add.html -%}
      {%- endif -%}
    {%- endfor -%}{%- endfor -%}
    {%- for s in (1..y.size) reversed -%}{%- for v in venues -%}{%- assign f = v.items | first -%}
      {%- unless venue_order contains v.name or venue_last contains v.name or f.type == "journal" or f.type == "book" or f.type == "domestic" -%}{%- if v.size == s -%}
        {%- capture yc_txt -%}{{ v.name }}: {{ v.size }}{%- endcapture -%}{%- include pub-yc-add.html -%}
      {%- endif -%}{%- endunless -%}
    {%- endfor -%}{%- endfor -%}
    {%- for name in venue_last -%}{%- for v in venues -%}{%- assign f = v.items | first -%}
      {%- if v.name == name -%}{%- capture yc_txt -%}{{ v.name }}: {{ v.size }}{%- endcapture -%}{%- include pub-yc-add.html -%}{%- endif -%}
    {%- endfor -%}{%- endfor -%}
    {%- for v in venues -%}{%- assign f = v.items | first -%}
      {%- if f.type == "domestic" -%}{%- capture yc_txt -%}{{ v.name }}: {{ v.size }}{%- endcapture -%}{%- include pub-yc-add.html -%}{%- endif -%}
    {%- endfor %}
    <div class="year-count">
      {%- if l_top != "" %}<p class="yc-row"><span class="kiise top">한국정보과학회 최우수학술대회</span><span class="yc-list">{{ l_top | remove_first: ", " }}</span></p>{% endif %}
      {%- if l_j10 != "" %}<p class="yc-row"><span class="kiise top">JCR Top 10% Journal</span><span class="yc-list">{{ l_j10 | remove_first: ", " }}</span></p>{% endif %}
      {%- if l_q1 != "" %}<p class="yc-row"><span class="kiise q1">JCR Top 10&ndash;25% Journal</span><span class="yc-list">{{ l_q1 | remove_first: ", " }}</span></p>{% endif %}
      {%- if l_good != "" %}<p class="yc-row"><span class="kiise">한국정보과학회 우수학술대회</span><span class="yc-list">{{ l_good | remove_first: ", " }}</span></p>{% endif %}
      {%- if l_other != "" %}<p class="yc-row"><span class="kiise plain">Other International</span><span class="yc-list">{{ l_other | remove_first: ", " }}</span></p>{% endif %}
      {%- if l_dom != "" %}<p class="yc-row"><span class="kiise plain">Domestic</span><span class="yc-list">{{ l_dom | remove_first: ", " }}</span></p>{% endif %}
    </div>
{% for p in y.items %}
    {%- case p.type -%}
      {%- when "journal" -%}{% assign code = "J" %}{% assign cls = "j" %}{% assign num = cnt_j %}{% assign cnt_j = cnt_j | minus: 1 %}{% assign dt = "journal" %}
      {%- when "book" -%}{% assign code = "B" %}{% assign cls = "b" %}{% assign num = cnt_b %}{% assign cnt_b = cnt_b | minus: 1 %}{% assign dt = "journal" %}
      {%- when "domestic" -%}{% assign code = "DC" %}{% assign cls = "dc" %}{% assign num = cnt_dc %}{% assign cnt_dc = cnt_dc | minus: 1 %}{% assign dt = "conf" %}
      {%- else -%}{% assign code = "C" %}{% assign cls = "c" %}{% assign num = cnt_c %}{% assign cnt_c = cnt_c | minus: 1 %}{% assign dt = "conf" %}
    {%- endcase %}
    {%- assign authors = p.authors | replace: "[", '<span class="first-author">' | replace: "]", "</span>" | replace: "{", '<span class="pi-author">' | replace: "}", "</span>" | replace: "*", "<sup>*</sup>" %}
    {%- assign pid = p.bibtex | split: "{" | slice: 1 | first | split: "," | first | strip %}
    <div class="pub-item" id="{{ pid }}" data-type="{{ p.type | default: 'conference' }}">
      {% if p.image %}<img class="pub-thumb" src="{{ p.image | relative_url }}" alt="{{ p.title | escape }}" loading="lazy">{% else %}<div class="pub-thumb pub-thumb-ph {{ dt }}"><span class="ph-label{% if p.short.size > 7 %} small{% endif %}">{{ p.short }}</span></div>{% endif %}
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no {{ cls }}">[{{ code }}-{{ num }}]</span> {{ p.title }}{% if p.title_ko %}<span class="pub-title-ko">{{ p.title_ko }}</span>{% endif %}</p>
        <p class="pub-authors">{{ authors }}</p>
        <p class="pub-venue">{{ p.venue }}{% if p.award %} <span class="award"><img class="award-icon" src="/assets/images/trophy.svg" alt="Award">{{ p.award }}</span>{% if p.award_note %}<span class="award-note">{{ p.award_note }}</span>{% endif %}{% endif %}{% if p.note %} <span class="note">({{ p.note }})</span>{% endif %}{% if p.jcr %}{% assign jt = p.jcr.top | plus: 0 %}{% if jt <= 10 %} <span class="kiise top">JCR Top 10% Journal</span>{% elsif jt <= 25 %} <span class="kiise q1">JCR Top 10&ndash;25% Journal</span>{% endif %}{% endif %}{% if p.kiise == "top" %} <span class="kiise top">한국정보과학회 최우수학술대회</span>{% if p.accept_rate %} <span class="acc-rate">({% if p.accept_track %}{{ p.accept_track }} acceptance rate{% else %}Acceptance rate{% endif %}: {{ p.accept_rate }}%)</span>{% endif %}{% elsif p.kiise %} <span class="kiise">한국정보과학회 우수학술대회</span>{% endif %}{% if p.jcr.category %}<span class="jcr{% if jt <= 10 %} top10{% endif %}">JIF Top {{ p.jcr.top }}% in the JCR category of "{{ p.jcr.category }}" in {{ p.jcr.year | default: p.year }}</span>{% endif %}</p>
        <p class="pub-links">{% if p.doi %}<a class="pub-link" href="https://doi.org/{{ p.doi }}">Paper Link</a> <a class="pub-doi" href="https://doi.org/{{ p.doi }}">DOI: {{ p.doi }}</a> {% elsif p.url %}<a class="pub-link" href="{{ p.url }}">{{ p.url_label | default: "Paper Link" }}</a> {% endif %}{% if p.arxiv %}{% if p.arxiv contains "://" %}{% assign ax = p.arxiv %}{% else %}{% assign ax = "https://arxiv.org/abs/" | append: p.arxiv %}{% endif %}<a class="pub-extra" href="{{ ax }}"><i class="ai fas fa-file-alt"></i> arXiv</a> {% endif %}{% if p.code %}<a class="pub-extra" href="{{ p.code }}"><i class="fab fa-github"></i> Code</a> {% endif %}{% if p.project %}<a class="pub-extra" href="{{ p.project }}"><i class="fas fa-globe"></i> Project</a> {% endif %}{% if p.demo %}<a class="pub-extra" href="{{ p.demo }}"><i class="fas fa-play-circle"></i> Demo</a> {% endif %}{% if p.video %}<a class="pub-extra" href="{{ p.video }}"><i class="fab fa-youtube"></i> Video</a> {% endif %}{% if p.dataset %}<a class="pub-extra" href="{{ p.dataset }}"><i class="fas fa-database"></i> Dataset</a> {% endif %}{% if p.slides %}<a class="pub-extra" href="{{ p.slides }}"><i class="fas fa-chalkboard"></i> Slides</a> {% endif %}{% if p.bibtex %}<button class="pub-bib-btn" type="button">BibTeX</button>{% endif %} <a class="pub-perma" href="#{{ pid }}" title="Copy a direct link to this paper">&#128279; Copy Link</a></p>
        {% if p.bibtex %}<pre class="pub-bib" hidden>{{ p.bibtex | strip | xml_escape }}</pre>{% endif %}
      </div>
    </div>
{% endfor %}
{% endfor %}
  </div><!-- /.pub-list -->

</div><!-- /.page-wrapper -->

<script>
  (function () {
    document.querySelectorAll('.pub-bib-btn').forEach(function (b) {
      b.addEventListener('click', function () {
        var pre = b.closest('.pub-info').querySelector('.pub-bib');
        if (!pre) return;
        var show = pre.hasAttribute('hidden');
        if (show) pre.removeAttribute('hidden'); else pre.setAttribute('hidden', '');
        b.textContent = show ? 'Hide BibTeX' : 'BibTeX';
      });
    });
    document.querySelectorAll('.pub-perma').forEach(function (a) {
      a.addEventListener('click', function (ev) {
        var url = location.origin + location.pathname + a.getAttribute('href');
        if (!navigator.clipboard) return;          // fall back to a normal jump
        ev.preventDefault();
        history.replaceState(null, '', a.getAttribute('href'));
        navigator.clipboard.writeText(url).then(function () {
          a.classList.add('done'); a.textContent = '\u2713 Link copied';
          setTimeout(function () { a.classList.remove('done'); a.innerHTML = '&#128279; Copy Link'; }, 1800);
        });
      });
    });
    document.querySelectorAll('.pub-bib').forEach(function (pre) {
      pre.title = 'Click to copy';
      pre.style.cursor = 'copy';
      pre.addEventListener('click', function () {
        if (!navigator.clipboard) return;
        navigator.clipboard.writeText(pre.textContent).then(function () {
          var b = pre.closest('.pub-info').querySelector('.pub-bib-btn');
          if (b) { b.textContent = 'Copied!'; setTimeout(function () { b.textContent = 'Hide BibTeX'; }, 1500); }
        });
      });
    });
  })();
</script>


<script>
  (function () {
    var btns = document.querySelectorAll('.pub-filter button');
    var list = document.querySelector('.pub-list');
    if (!btns.length || !list) return;
    function apply(f) {
      var items = list.querySelectorAll('.pub-item');
      items.forEach(function (it) {
        it.classList.toggle('hidden', f !== 'all' && it.getAttribute('data-type') !== f);
      });
      list.querySelectorAll('.year-head').forEach(function (h) {
        var el = h.nextElementSibling, any = false;
        while (el && !el.classList.contains('year-head')) {
          if (el.classList.contains('pub-item') && !el.classList.contains('hidden')) any = true;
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

<div class="pub-lightbox" role="dialog" aria-modal="true" aria-label="Enlarged figure"><button class="lb-close" type="button" aria-label="Close">&times;</button><img alt=""></div>
<script>
  (function () {
    var box = document.querySelector('.pub-lightbox'), big = box.querySelector('img');
    function close() { box.classList.remove('open'); big.removeAttribute('src'); document.body.style.overflow = ''; }
    document.querySelectorAll('img.pub-thumb').forEach(function (im) {
      im.addEventListener('click', function () {
        big.src = im.currentSrc || im.src; big.alt = im.alt;
        box.classList.add('open'); document.body.style.overflow = 'hidden';
      });
    });
    box.addEventListener('click', close);
    document.addEventListener('keydown', function (e) { if (e.key === 'Escape' && box.classList.contains('open')) close(); });
  })();
</script>


  

