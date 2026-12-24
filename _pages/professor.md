---
permalink: /professor/
title: "Professor"
toc: true
#sidebar:
#  nav: "docs"
---

<style>
  .professor-card { max-width: 1100px; margin: 0 auto; padding: 20px 8px 60px; color: #1f2937; }
  .professor-card > img {
    width: 200px; height: auto; float: left; margin: 0 32px 20px 0;
    border-radius: 12px; box-shadow: 0 10px 28px rgba(11,37,69,0.18);
  }
  .professor-card .info {
    overflow: hidden; padding: 22px 26px; border-radius: 12px;
    background: linear-gradient(135deg, #f5f7fb, #eef4fb); border: 1px solid #dbe5f1;
  }
  .professor-card .info h1 { margin: 0 0 6px; color: #0b2545; font-size: 30px; font-weight: 800; border: none; }
  .professor-card .info p { margin: 8px 0 0; font-size: 15px; line-height: 1.8; }
  .professor-card h2 {
    clear: both; margin: 44px 0 16px; padding: 2px 0 2px 12px;
    font-size: 22px; color: #0b2545; border-left: 5px solid #8b0029; border-bottom: none;
  }
  .professor-card h3 { margin: 22px 0 8px; font-size: 16px; color: #374151; }

  .bio p { margin: 0 0 14px; font-size: 15.5px; line-height: 1.85; color: #1f2937; text-align: justify; }

  /* Education / work: logo + text rows */
  .cv-list { display: flex; flex-direction: column; gap: 12px; }
  .cv-item {
    display: flex; gap: 18px; align-items: center; padding: 14px 18px;
    background: #fff; border: 1px solid #e5e7eb; border-radius: 12px;
    box-shadow: 0 2px 8px rgba(11,37,69,0.04);
  }
  .cv-logo {
    flex: 0 0 72px; width: 72px; height: 52px; border-radius: 8px; background: #fff; box-sizing: border-box;
    display: flex; align-items: center; justify-content: center;
  }
  .cv-logo img { width: 72px; height: 44px; object-fit: contain; }
  .cv-logo img.sq { width: 44px; height: 44px; }
  .cv-logo.mono {
    background: #eef2f7; color: #0b2545; border: 1px solid #dbe5f1; font: 800 15px/1 Arial, sans-serif; letter-spacing: .04em;
  }
  .cv-body { flex: 1; min-width: 0; }
  .cv-head { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; align-items: baseline; }
  .cv-org { font-size: 17px; font-weight: 800; color: #0b2545; }
  .cv-date { font-size: 14px; font-weight: 700; color: #4b5563; white-space: nowrap; }
  .cv-date.now { color: #b91c1c; }
  .cv-role { margin-top: 2px; font-size: 15px; color: #1f2937; line-height: 1.55; }
  .cv-loc { margin-top: 2px; font-size: 13px; color: #6b7280; }
  .cv-title { color: #1d4ed8; font-weight: 700; }
  .cv-ko { color: #1d4ed8; font-weight: 600; }
  .first-au { color: #b91c1c; font-weight: 700; }
  .cv-note { margin-top: 4px; font-size: 13.5px; color: #6b7280; line-height: 1.55; }
  .cv-sub { margin-left: 6px; font-size: 13px; font-weight: 600; color: #6b7280; white-space: nowrap; }

  /* Awards / activities: date + text rows */
  .tl { margin: 0; padding: 0; list-style: none; }
  .tl li {
    display: flex; gap: 18px; padding: 10px 4px; border-bottom: 1px dashed #e5e7eb;
    font-size: 15px; line-height: 1.6;
  }
  .tl .d { flex: 0 0 150px; font-weight: 700; color: #0b2545; white-space: nowrap; }
  .tl .t { flex: 1; }
  .tl .t em { color: #4b5563; }
  .tl a.art, .cv-role a.art, .cv-note a.art {
    display: inline-block; margin-left: 6px; padding: 0 8px; border-radius: 4px; font-size: 13px; font-weight: 700;
    color: #1d4ed8 !important; background: #eff6ff; border: 1px solid #bfdbfe; text-decoration: none !important;
  }

  .semester {
    display: inline-block; margin: 18px 0 6px; padding: 2px 12px; border-radius: 999px;
    font-size: 14px; font-weight: 700; color: #fff; background: #0b2545;
  }
  .courses { margin: 0; padding: 0; list-style: none; }
  .courses li { padding: 6px 4px; border-bottom: 1px dashed #e5e7eb; font-size: 15px; }
  .courses li b { display: inline-block; min-width: 64px; color: #8b0029; }

  @media (max-width: 640px) {
    .professor-card > img { float: none; display: block; margin: 0 auto 18px; }
    .cv-item { gap: 12px; padding: 12px; }
    .cv-logo { flex-basis: 52px; width: 52px; height: 40px; }
    .cv-logo img { width: 52px; height: 36px; }
    .tl li { flex-direction: column; gap: 2px; }
    .tl .d { flex: none; }
  }
</style>


<div class="professor-card">
  <img src="../assets/images/professor.jpg" alt="Prof. Chanwoo Kim">
  <div class="info">
    <h1>Prof. Chanwoo Kim</h1>
    <strong>Dept. of Artificial Intelligence, Korea University</strong><br><br>
    <p><strong>Address:</strong> Woo-Jung Information Center #207B, 145 Anam-ro, Seongbuk-gu, Seoul 02841, Korea<br>
    <strong>Office:</strong> Woo-Jung Information Center #207B (우정정보관 207B호)<br>
    <strong>Email:</strong> chanwcom@korea.ac.kr<br>
    <strong>More Info:</strong> <a href="https://chanwcom.github.io/">More Information about Professor</a></p>
  </div>
  <div style="clear: both;"></div>

  <h2>Biography</h2>
  <div class="bio">
    <p>Chanwoo Kim is a Professor in the Department of Artificial Intelligence at Korea University, which he joined in March 2024. He has also served as an Independent Director of Hyundai WIA since March 2025.</p>
    <p>Until December 2023, he was a corporate Executive Vice President (EVP) at Samsung Research, leading the Language and Voice Team (LVT). He joined Samsung Research in February 2018 as a corporate Vice President (VP) heading the Speech Processing Lab. At Samsung Research, he led research on end-to-end speech recognition, end-to-end text-to-speech (TTS), natural language understanding (NLU), language modeling (LM), speech enhancement, and keyword spotting, and most of these research outcomes have been commercialized in Samsung products.</p>
    <p>From February 2013 to February 2018, he was a Senior Software Engineer on the Google Speech team, where he worked on acoustic modeling for speech recognition and on improving noise robustness using deep learning techniques. He contributed to data augmentation and acoustic modeling for Google&rsquo;s speech recognition systems, as well as to the commercialization of Google AI speakers and Google speech recognition products. Before joining Google, he was a Speech Scientist at Microsoft from January 2011 to January 2013.</p>
    <p>Dr. Kim received his Ph.D. from the Language Technologies Institute, School of Computer Science, Carnegie Mellon University, in December 2010. His doctoral research focused on improving the robustness of automatic speech recognition systems in noisy environments. He received his B.S. and M.S. degrees in Electrical Engineering from Seoul National University in 1998 and 2001, respectively. From 2003 to 2005, he was a Senior Research Engineer at LG Electronics, where he worked primarily on embedded signal processing and protocol stacks for multimedia systems. Prior to LG Electronics, he worked as an R&amp;D engineer at EdumediaTek and SK Teletech.</p>
  </div>

  <h2>Education</h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/cmu.svg" alt="Carnegie Mellon University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Carnegie Mellon University</span><span class="cv-date">2010</span></div>
        <div class="cv-role">Ph.D., Language Technologies Institute, School of Computer Science</div>
        <div class="cv-loc">Pittsburgh, PA, USA</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/snu.svg" alt="Seoul National University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Seoul National University</span><span class="cv-date">2001</span></div>
        <div class="cv-role">M.S., School of Electrical Engineering and Computer Science</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/snu.svg" alt="Seoul National University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Seoul National University</span><span class="cv-date">1998</span></div>
        <div class="cv-role">B.S., School of Electrical Engineering</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/sshs.svg" alt="Seoul Science High School"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Seoul Science High School</span><span class="cv-date">1994</span></div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
  </div>

  <h2>Work Experience</h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/korea.svg" alt="Korea University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Korea University</span><span class="cv-date now">2024.03 &ndash; Present</span></div>
        <div class="cv-role"><span class="cv-title">Full Professor</span> <span class="cv-ko">(정교수)</span>, Dept. of Artificial Intelligence</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/hyundai-wia.svg" alt="Hyundai WIA"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Hyundai WIA</span><span class="cv-date now">2025.03 &ndash; Present</span></div>
        <div class="cv-role"><span class="cv-title">Independent Director</span> <span class="cv-ko">(독립이사)</span></div>
        <div class="cv-loc">Changwon, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/i-scream.svg" alt="I-Scream Media"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">I-Scream Media</span><span class="cv-date">2025.03 &ndash; 2026.02</span></div>
        <div class="cv-role"><span class="cv-title">Independent Director</span> <span class="cv-ko">(독립이사)</span></div>
        <div class="cv-loc">Seongnam, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/samsung.svg" alt="Samsung"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Samsung Research</span><span class="cv-date">2018.02 &ndash; 2023.12</span></div>
        <div class="cv-role"><span class="cv-title">Executive Vice President (EVP)</span> <span class="cv-ko">(부사장)</span>, Head of Language &amp; Voice Team <span class="cv-sub">2021.12 &ndash; 2023.12</span><br>
        <span class="cv-title">Vice President (VP)</span> <span class="cv-ko">(상무이사)</span>, Head of Speech Processing Lab <span class="cv-sub">2018.02 &ndash; 2021.12</span></div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/google.svg" alt="Google"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Google</span><span class="cv-date">2013.02 &ndash; 2018.02</span></div>
        <div class="cv-role"><span class="cv-title">Senior Software Engineer</span>, Google Speech</div>
        <div class="cv-loc">Mountain View, CA, USA</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/microsoft.svg" alt="Microsoft"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Microsoft</span><span class="cv-date">2011.01 &ndash; 2013.01</span></div>
        <div class="cv-role"><span class="cv-title">Speech Scientist</span>, Microsoft Speech</div>
        <div class="cv-loc">Redmond, WA, USA</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/lg.svg" alt="LG Electronics"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">LG Electronics</span><span class="cv-date">2003.06 &ndash; 2005.08</span></div>
        <div class="cv-role"><span class="cv-title">Senior Research Engineer</span></div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/sk.svg" alt="SK"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">SK Teletech</span><span class="cv-date">2003.03 &ndash; 2003.05</span></div>
        <div class="cv-role"><span class="cv-title">Research Engineer</span></div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/edumediatek.svg" alt="EdumediaTek"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">EdumediaTek</span><span class="cv-date">2000 &ndash; 2002</span></div>
        <div class="cv-role"><span class="cv-title">Research Engineer</span></div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
  </div>

  <h2>Societies &amp; Advisory Boards</h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/gov-korea.svg" alt="Government of the Republic of Korea"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Public Prosecution Service, Republic of Korea</span><span class="cv-date now">2026.11 &ndash; 2029.11</span></div>
        <div class="cv-role">Member, 12th Forensic Science Advisory Committee</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">IEEE Signal Processing Society, Seoul Chapter</span><span class="cv-date now">2025.01 &ndash; Present</span></div>
        <div class="cv-role">Vice Chair</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/ask.png" alt="Acoustical Society of Korea"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Acoustical Society of Korea</span><span class="cv-date now">2025.01 &ndash; Present</span></div>
        <div class="cv-role">Vice Chair</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/seoul.svg" alt="Seoul Metropolitan Government"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Seoul Metropolitan Government</span><span class="cv-date">2022.01 &ndash; 2024</span></div>
        <div class="cv-role">Member, Seoul AI Promotion Committee</div>
        <div class="cv-loc">Seoul, Korea</div>
      </div>
    </div>
  </div>

  <h2>Awards &amp; Honors</h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Featured in IEEE Signal Processing Society Newsletter</span><span class="cv-date">2025.02</span></div>
        <div class="cv-role"><span class="cv-title">Member Highlight profile of Dr. Chanwoo Kim</span> <a class="art" href="https://signalprocessingsociety.org/newsletter/2025/02/member-highlight-dr-chanwoo-kim">Article</a></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Featured in IEEE Spectrum</span><span class="cv-date">2024.03</span></div>
        <div class="cv-role"><span class="cv-title">Profile article on Dr. Chanwoo Kim&rsquo;s engineering career</span> <a class="art" href="https://spectrum.ieee.org/chanwoo-kim-profile">Article</a></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/samsung.svg" alt="Samsung"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Samsung Electronics</span><span class="cv-date">2021.12</span></div>
        <div class="cv-role">Youngest Executive Vice President (EVP) among the 68 newly promoted EVPs in 2021, for contributions to on-device end-to-end speech recognition<br><span class="cv-ko">2021년 삼성전자 신임 부사장 68명 중 최연소 부사장 승진</span></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">2019 IEEE Signal Processing Society Best Paper Award</span><span class="cv-date">2019</span></div>
        <div class="cv-role"><span class="first-au">1st author</span> &ndash; Chanwoo Kim and Richard M. Stern, <em>&ldquo;Power-Normalized Cepstral Coefficients (PNCC) for Robust Speech Recognition,&rdquo;</em> IEEE/ACM Transactions on Audio, Speech, and Language Processing, vol. 24, no. 7, July 2016.</div>
        <div class="cv-note">Honors the author(s) of a paper of exceptional merit, selected from papers published in the IEEE Signal Processing Society&rsquo;s transactions during the preceding six years. <a class="art" href="https://signalprocessingsociety.org/community-involvement/awards-submit-award-nomination">Award Description</a> <a class="art" href="https://signalprocessingsociety.org/sites/default/files/uploads/community_involvement/awards/Best_Paper.pdf">Recipients</a></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/samsung.svg" alt="Samsung"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">17th Samsung Humantech Thesis Prize, Bronze Prize</span><span class="cv-date">2011.02</span></div>
        <div class="cv-role"><span class="first-au">1st author</span> &ndash; <em>&ldquo;Power-Normalized Cepstral Coefficients for Robust Speech Recognition&rdquo;</em></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/samsung.svg" alt="Samsung"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">16th Samsung Humantech Thesis Prize, Honour Prize</span><span class="cv-date">2010.02</span></div>
        <div class="cv-role"><span class="first-au">1st author</span> &ndash; <em>&ldquo;Small Power Boosting and Spectral Subtraction for Robust Speech Recognition&rdquo;</em></div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/gov-korea.svg" alt="Government of the Republic of Korea"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Korea Institute of Energy Evaluation and Planning</span><span class="cv-date">2005.07</span></div>
        <div class="cv-role">Scholarship for studying abroad (2005&ndash;2006)</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/cmu.svg" alt="Carnegie Mellon University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Carnegie Mellon University</span><span class="cv-date">2005.01</span></div>
        <div class="cv-role">Research fellowship for Ph.D. study (2005&ndash;2010)</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/snu.svg" alt="Seoul National University"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">Seoul National University</span><span class="cv-date">1998.02</span></div>
        <div class="cv-role">Graduated <em>cum laude</em></div>
      </div>
    </div>
  </div>

  <h2>Professional Activities</h2>
  <div class="cv-list">
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/isca.png" alt="ISCA"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">INTERSPEECH 2026</span><span class="cv-date">2026.09</span></div>
        <div class="cv-role">Area Chair and Session Chair</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">IEEE ASRU 2025</span><span class="cv-date">2025.12</span></div>
        <div class="cv-role">General Chair, IEEE Automatic Speech Recognition and Understanding Workshop</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/ieee.svg" alt="IEEE"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">IEEE ICASSP 2024</span><span class="cv-date">2024.04</span></div>
        <div class="cv-role">TPC Vice Chair, IEEE International Conference on Acoustics, Speech and Signal Processing</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/isca.png" alt="ISCA"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">INTERSPEECH 2022</span><span class="cv-date">2022.09</span></div>
        <div class="cv-role">Industry Liaison Chair</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img class="sq" src="../assets/images/logos/aaai.png" alt="AAAI"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">AAAI 2021</span><span class="cv-date">2021.02</span></div>
        <div class="cv-role">Senior Program Committee</div>
      </div>
    </div>
    <div class="cv-item">
      <div class="cv-logo"><img src="../assets/images/logos/isca.png" alt="ISCA"></div>
      <div class="cv-body">
        <div class="cv-head"><span class="cv-org">INTERSPEECH 2020</span><span class="cv-date">2020.10</span></div>
        <div class="cv-role">Session Chair</div>
      </div>
    </div>
  </div>

  <h2>Courses</h2>
  <div class="semester">2026 Fall</div>
  <ul class="courses">
    <li><b>XAI610</b> Advanced Automatic Speech Recognition</li>
    <li><b>XAI634</b> Edge Neural Network</li>
  </ul>
  <div class="semester">2026 Spring</div>
  <ul class="courses">
    <li><b>XAI509</b> Automatic Speech Recognition</li>
    <li><b>XAI604</b> Automatic Speech Recognition Application And Practice</li>
  </ul>
  <div class="semester">2025 Fall</div>
  <ul class="courses">
    <li><b>XAI610</b> Advanced Automatic Speech Recognition</li>
    <li><b>XAI634</b> Edge Neural Network</li>
  </ul>
  <div class="semester">2025 Spring</div>
  <ul class="courses">
    <li><b>XAI509</b> Automatic Speech Recognition</li>
    <li><b>XAI604</b> Automatic Speech Recognition Application And Practice</li>
  </ul>
  <div class="semester">2024 Fall</div>
  <ul class="courses">
    <li><b>XAI610</b> Advanced Automatic Speech Recognition</li>
    <li><b>XAI634</b> Edge Neural Network</li>
  </ul>
  <div class="semester">2024 Spring</div>
  <ul class="courses">
    <li><b>XAI509</b> Automatic Speech Recognition</li>
    <li><b>XAI604</b> Automatic Speech Recognition Application And Practice</li>
  </ul>
</div>
