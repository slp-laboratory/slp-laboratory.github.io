---
permalink: /contact/
title: "Join Us"
toc: true
#sidebar:
#  nav: "docs"
---

<style>
  .join-wrap { max-width: 1200px; margin: 0 auto; padding: 10px 8px 60px; color: #1f2937; }
  .join-hero {
    display: flex; align-items: center; gap: 36px; flex-wrap: wrap;
    padding: 32px 36px; border-radius: 16px; color: #fff;
    background: linear-gradient(120deg, #0b2545, #1d4ed8);
  }
  .join-hero img { width: 220px; max-width: 40%; border-radius: 14px; background: #fff; }
  .join-hero .txt { flex: 1 1 360px; }
  .join-hero h1 { color: #fff; margin: 0 0 10px; font-size: 30px; border: none; }
  .join-hero p { margin: 6px 0; font-size: 16px; line-height: 1.7; color: #e5edf8; }
  .join-contact { margin-top: 14px; padding: 0; list-style: none; }
  .join-contact li { margin: 4px 0; font-size: 15px; }
  .join-contact a { color: #fff !important; font-weight: 700; text-decoration: underline; }
  .join-wrap h2 {
    margin: 44px 0 18px; padding: 2px 0 2px 12px; font-size: 22px; color: #0b2545;
    border-left: 5px solid #8b0029; border-bottom: none;
  }
  .steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
  .step {
    background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 22px 18px;
    text-align: center; box-shadow: 0 4px 14px rgba(11,37,69,0.06);
  }
  .step-icon {
    width: 54px; height: 54px; margin: 0 auto 14px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px; font-weight: 800; color: #fff; background: #0b2545;
  }
  .step:nth-child(4) .step-icon { background: #8b0029; }
  .step strong { display: block; color: #0b2545; font-size: 16px; margin-bottom: 8px; }
  .step p { margin: 0; font-size: 14px; color: #4b5563; line-height: 1.6; }
  .step .ko { margin-top: 6px; color: #6b7280; font-size: 13px; }
  @media (max-width: 900px) { .steps { grid-template-columns: repeat(2, 1fr); } }
  @media (max-width: 560px) {
    .steps { grid-template-columns: 1fr; }
    .join-hero { padding: 24px 20px; }
    .join-hero img { max-width: 60%; }
  }
</style>

<div class="join-wrap">
  <div class="join-hero">
    <img src="/assets/images/mail.PNG" alt="Contact SLP Lab">
    <div class="txt">
      <h1>Join SLP Lab</h1>
      <p><strong>We are looking for highly motivated prospective graduate students (M.S. / Ph.D. / integrated M.S.&ndash;Ph.D.) and undergraduate research interns.</strong></p>
      <p>음성·언어 처리, 생성 모델, 모델 경량화, 바이오신호 AI에 관심 있는 대학원생(석사·박사·석박통합)과 학부연구생을 모집합니다.</p>
      <ul class="join-contact">
        <li>Email: <a href="mailto:chanwcom@korea.ac.kr">chanwcom@korea.ac.kr</a> (Prof. Chanwoo Kim)</li>
        <li>Address: Woojung Hall of Informatics #207B, 145 Anam-ro, Seongbuk-gu, Seoul 02841, Korea (고려대학교 우정정보관 207B호)</li>
      </ul>
    </div>
  </div>

  <h2>How to Apply / 지원 절차</h2>
  <div class="steps">
    <div class="step">
      <div class="step-icon">01</div>
      <strong>Document Submission</strong>
      <p>Please submit your application documents via email.</p>
      <p class="ko">이메일로 지원 서류를 보내 주세요.</p>
    </div>
    <div class="step">
      <div class="step-icon">02</div>
      <strong>Interview with Professor</strong>
      <p>Applicants who pass the document screening will have an interview with the professor.</p>
      <p class="ko">서류 검토 후 교수님과 면담을 진행합니다.</p>
    </div>
    <div class="step">
      <div class="step-icon">03</div>
      <strong>Apply to Korea University</strong>
      <p>After the interview, please apply for admission to the Korea University graduate school.</p>
      <p class="ko">면담 후 고려대학교 대학원 입학 전형에 지원합니다.</p>
    </div>
    <div class="step">
      <div class="step-icon">04</div>
      <strong>Welcome to SLP Lab</strong>
      <p>Once admitted, you will become a member of the research lab.</p>
      <p class="ko">합격 후 연구실 구성원으로 함께합니다.</p>
    </div>
  </div>
</div>
