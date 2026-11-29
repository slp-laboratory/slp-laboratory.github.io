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
  .proj-filter { display: flex; flex-wrap: wrap; gap: 8px; margin: 0 0 18px; }
  .proj-filter button {
    border: 1px solid #c7d7ea;
    background: #fff;
    color: #0b2545;
    border-radius: 999px;
    padding: 6px 14px;
    font-size: 14px;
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
    font-size: 12px;
    font-weight: 800;
    border-radius: 4px;
    padding: 2px 8px;
    white-space: nowrap;
  }
  .proj-no { color: #fff; min-width: 28px; text-align: center; font-size: 13px; }
  .proj-no.gov { background: #1d4ed8; }
  .proj-no.industry { background: #c2410c; }
  .proj-no.contract { background: #047857; }
  .proj-kind.gov { color: #1d4ed8; background: #eff6ff; border: 1px solid #bfdbfe; }
  .proj-kind.industry { color: #c2410c; background: #fff7ed; border: 1px solid #fed7aa; }
  .proj-kind.contract { color: #047857; background: #ecfdf5; border: 1px solid #a7f3d0; }
  .proj-status.on { color: #b91c1c; background: #fef2f2; border: 1px solid #fecaca; }
  .proj-status.off { color: #6b7280; background: #f3f4f6; border: 1px solid #e5e7eb; }
  .proj-title { font-size: 17px; font-weight: 700; color: #111; line-height: 1.45; margin: 0; }
  .proj-tag { font-size: 14px; font-weight: 600; color: #374151; margin: 0; }
  .proj-period { font-size: 14px; font-style: italic; color: #555; margin: 0; }
  .proj-wrap .hidden { display: none; }

  @media (max-width: 640px) {
    .proj-item { flex-direction: column; gap: 12px; }
    .proj-thumb { width: 100%; flex: none; height: 180px; }
  }
</style>

<div class="proj-wrap">
  <div class="proj-legend">
    <p><span class="proj-no gov">#</span> <b>정부과제</b> (Government R&amp;D: NRF, IITP, TIPA 등) &nbsp;
       <span class="proj-no industry">#</span> <b>산학과제</b> (Industry-funded) &nbsp;
       <span class="proj-no contract">#</span> <b>연구용역과제</b> (Research contracts)</p>
    <p>Projects are numbered in order of start date (oldest = 1) and grouped by start year.</p>
  </div>

  <div class="proj-filter">
    <button class="active" data-filter="all">All (16)</button>
    <button data-filter="gov">정부과제 (9)</button>
    <button data-filter="industry">산학과제 (5)</button>
    <button data-filter="contract">연구용역과제 (2)</button>
    <button data-filter="ongoing">진행중 (9)</button>
  </div>

  <div class="proj-list">

    <h2 class="year-head" data-year="2026">2026 <span class="year-n">(7 Projects)</span></h2>
    <p class="year-count">정부과제: 2, 산학과제: 3, 연구용역과제: 2</p>

    <div class="proj-item" data-kind="contract">
      <img class="proj-thumb" src="/assets/images/projects/spo_project_deepfake_2026.png" alt="오디오 딥페이크 탐지 취약성 데이터 생성 파이프라인 SW">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no contract">16</span><span class="proj-kind contract">연구용역과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">오디오 딥페이크 탐지 취약성 데이터 생성 파이프라인 SW</p>
        <p class="proj-tag">한국전자기술연구원(KETI; Korea Electronics Institute Technology Institute)</p>
        <p class="proj-period">2026.09.01 &ndash; 2026.11.30</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/apollo.png" alt="노년층 인지 능력 저하 탐지를 위한 거대 언어 모델(LLM) 프롬프트 자동 최적화 기술 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">15</span><span class="proj-kind gov">정부과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">노년층 인지 능력 저하 탐지를 위한 거대 언어 모델(LLM) 프롬프트 자동 최적화 기술 개발</p>
        <p class="proj-tag">한국 연구재단 - 핵심 연구(기본연구A)</p>
        <p class="proj-period">2026.09.01 &ndash; 2027.08.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="industry">
      <img class="proj-thumb" src="/assets/images/projects/rag.png" alt="청음 품질 지능형 자동 판정 고도화를 위한 AI모델 및 Agent개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no industry">14</span><span class="proj-kind industry">산학과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">청음 품질 지능형 자동 판정 고도화를 위한 AI모델 및 Agent개발</p>
        <p class="proj-tag">(주) 에이아이웍스 (AIWORKX)</p>
        <p class="proj-period">2026.08.01 &ndash; 2026.12.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="industry">
      <img class="proj-thumb" src="/assets/images/projects/vla_vlm.png" alt="AI 기반 SoC 불량 조기 검출을 위한 모바일 게임 QA 테스트">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no industry">13</span><span class="proj-kind industry">산학과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">AI 기반 SoC 불량 조기 검출을 위한 모바일 게임 QA 테스트</p>
        <p class="proj-tag">(주) 에이아이웍스 (AIWORKX)</p>
        <p class="proj-period">2026.06.01 &ndash; 2027.05.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="contract">
      <img class="proj-thumb" src="/assets/images/projects/spo_project_deepfake_2026.png" alt="새로운 음성합성 기술과 화자 인식에 강인한 페이크 보이스 탐지 기술 개발 연구">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no contract">12</span><span class="proj-kind contract">연구용역과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">새로운 음성합성 기술과 화자 인식에 강인한 페이크 보이스 탐지 기술 개발 연구</p>
        <p class="proj-tag">대검찰청 법과학분석과</p>
        <p class="proj-period">2026.05.21 &ndash; 2026.12.04</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/912_tipa.png" alt="발화 단계 실시간 개입 기반 Audio-LLM 음성 민감정보 보호 인프라 고도화 및 사업화">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">11</span><span class="proj-kind gov">정부과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">발화 단계 실시간 개입 기반 Audio-LLM 음성 민감정보 보호 인프라 고도화 및 사업화</p>
        <p class="proj-tag">중소기업기술정보진흥원(Korea Technology and Information Promotion Agency for SMEs; TIPA) - 산학연 Collabo R&D(R&D)</p>
        <p class="proj-period">2026.04.01 &ndash; 2028.03.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="industry">
      <img class="proj-thumb" src="/assets/images/projects/iscream.png" alt="영어독서플랫폼 AI 음성 및 감정 분석 API 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no industry">10</span><span class="proj-kind industry">산학과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">영어독서플랫폼 AI 음성 및 감정 분석 API 개발</p>
        <p class="proj-tag">(주) 아이스크림 미디어</p>
        <p class="proj-period">2026.02.01 &ndash; 2026.07.31</p>
      </div>
    </div>

    <h2 class="year-head" data-year="2025">2025 <span class="year-n">(5 Projects)</span></h2>
    <p class="year-count">정부과제: 4, 산학과제: 1</p>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/ssiat.png" alt="극소량 파인튜닝을 통해 LLM으로부터 구현하는 범용 생성형 음성 모델">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">9</span><span class="proj-kind gov">정부과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">극소량 파인튜닝을 통해 LLM으로부터 구현하는 범용 생성형 음성 모델</p>
        <p class="proj-tag">한국 연구재단 - 우수 신진 씨앗 과제</p>
        <p class="proj-period">2025.09.01 &ndash; 2026.08.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/etrisdx.png" alt="SDx 지능형 서비스의 최적 실행을 위한 생성형AI 지원 시스템SW 프레임워크 기술개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">8</span><span class="proj-kind gov">정부과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">SDx 지능형 서비스의 최적 실행을 위한 생성형AI 지원 시스템SW 프레임워크 기술개발</p>
        <p class="proj-tag">정보통신기획평가원(Institute of Information & communications Technology Planning & Evaluation; IITP)</p>
        <p class="proj-period">2025.07.01 &ndash; 2028.12.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/912_tipa.png" alt="AI 기반 실시간 음성 보호 및 LLM기반 민감 정보 탐지를 통해 정보 유출 방지를 위한AI 동적 교란(Adversarial Perturbation) 신호 생성 기술 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">7</span><span class="proj-kind gov">정부과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">AI 기반 실시간 음성 보호 및 LLM기반 민감 정보 탐지를 통해 정보 유출 방지를 위한AI 동적 교란(Adversarial Perturbation) 신호 생성 기술 개발</p>
        <p class="proj-tag">중소기업기술정보진흥원(Korea Technology and Information Promotion Agency for SMEs; TIPA)</p>
        <p class="proj-period">2025.05.01 &ndash; 2025.12.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/starfellowship.PNG" alt="AI스타펠로우십지원, 사회적 가치 정렬을 내재한 체화된 온디바이스 에이전트">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">6</span><span class="proj-kind gov">정부과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">AI스타펠로우십지원, 사회적 가치 정렬을 내재한 체화된 온디바이스 에이전트</p>
        <p class="proj-tag">정보통신기획평가원(Institute of Information & communications Technology Planning & Evaluation; IITP)</p>
        <p class="proj-period">2025.04.01 &ndash; 2030.12.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="industry">
      <img class="proj-thumb" src="/assets/images/projects/ey.png" alt="삼성전자 DS부문 DRAM 연구개발 IT Master Plan">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no industry">5</span><span class="proj-kind industry">산학과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">삼성전자 DS부문 DRAM 연구개발 IT Master Plan</p>
        <p class="proj-tag">(주) 에코아이티</p>
        <p class="proj-period">2025.01.20 &ndash; 2025.02.28</p>
      </div>
    </div>

    <h2 class="year-head" data-year="2024">2024 <span class="year-n">(4 Projects)</span></h2>
    <p class="year-count">정부과제: 3, 산학과제: 1</p>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/9-1-2_DidimDol.png" alt="GAN기반 적대적 음성 생성 메커니즘을 통한 고도화된 적대적 perturbation 생성 알고리즘 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">4</span><span class="proj-kind gov">정부과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">GAN기반 적대적 음성 생성 메커니즘을 통한 고도화된 적대적 perturbation 생성 알고리즘 개발</p>
        <p class="proj-tag">LINC 3.0 사업 지원과제</p>
        <p class="proj-period">2024.10.01 &ndash; 2025.01.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="industry">
      <img class="proj-thumb" src="/assets/images/projects/Diarization.PNG" alt="고성능 한국어 화자 식별 및 인증 시스템 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no industry">3</span><span class="proj-kind industry">산학과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">고성능 한국어 화자 식별 및 인증 시스템 개발</p>
        <p class="proj-tag">(주) 엘솔루 (LLsoLLu)</p>
        <p class="proj-period">2024.09.02 &ndash; 2025.08.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/agi.png" alt="태스크에 무관한 자가 인지 및 학습 기반 범용 인공지능 핵심 기술 개발">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">2</span><span class="proj-kind gov">정부과제</span><span class="proj-status off">종료 · Completed</span></p>
        <p class="proj-title">태스크에 무관한 자가 인지 및 학습 기반 범용 인공지능 핵심 기술 개발</p>
        <p class="proj-tag">정보통신기획평가원(Institute of Information & communications Technology Planning & Evaluation; IITP)</p>
        <p class="proj-period">2024.07.01 &ndash; 2025.12.31</p>
      </div>
    </div>

    <div class="proj-item" data-kind="gov">
      <img class="proj-thumb" src="/assets/images/projects/koreaai.png" alt="인공지능 대학원 지원">
      <div class="proj-info">
        <p class="proj-meta"><span class="proj-no gov">1</span><span class="proj-kind gov">정부과제</span><span class="proj-status on">진행중 · Ongoing</span></p>
        <p class="proj-title">인공지능 대학원 지원</p>
        <p class="proj-tag">정보통신기획평가원(Institute of Information & communications Technology Planning & Evaluation; IITP)</p>
        <p class="proj-period">2024.03.01 &ndash; 2028.12.31</p>
      </div>
    </div>

  </div>
</div>

<script>
  (function () {
    var btns = document.querySelectorAll('.proj-filter button');
    var list = document.querySelector('.proj-list');
    function apply(f) {
      list.querySelectorAll('.proj-item').forEach(function (it) {
        var ok = f === 'all' || it.getAttribute('data-kind') === f ||
                 (f === 'ongoing' && it.querySelector('.proj-status.on'));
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
