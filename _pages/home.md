---
permalink: /home/
toc: true
layout: home
author_profile: false
# sidebar:
#   nav: "docs"
---

<style>
  .slp-home {
    --slp-navy: #0b2545;
    --slp-blue: #1d4ed8;
    --slp-crimson: #8b0029;
    --slp-ink: #1f2937;
    --slp-muted: #5b6472;
    --slp-line: #e5e7eb;
    --slp-soft: #f5f7fb;
    color: var(--slp-ink);
    font-family: "Pretendard", "Noto Sans KR", -apple-system, "Segoe UI", Arial, sans-serif;
  }
  .slp-home a { text-decoration: none; }

  /* ── Hero ── */
  .slp-hero {
    position: relative;
    min-height: 420px;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 64px 20px;
    color: #fff;
    background:
      linear-gradient(135deg, rgba(11,37,69,0.88) 0%, rgba(29,78,216,0.70) 60%, rgba(139,0,41,0.65) 100%),
      url("/assets/images/research_area/genspeech.PNG") center / cover no-repeat;
    border-radius: 0 0 18px 18px;
  }
  .slp-hero .eyebrow {
    display: inline-block;
    font-size: 13px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    padding: 5px 12px;
    border: 1px solid rgba(255,255,255,0.55);
    border-radius: 999px;
    margin-bottom: 18px;
  }
  .slp-hero h1 {
    color: #fff;
    font-size: clamp(28px, 5vw, 52px);
    line-height: 1.15;
    margin: 0 0 12px;
    font-weight: 800;
  }
  .slp-hero .ko {
    font-size: clamp(16px, 2.2vw, 22px);
    margin: 0 0 8px;
    opacity: 0.95;
  }
  .slp-hero .tagline {
    font-size: clamp(14px, 1.6vw, 18px);
    max-width: 720px;
    margin: 0 auto 28px;
    opacity: 0.9;
  }
  .slp-btns { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
  .slp-btn {
    display: inline-block;
    padding: 11px 22px;
    border-radius: 999px;
    font-weight: 700;
    font-size: 15px;
    transition: transform .15s ease, box-shadow .15s ease;
  }
  .slp-btn:hover { transform: translateY(-2px); box-shadow: 0 6px 16px rgba(0,0,0,0.25); }
  .slp-btn.primary { background: #fff; color: var(--slp-navy) !important; }
  .slp-btn.ghost { border: 2px solid #fff; color: #fff !important; }

  /* ── Stats strip ── */
  .slp-stats {
    max-width: 1100px;
    margin: -44px auto 0;
    position: relative;
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    background: #fff;
    border-radius: 14px;
    box-shadow: 0 10px 30px rgba(11,37,69,0.12);
    overflow: hidden;
  }
  .slp-stat { padding: 22px 12px; text-align: center; border-right: 1px solid var(--slp-line); }
  .slp-stat:last-child { border-right: none; }
  .slp-stat .num { font-size: 30px; font-weight: 800; color: var(--slp-blue); line-height: 1.1; }
  .slp-stat .label { font-size: 13px; color: var(--slp-muted); margin-top: 6px; }

  /* ── Sections ── */
  .slp-section { max-width: 1200px; margin: 72px auto 0; padding: 0 20px; }
  .slp-section-head { display: flex; align-items: baseline; justify-content: space-between; gap: 12px; flex-wrap: wrap; margin-bottom: 22px; }
  .slp-section-head h2 {
    font-size: 26px;
    margin: 0;
    color: var(--slp-navy);
    border: none;
    padding-left: 12px;
    border-left: 5px solid var(--slp-crimson);
  }
  .slp-section-head a { font-size: 14px; font-weight: 600; color: var(--slp-blue); }

  /* ── Research cards ── */
  .slp-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 22px; }
  .slp-card {
    background: #fff;
    border: 1px solid var(--slp-line);
    border-radius: 12px;
    overflow: hidden;
    transition: transform .18s ease, box-shadow .18s ease;
  }
  .slp-card:hover { transform: translateY(-4px); box-shadow: 0 12px 28px rgba(11,37,69,0.12); }
  .slp-card img { width: 100%; height: 170px; object-fit: cover; display: block; }
  .slp-card .body { padding: 16px 18px 20px; }
  .slp-card h3 { font-size: 17px; margin: 0 0 8px; color: var(--slp-navy); }
  .slp-card p { font-size: 14px; color: var(--slp-muted); margin: 0; line-height: 1.55; }

  /* ── Highlights ── */
  .slp-hl { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
  .slp-hl .slp-card img { height: 140px; object-fit: contain; background: #fff; padding: 8px; border-bottom: 1px solid var(--slp-line); }
  .slp-venue {
    display: inline-block;
    font-size: 12px;
    font-weight: 700;
    color: #fff;
    background: var(--slp-navy);
    border-radius: 4px;
    padding: 2px 8px;
    margin-bottom: 8px;
  }
  .slp-venue.j { background: var(--slp-crimson); }
  .slp-hl h3 { font-size: 15px; line-height: 1.4; }

  /* ── Recruit banner ── */
  .slp-recruit {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    flex-wrap: wrap;
    padding: 28px 32px;
    border-radius: 14px;
    color: #fff;
    background: linear-gradient(120deg, var(--slp-navy), var(--slp-blue));
  }
  .slp-recruit h2 { color: #fff; margin: 0 0 8px; font-size: 24px; border: none; }
  .slp-recruit p { margin: 0; font-size: 15px; opacity: 0.95; line-height: 1.6; }

  /* ── News ── */
  .slp-news { list-style: none; margin: 0; padding: 0; border-top: 1px solid var(--slp-line); }
  .slp-news li {
    display: flex;
    gap: 16px;
    align-items: flex-start;
    padding: 14px 4px;
    border-bottom: 1px solid var(--slp-line);
    font-size: 15px;
    margin: 0;
  }
  .slp-date {
    flex: 0 0 82px;
    text-align: center;
    font-size: 13px;
    font-weight: 700;
    color: var(--slp-blue);
    background: var(--slp-soft);
    border-radius: 6px;
    padding: 4px 0;
  }
  .slp-tag { font-size: 11px; font-weight: 700; color: var(--slp-crimson); margin-right: 6px; }

  @media (max-width: 900px) {
    .slp-grid { grid-template-columns: repeat(2, 1fr); }
    .slp-hl { grid-template-columns: repeat(2, 1fr); }
    .slp-stats { grid-template-columns: repeat(2, 1fr); margin: -36px 16px 0; }
    .slp-stat:nth-child(2) { border-right: none; }
    .slp-stat:nth-child(-n+2) { border-bottom: 1px solid var(--slp-line); }
  }
  @media (max-width: 600px) {
    .slp-grid, .slp-hl { grid-template-columns: 1fr; }
    .slp-hero { min-height: 360px; padding: 48px 16px 72px; }
    .slp-section { margin-top: 52px; padding: 0 16px; }
    .slp-recruit { padding: 22px 20px; }
    .slp-date { flex-basis: 70px; }
  }
</style>

<div class="slp-home">

  <!-- ── Hero ── -->
  <section class="slp-hero">
    <div>
      <span class="eyebrow">Korea University</span>
      <h1>Speech and Language Processing Lab</h1>
      <p class="ko">고려대학교 음성 및 언어 처리 연구실</p>
      <p class="tagline">We build generative speech &amp; language models, efficient on-device AI, and biomedical AI that understand people.</p>
      <div class="slp-btns">
        <a class="slp-btn primary" href="/publications/">Publications</a>
        <a class="slp-btn ghost" href="/contact/">Join Us</a>
      </div>
    </div>
  </section>

  <!-- ── Stats ── -->
  <div class="slp-stats">
    <div class="slp-stat"><div class="num">13</div><div class="label">Papers in 2026</div></div>
    <div class="slp-stat"><div class="num">90+</div><div class="label">Journal &amp; Conference Papers</div></div>
    <div class="slp-stat"><div class="num">37</div><div class="label">Issued Patents (US 23, KR 14)</div></div>
    <div class="slp-stat"><div class="num">IEEE SPS</div><div class="label">Best Paper Award (2019)</div></div>
  </div>

  <!-- ── Recent Highlights ── -->
  <section class="slp-section">
    <div class="slp-section-head">
      <h2>Recent Highlights</h2>
      <a href="/publications/">All publications &rarr;</a>
    </div>
    <div class="slp-hl">
      <a class="slp-card" href="/publications/">
        <img src="/assets/images/paper/jbhi_2026_fig_2.png" alt="Delta2Gamma multi-band EEG representation learning">
        <div class="body">
          <span class="slp-venue j">IEEE J-BHI 2026</span>
          <h3>Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification</h3>
        </div>
      </a>
      <a class="slp-card" href="/publications/">
        <img src="/assets/images/paper/higraph.PNG" alt="HiGraph">
        <div class="body">
          <span class="slp-venue">EMNLP 2026 Findings</span>
          <h3>HiGraph: Explicit Discrepancy Reasoning for Joint Pronunciation Assessment</h3>
        </div>
      </a>
      <a class="slp-card" href="/publications/">
        <img src="/assets/images/paper/tooldf.PNG" alt="TOOLDF">
        <div class="body">
          <span class="slp-venue">EMNLP 2026 Findings</span>
          <h3>TOOLDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection</h3>
        </div>
      </a>
      <a class="slp-card" href="/publications/">
        <img src="/assets/images/paper/taslp_ale.png" alt="Sleep sound event detection with adaptive line enhancer">
        <div class="body">
          <span class="slp-venue j">IEEE/ACM TASLP 2026</span>
          <h3>End-to-End Sleep Sound Event Detection via Adaptive Line Enhancer Confidence Fusion</h3>
        </div>
      </a>
    </div>
  </section>

  <!-- ── Research Areas ── -->
  <section class="slp-section">
    <div class="slp-section-head">
      <h2>Research Areas</h2>
      <a href="/research_area/">Learn more &rarr;</a>
    </div>
    <div class="slp-grid">
      <div class="slp-card">
        <img src="/assets/images/research_area/genspeech.PNG" alt="Generative Speech/Language Model">
        <div class="body">
          <h3>Generative Speech/Language Model</h3>
          <p>AI systems that understand and generate human-like speech and text, for natural communication and assistive technologies.</p>
        </div>
      </div>
      <div class="slp-card">
        <img src="/assets/images/research_area/compression.PNG" alt="Model Compression and Optimization">
        <div class="body">
          <h3>Model Compression &amp; Optimization</h3>
          <p>Compression and optimization techniques that shrink deep learning models for on-device and resource-limited settings.</p>
        </div>
      </div>
      <div class="slp-card">
        <img src="/assets/images/research_area/multimodal.PNG" alt="Multimodal Processing">
        <div class="body">
          <h3>Multimodal Processing</h3>
          <p>Systems that combine and interpret visual, auditory, and textual data to improve interaction and decision-making.</p>
        </div>
      </div>
      <div class="slp-card">
        <img src="/assets/images/research_area/speech.PNG" alt="Speech Recognition and Synthesis">
        <div class="body">
          <h3>Speech Recognition/Synthesis</h3>
          <p>Accurate speech recognition and expressive speech synthesis across languages, speakers, and emotions.</p>
        </div>
      </div>
      <div class="slp-card">
        <img src="/assets/images/research_area/nlu.PNG" alt="Natural Language Understanding">
        <div class="body">
          <h3>Natural Language Understanding</h3>
          <p>AI that comprehends context and nuanced meaning, enabling more accurate and reliable language interactions.</p>
        </div>
      </div>
      <div class="slp-card">
        <img src="/assets/images/research_area/biomedical.png" alt="Biomedical AI and Biosignal Processing">
        <div class="body">
          <h3>Biomedical AI &amp; Biosignal Processing</h3>
          <p>Robust, interpretable AI for biosignals and multimodal healthcare data, from EEG-based dementia detection to sleep analysis.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ── Recruit ── -->
  <section class="slp-section">
    <div class="slp-recruit">
      <div>
        <h2>We are recruiting!</h2>
        <p>Highly motivated M.S. / Ph.D. / integrated-program students and undergraduate research interns are welcome.<br>
        음성·언어 처리, 생성 모델, 바이오신호 AI에 관심 있는 석사·박사·석박통합 과정 학생과 학부연구생을 모집합니다.</p>
      </div>
      <a class="slp-btn primary" href="/contact/">지원 방법 / How to Apply</a>
    </div>
  </section>

  <!-- ── News ── -->
  <section class="slp-section" style="margin-bottom: 40px;">
    <div class="slp-section-head">
      <h2>Lab News</h2>
    </div>
    <ul class="slp-news">
      <li><span class="slp-date">2026.11</span><span><span class="slp-tag">PAPER</span>Paper on self-supervised multi-band EEG representation learning for dementia classification published in IEEE J-BHI.</span></li>
      <li><span class="slp-date">2026.10</span><span><span class="slp-tag">PAPER</span>Two papers (HiGraph, TOOLDF) presented at EMNLP 2026 (Findings).</span></li>
      <li><span class="slp-date">2026.10</span><span><span class="slp-tag">PAPER</span>Two papers presented at IEEE BioCAS 2026.</span></li>
      <li><span class="slp-date">2026.09</span><span><span class="slp-tag">PAPER</span>Four papers presented at INTERSPEECH 2026, including one in the Long Paper Track.</span></li>
      <li><span class="slp-date">2026.09</span><span><span class="slp-tag">PAPER</span>Paper on sleep sound event detection published in IEEE/ACM TASLP.</span></li>
      <li><span class="slp-date">2026.07</span><span><span class="slp-tag">PAPER</span>LMMSE published in Information Sciences.</span></li>
      <li><span class="slp-date">2026.06</span><span><span class="slp-tag">PAPER</span>One paper presented at IJCNN 2026.</span></li>
      <li><span class="slp-date">2026.05</span><span><span class="slp-tag">PAPER</span>One paper presented at ICASSP 2026.</span></li>
      <li><span class="slp-date">2025.12</span><span><span class="slp-tag">PAPER</span>One paper presented at IEEE ASRU 2025.</span></li>
      <li><span class="slp-date">2025.11</span><span><span class="slp-tag">PAPER</span>Paper on chain-of-thought reasoning for Alzheimer's disease detection published in IEEE TNSRE.</span></li>
      <li><span class="slp-date">2025.03</span><span><span class="slp-tag">LAB</span>One integrated Ph.D. student and three M.S. students joined the lab.</span></li>
      <li><span class="slp-date">2024.09</span><span><span class="slp-tag">LAB</span>One Ph.D. student and two M.S. students joined the lab.</span></li>
      <li><span class="slp-date">2024.03</span><span><span class="slp-tag">LAB</span>Two M.S. students joined the lab.</span></li>
      <li><span class="slp-date">2024.03</span><span><span class="slp-tag">LAB</span>Speech and Language Processing Lab was founded at Korea University.</span></li>
    </ul>
  </section>

</div>
