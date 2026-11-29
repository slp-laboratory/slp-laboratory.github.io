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

  .pub-item {
    display: flex;
    flex-direction: row;
    align-items: flex-start;
    gap: 28px;
    background: transparent;
  }

  /* ── Thumbnail ── */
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
      margin-left: 2px;
      font-weight: normal;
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
    display: inline-block;
    font-size: 12px;
    font-weight: 700;
    color: #1d4ed8;
    background: #eef4fb;
    border: 1px solid #c7d7ea;
    border-radius: 4px;
    padding: 0 6px;
    white-space: nowrap;
  }
  .full-list ul { margin-top: 4px; }

  /* ── Responsive ── */
  @media (max-width: 640px) {
    .pub-item {
      flex-direction: column;
    }
    .pub-thumb {
      width: 100%;
      flex: none;
    }
  }
</style>


<div class="page-wrapper">

  <!-- ── Highlights / Recent Publications ── -->
  <h1 class="section-title">
    Recent Publications
    <span class="sub-link">
      (<a href="https://scholar.google.com/citations?user=pJoZXxYAAAAJ&hl=en&oi=ao"
      >Refer to this Google Scholar Page for the Full List of Publications</a>)
    </span>
  </h1>

  <div class="pub-legend-container">
    <p class="legend-line">Authors with <u><strong>underlined bold text</strong></u> represent the first authors of the publication.</p>
    <p class="legend-line"><span class="kiise">한국정보과학회 우수학술대회</span> marks KIISE-recognized top-tier conferences (e.g., ICASSP, INTERSPEECH, EMNLP).</p>
    <p class="legend-line">The superscript asterisk (<span class="legend-star">*</span>) indicates the corresponding author.</p>
  </div>

  <div class="pub-list">


    <h2 class="year-head recent">2026</h2>
    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/jbhi_2026_fig_2.png" alt="Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification">
      <div class="pub-info">
        <p class="pub-title">Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification </p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span>, Iksoo Choi, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Journal of Biomedical and Health Informatics (J-BHI), Nov. 2026.
        <span style="color: red;">(JIF Top 6.7 % in the JCR category of "Mathematical & Computational Biology")</span>
        </p>
      </div>
    </div>


    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/higraph.PNG" alt="HiGraph: Explicit Discrepancy Reasoning with Hierarchical Graph Propagation for Joint Pronunciation Assessment">
      <div class="pub-info">
        <p class="pub-title">HiGraph: Explicit Discrepancy Reasoning with Hierarchical Graph Propagation for Joint Pronunciation Assessment</p>
        <p class="pub-authors"><span class="first-author">Hyunku Kang</span>, Eunseo Choi, Ireh Kim and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. Empirical Methods in Natural Language
Processing (EMNLP) (Findings), Oct. 2026. 
        <span class="kiise">한국정보과학회 우수학술대회</span></p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/tooldf.PNG" alt="TOOLDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection">
      <div class="pub-info">
        <p class="pub-title">TOOLDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection</p>
        <p class="pub-authors"><span class="first-author">Taewoo Kim</span>, Younghan Lee, Namin Park and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. Empirical Methods in Natural Language
Processing (EMNLP) (Findings), Oct. 2026. 
        <span class="kiise">한국정보과학회 우수학술대회</span></p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/delta2gamma.PNG" alt="Delta2Gamma: Band-Wise Adaptive Contrastive Learning of EEG Rhythms for Alzheimer's Disease Detection">
      <div class="pub-info">
        <p class="pub-title">Delta2Gamma: Band-Wise Adaptive Contrastive Learning of EEG Rhythms for Alzheimer's Disease Detection</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Biomedical Circuits And Systems (BioCAS), Oct. 2026.</p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/ale.PNG" alt="Adaptive Line Enhancer-Derived ECG Separation and Weighted Reconstruction for Sleep Apnea Detection">
      <div class="pub-info">
        <p class="pub-title">Adaptive Line Enhancer-Derived ECG Separation and Weighted Reconstruction for Sleep Apnea Detection</p>
        <p class="pub-authors"><span class="first-author">Iksoo Choi</span>, Chanwoo Park, <span class="pi-author">Kyung-Joon Park</span><sup>*</sup> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Biomedical Circuits And Systems (BioCAS), Oct. 2026.</p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/taslp_ale.png" alt="End-to-End Sleep Sound Event Detection from Ambient Audio via Adaptive Line Enhancer Confidence Fusion">
      <div class="pub-info">
        <p class="pub-title">End-to-End Sleep Sound Event Detection from Ambient Audio via Adaptive Line Enhancer Confidence Fusion</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Trans. On Audio, Speech and Language Processing (TASLP), Sept. 2026.
        <span style="color: red;">(JIF Top 8.5 % in the JCR category of "Acoustics")</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/pharmaceutics_overview.png" alt="Long-Term Survival Heterogeneity Across PD-L1-Defined Subgroups in Pembrolizumab-Treated Non-Small-Cell Lung Cancer: A Model-Based Analysis">
      <div class="pub-info">
        <p class="pub-title">
Long-Term Survival Heterogeneity Across PD-L1-Defined Subgroups in Pembrolizumab-Treated Non-Small-Cell Lung Cancer: A Model-Based Analysis
</p>
        <p class="pub-authors"><span class="first-author">Heungjo Kim</span>, Sungjae Lee, Hongjae Lee, Ji Won Lim, Tahir Sher, Chanwoo Kim, Junejeong Choi, Sun Min Lim, and <span class="pi-author">Min Jung Chang</span><sup>*</sup></p>
        <p class="pub-venue">  Pharmaceutics,   Sept. 2026.
        <span style="color: red;">(JIF Top 9.4 % in the JCR category of "Pharmacology & Pharmacy")</span>
        </p>
      </div>
    </div>



    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/sleep.PNG" alt="Sleep Sound Event Detection Powered by Learnable Multi-Resolution Adaptive Line Enhancer">
      <div class="pub-info">
        <p class="pub-title">Sleep Sound Event Detection Powered by Learnable Multi-Resolution Adaptive Line Enhancer</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 
        <span style="color: blue;"> (The Long Paper Track)</span>, Sept. 2026
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/siser.PNG" alt="SISER : Speaker Invariant Speech Emotion Recognition with Entropy-Based Adversarial Training">
      <div class="pub-info">
        <p class="pub-title">SISER : Speaker Invariant Speech Emotion
Recognition with Entropy-Based Adversarial Training</p>
        <p class="pub-authors"><span class="first-author">Eunseo Choi</span>, Hyunku Kang, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/tvamsp.PNG" alt="Beyond Short Segments : Expanding Speaker Embeddings with Vector Archives">
      <div class="pub-info">
        <p class="pub-title">Beyond Short Segments : Expanding Speaker Embeddings with Vector Archives</p>
        <p class="pub-authors"><span class="first-author">Hyunku Kang</span>, <span class="first-author">Minkyu Cho</span>, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>


    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/minhee.PNG" alt="From Masking to Merging: Rethinking SpecAugment for Efficient Audio Spectrogram Transformer">
      <div class="pub-info">
        <p class="pub-title">From Masking to Merging: Rethinking SpecAugment for Efficient Audio Spectrogram Transformer</p>
        <p class="pub-authors"><span class="first-author">Minhee Park</span>, Hyowon Ahn, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/lmmse_overview.png" alt="LMMSE: A Clinically Inspired Framework for Cognitive Evaluation of Large Language Models">
      <div class="pub-info">
        <p class="pub-title"> LMMSE: A Clinically Inspired Framework for Cognitive Evaluation of Large Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        Information Sciences, July 2026
        <span style="color: blue;">(JIF Top 18.2% in the JCR category of "Computer Science, Information Systems")</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/sungmook.PNG" alt="Efficient Punctuation Restoration via Weighted Lookahead Scoring Method for Streaming ASR Systems">
      <div class="pub-info">
        <p class="pub-title">Efficient Punctuation Restoration via Weighted Lookahead Scoring Method for Streaming ASR Systems</p>
        <p class="pub-authors"><span class="first-author">Sungmook Woo</span>, Hyunku Kang, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. International Joint Conference on Neural Networks (IJCNN), June, 2026.</p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/doc-llm.PNG" alt="Enhancing Document-Level Machine Translation via filtered synthetic corpora and two-stage LLM adaptation">
      <div class="pub-info">
        <p class="pub-title">Enhancing Document-Level Machine Translation via filtered synthetic corpora and two-stage LLM adaptation</p>
        <p class="pub-authors"><span class="first-author">Ireh Kim</span>, Tesia Sker, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), May, 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>


    <h2 class="year-head recent">2025</h2>
    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/controllable-energy.PNG" alt="Controllable Singing Voice Synthesis using Phoneme-Level Energy Sequence">
      <div class="pub-info">
        <p class="pub-title">Controllable Singing Voice Synthesis using Phoneme-Level Energy Sequence</p>
        <p class="pub-authors"><span class="first-author">Yerin Ryu</span>, Inseop Shin, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Automatic Speech Recognition and Understanding Workshop (ASRU), Dec. 2025.</p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/novelcot.PNG" alt="A Novel Chain-of-Thought Reasoning Approach for Alzheimer’s Disease Detection Using Large Language and Vision-Language Models">
      <div class="pub-info">
        <p class="pub-title">A Novel Chain-of-Thought Reasoning Approach for Alzheimer’s Disease Detection Using Large Language and Vision-Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Trans. Neural Systems and Rehabilitation Engineering (TNSRE), Nov. 2025.
        <span style="color: red;">(JIF Top 1.4 % in the JCR category of "Rehabilitation")</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/resoningbasedcot.PNG" alt="Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models">
      <div class="pub-info">
        <p class="pub-title">Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span>, Anna Seo Gyoung Choi, Sunghye Cho and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 2025.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/wavumamba.PNG" alt="Wave-U-Mamba: An End-To-End Framework For High-Quality And Efficient Speech Super Resolution">
      <div class="pub-info">
        <p class="pub-title">Wave-U-Mamba: An End-To-End Framework For High-Quality And Efficient Speech Super Resolution</p>
        <p class="pub-authors"><span class="first-author">Yongjoon Lee<sup>*</sup></span> and 
            <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2025.
        <span class="kiise">한국정보과학회 우수학술대회</span>
    </p>
      </div>
    </div>


    <h2 class="year-head recent">2024</h2>
    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/melt-tts.PNG" alt="Mels-Tts: Multi-Emotion Multi-Lingual Multi-Speaker Text-To-Speech System Via Disentangled Style Tokens">
      <div class="pub-info">
        <p class="pub-title">Mels-Tts: Multi-Emotion Multi-Lingual Multi-Speaker Text-To-Speech System Via Disentangled Style Tokens</p>
        <p class="pub-authors"><span class="first-author">Heejin Choi</span>, Jae-Sung Bae, Joun Yeop Lee, Seongkyu Mun, Jihwan Lee, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2024.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/latent-filling.PNG" alt="Latent Filling: Latent Space Data Augmentation for Zero-Shot Speech Synthesis">
      <div class="pub-info">
        <p class="pub-title">Latent Filling: Latent Space Data Augmentation for Zero-Shot Speech Synthesis</p>
        <p class="pub-authors"><span class="first-author">Jae-Sung Bae</span>, Joun Yeop Lee, Ji-Hyun Lee, Seongkyu Mun, Taehwa Kang, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2024.
        <span class="kiise">한국정보과학회 우수학술대회</span>
    </p>
      </div>
    </div>


    <h2 class="year-head recent">2023</h2>
    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/tica.PNG" alt="Hierarchical Timbre-Cadence Speaker Encoder for Zero-shot Speech Synthesis">
      <div class="pub-info">
        <p class="pub-title">Hierarchical Timbre-Cadence Speaker Encoder for Zero-shot Speech Synthesis</p>
        <p class="pub-authors"><span class="first-author">Joun Yeop Lee</span>, Jae-Sung Bae, Seongkyu Mun, Jihwan Lee, Ji-Hyun Lee, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 2023.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/ssl-accent.PNG" alt="Self-Supervised Accent Learning for Under-Resourced Accents Using Native Language Data">
      <div class="pub-info">
        <p class="pub-title">Self-Supervised Accent Learning for Under-Resourced Accents Using Native Language Data</p>
        <p class="pub-authors"><span class="first-author">Mehul Kumar</span>, Jiyeon Kim, Dhananjaya Gowda, Abhinav Garg, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2023.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
      </div>
    </div>


    <h2 class="year-head recent">2022</h2>
    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/conformer.PNG" alt="Conformer-Based on-Device Streaming Speech Recognition with KD Compression and Two-Pass Architecture">
      <div class="pub-info">
        <p class="pub-title">Conformer-Based on-Device Streaming Speech Recognition with KD Compression and Two-Pass Architecture</p>
        <p class="pub-authors"><span class="first-author">Jinhwan Park</span>, Sichen Jin, Junmo Park, Sungsoo Kim, Dhairya Sandhyana, Changheon Lee, Myoungji Han, Jungin Lee, Seokyeong Jung, Changwoo Han, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Spoken Language Technology Workshop (SLT), 2022.</p>
      </div>
    </div>

    <div class="pub-item">
      <img class="pub-thumb" src="../assets/images/paper/macro.PNG" alt="Macro-Block Dropout for Improved Regularization in Training End-to-End Speech Recognition Models">
      <div class="pub-info">
        <p class="pub-title">Macro-Block Dropout for Improved Regularization in Training End-to-End Speech Recognition Models</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, Sathish Indurti, Jinhwan Park, and Wonyong Sung</p>
        <p class="pub-venue">Proc. IEEE Spoken Language Technology Workshop (SLT), 2022.</p>
      </div>
    </div>

  </div><!-- /.pub-list -->

  <!-- ── Full list of publications & patents (synced from CV: cv_chanwcom.tex + common_bib_file.bib) ── -->
  <div class="section-block">
    <h1 id="full-publication-list">Full Publication List</h1>
    <p>Click a category to expand. <span class="pi-author">C. Kim</span> = Prof. Chanwoo Kim.
    <span class="kiise">한국정보과학회 우수학술대회</span> = KIISE-recognized top-tier conference.</p>
    <details class="full-list" open>
      <summary>International Journal Papers (12)</summary>
        <h3 class="year-head">2026</h3>
        <ul>
          <li>C. Park, I. Choi, and <span class="pi-author">C. Kim</span>, &ldquo;Self-supervised Delta2Gamma multi-band EEG representation learning for dementia classification,&rdquo; <em>IEEE Journal of Biomedical and Health Informatics (J-BHI)</em>, Nov. 2026.</li>
          <li>C. Park and <span class="pi-author">C. Kim</span>, &ldquo;End-to-end sleep sound event detection from ambient audio via adaptive line enhancer confidence fusion,&rdquo; <em>IEEE Trans. Audio, Speech, Lang. Process.</em>, Sept. 2026.</li>
          <li>H. Kim, S. Lee, H. Lee, J. W. Lim, T. Sher, <span class="pi-author">C. Kim</span>, J. Choi, S. M. Lim, and M. J. Chang, &ldquo;Long-term survival heterogeneity across PD-L1-defined subgroups in pembrolizumab-treated non-small-cell lung cancer: A model-based analysis,&rdquo; <em>Pharmaceutics</em>, Sept. 2026.</li>
          <li>C. Park and <span class="pi-author">C. Kim</span>, &ldquo;LMMSE: A clinically inspired framework for cognitive evaluation of large language models,&rdquo; <em>Information Sciences</em>, July 2026.</li>
        </ul>
        <h3 class="year-head">2025</h3>
        <ul>
          <li>C. Park and <span class="pi-author">C. Kim</span>, &ldquo;A novel chain-of-thought reasoning approach for Alzheimer&rsquo;s disease detection using large language and vision-language models,&rdquo; <em>IEEE Trans. Neural Systems and Rehabilitation Engineering (TNSRE)</em>, Nov. 2025.</li>
        </ul>
        <h3 class="year-head">2024</h3>
        <ul>
          <li>J. T. J. Tee, K. Zhang, H. S. Yoon, D. N. Gowda, <span class="pi-author">C. Kim</span>, and C. D. Yoo, &ldquo;Physics informed distillation for diffusion models,&rdquo; <em>Transactions on Machine Learning Research</em>, 2024. <a href="https://openreview.net/forum?id=rOvaUsF996">[link]</a></li>
        </ul>
        <h3 class="year-head">2017</h3>
        <ul>
          <li>T. Sainath, R. J. Weiss, K. W. Wilson, B. Li, A. Narayanan, E. Variani, M. Bacchiani, I. Shafran, A. Senior, K. Chin, A. Misra, and <span class="pi-author">C. Kim</span>, &ldquo;Multichannel signal processing with deep neural networks for automatic speech recognition,&rdquo; <em>IEEE/ACM Trans. Audio, Speech, Lang. Process.</em>, Feb. 2017.</li>
        </ul>
        <h3 class="year-head">2016</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Power-normalized cepstral coefficients (PNCC) for robust speech recognition,&rdquo; <em>IEEE/ACM Trans. Audio, Speech, Lang. Process.</em>, pp. 1315&ndash;1329, July 2016, <span class="award">(IEEE Signal Processing Society (SPS) Best Paper Award - 2019)</span>.</li>
          <li>B. Cho, H. Kwon, J-W. Cho, <span class="pi-author">C. Kim</span>, R. M. Stern, and H. Park, &ldquo;A Subband-Based Stationary-Component Suppression Method Using Harmonics and Power Ratio for Reverberant Speech Recognition,&rdquo; <em>IEEE Signal Process. Lett.</em>, pp. 780&ndash;784, June 2016.</li>
        </ul>
        <h3 class="year-head">2006</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, K. Seo, and W. Sung, &ldquo;A robust formant extraction algorithm combining spectral peak-picking and roots polishing,&rdquo; <em>Eurasip Journ. on Applied Signal Processing</em>, vol. 2006, pp. Article ID 67960, 16 pages, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, K. Seo, and W. Sung, &ldquo;Efficient media synchronization method for video telephony system,&rdquo; <em>IEICE Trans. Information and Systems</em>, vol. E89-D, no. 6, pp. 1901&ndash;1905, June 2006.</li>
        </ul>
        <h3 class="year-head">2005</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and K. Seo, &ldquo;Robust DTW-based recognition algorithm for hand-held consumer devices,&rdquo; <em>IEEE Trans. Consumer Electronics</em>, vol. 51, no. 2, pp. 699&ndash;709, May 2005.</li>
        </ul>
    </details>
    <details class="full-list">
      <summary>Book Chapter (1)</summary>
        <h3 class="year-head">2017</h3>
        <ul>
          <li>T. Sainath, R. J. Weiss, K. W. Wilson, B. Li, A. Narayanan, E. Variani, M. Bacchiani, I. Shafran, A. Senior, K. Chin, A. Misra, and <span class="pi-author">C. Kim</span>, &ldquo;Raw Multichannel Processing Using Deep Neural Networks,&rdquo; in <em>New Era for Robust Speech Recognition: Exploiting Deep Learning</em>, S. Watanabe, M. Delcroix, F. Metze, and J. R. Hershey, Ed.. Springer, Oct. 2017.</li>
        </ul>
    </details>
    <details class="full-list" open>
      <summary>International Conference Papers (Peer-Reviewed) (78)</summary>
        <h3 class="year-head">2026</h3>
        <ul>
          <li>H. Kang, E. Choi, I. Kim, and <span class="pi-author">C. Kim</span>, &ldquo;HiGraph: Explicit discrepancy reasoning with hierarchical graph propagation for joint pronunciation assessment,&rdquo; in <em>Findings of Empirical Methods in Natural Language Processing (EMNLP)</em>, Oct. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>T. Kim, Y. Lee, N. Park, and <span class="pi-author">C. Kim</span>, &ldquo;TOOLDF: Tool-integrated reasoning for mixed-authenticity audio deepfake detection,&rdquo; in <em>Findings of Empirical Methods in Natural Language Processing (EMNLP)</em>, Oct. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>C. Park and <span class="pi-author">C. Kim</span>, &ldquo;Delta2Gamma: Band-wise adaptive contrastive learning of EEG rhythms for Alzheimer&rsquo;s disease detection,&rdquo; in <em>IEEE Biomedical Circuits and Systems Conf. (BioCAS)</em>, Oct. 2026.</li>
          <li>I. Choi, C. Park, K.-J. Park, and <span class="pi-author">C. Kim</span>, &ldquo;Adaptive line enhancer-derived ECG separation and weighted reconstruction for sleep apnea detection,&rdquo; in <em>IEEE Biomedical Circuits and Systems Conf. (BioCAS)</em>, Oct. 2026.</li>
          <li>C. Park and <span class="pi-author">C. Kim</span>, &ldquo;Sleep sound event detection powered by learnable multi-resolution adaptive line enhancer,&rdquo; in <em>INTERSPEECH (Long Paper Track)</em>, Sept. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>E. Choi, H. Kang, and <span class="pi-author">C. Kim</span>, &ldquo;SISER: Speaker invariant speech emotion recognition with entropy-based adversarial training,&rdquo; in <em>INTERSPEECH</em>, Sept. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>H. Kang, M. Cho, and <span class="pi-author">C. Kim</span>, &ldquo;Beyond short segments: Expanding speaker embeddings with vector archives,&rdquo; in <em>INTERSPEECH</em>, Sept. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>M. Park, H. Ahn, and <span class="pi-author">C. Kim</span>, &ldquo;From masking to merging: Rethinking SpecAugment for efficient audio spectrogram transformer,&rdquo; in <em>INTERSPEECH</em>, Sept. 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Woo, H. Kang, and <span class="pi-author">C. Kim</span>, &ldquo;Efficient punctuation restoration via weighted lookahead scoring method for streaming ASR systems,&rdquo; in <em>Int. Joint Conf. on Neural Networks (IJCNN)</em>, June 2026.</li>
          <li>I. Kim, T. Sker, and <span class="pi-author">C. Kim</span>, &ldquo;Enhancing document-level machine translation via filtered synthetic corpora and two-stage LLM adaptation,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, May 2026. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2025</h3>
        <ul>
          <li>Y. Ryu, I. Shin, and <span class="pi-author">C. Kim</span>, &ldquo;Controllable singing voice synthesis using phoneme-level energy sequence,&rdquo; in <em>IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2025.</li>
          <li>Chanwoo Park and Anna Seo Gyeong Choi and Sunghye Cho and <span class="pi-author">C. Kim</span>, &ldquo;Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models,&rdquo; in <em>Interspeech 2025</em>, 2025, pp. 2185&ndash;2189. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>Y. Lee and <span class="pi-author">C. Kim</span>, &ldquo;Wave-u-mamba: An end-to-end framework for high-quality and efficient speech super resolution,&rdquo; in <em>ICASSP 2025 - 2025 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2025, pp. 1&ndash;5. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2024</h3>
        <ul>
          <li>H. Choi, J.-S. Bae, J. Y. Lee, S. Mun, J. Lee, H.-Y. Cho, and <span class="pi-author">C. Kim</span>, &ldquo;Mels-tts : Multi-emotion multi-lingual multi-speaker text-to-speech system via disentangled style tokens,&rdquo; in <em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 12682&ndash;12686. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>J.-S. Bae, J. Y. Lee, J.-H. Lee, S. Mun, T. Kang, H.-Y. Cho, and <span class="pi-author">C. Kim</span>, &ldquo;Latent filling: Latent space data augmentation for zero-shot speech synthesis,&rdquo; in <em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 11166&ndash;11170. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Garg, J. Kim, S. Khyalia, <span class="pi-author">C. Kim</span>, and D. Gowda, &ldquo;Data driven grapheme-to-phoneme representations for a lexicon-free text-to-speech,&rdquo; in <em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 11091&ndash;11095. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Eom, E. Yoon, H. S. Yoon, <span class="pi-author">C. Kim</span>, M. Hasegawa-Johnson, and C. D. Yoo, &ldquo;Adamer-ctc: Connectionist temporal classification with adaptive maximum entropy regularization for automatic speech recognition,&rdquo; in <em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 12707&ndash;12711. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2023</h3>
        <ul>
          <li>J. Y. Lee, J.-S. Bae, S. Mun, J. Lee, J.-H. Lee, H.-Y. Cho, and <span class="pi-author">C. Kim</span>, &ldquo;Hierarchical timbre-cadence speaker encoder for zero-shot speech synthesis,&rdquo; in <em>Proc. Interspeech 2023</em>, 2023 (accepted). <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>E. Yoon, H. S. Yoon, D. Gowda, S. Eom, D. Kim, J. Harvill, H. Gao, M. Hasegawa-Johnson, <span class="pi-author">C. Kim</span>, and C. D. Yoo, &ldquo;Mitigating the exposure bias in sentence-level grapheme-to-phoneme (g2p) transduction,&rdquo; in <em>Proc. Interspeech 2023</em>, 2023 (accepted). <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>M. Kumar, J. Kim, D. Gowda, A. Garg, and <span class="pi-author">C. Kim</span>, &ldquo;Self-supervised accent learning for under-resourced accents using native language data,&rdquo; in <em>ICASSP 2023 - 2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2023, pp. 1&ndash;5. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Yoon, J. W. Hong, S. Eom, H. S. Yoon, E. Yoon, D. Kim, J. Kim, <span class="pi-author">C. Kim</span>, and C. D. Yoo, &ldquo;Counterfactual two-stage debiasing for video corpus moment retrieval,&rdquo; in <em>ICASSP 2023 - 2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2023, pp. 1&ndash;5. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, S. Indurti, J. Park, and W. Sung, &ldquo;Macro-block dropout for improved regularization in training end-to-end speech recognition models,&rdquo; in <em>2022 IEEE Spoken Language Technology Workshop (SLT)</em>, 2023, pp. 331&ndash;338.</li>
          <li>J. Park, S. Jin, J. Park, S. Kim, D. Sandhyana, C. Lee, M. Han, J. Lee, S. Jung, C. Han, and <span class="pi-author">C. Kim</span>, &ldquo;Conformer-based on-device streaming speech recognition with kd compression and two-pass architecture,&rdquo; in <em>2022 IEEE Spoken Language Technology Workshop (SLT)</em>, 2023, pp. 92&ndash;99.</li>
        </ul>
        <h3 class="year-head">2022</h3>
        <ul>
          <li>M. A. Zaidi, B. Lee, S. Kim, and <span class="pi-author">C. Kim</span>, &ldquo;Cross-Modal Decision Regularization for Simultaneous Speech Translation,&rdquo; in <em>Proc. Interspeech 2022</em>, 2022, pp. 116&ndash;120. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Mun, D. Gowda, J. Lee, C. Han, D. Lee, and <span class="pi-author">C. Kim</span>, &ldquo;Prototypical speaker-interference loss for target voice separation using non-parallel audio samples,&rdquo; in <em>Proc. Interspeech 2022</em>, 2022, pp. 276&ndash;280. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2021</h3>
        <ul>
          <li>J. Kim, M. Kumar, D. Gowda, A. Garg, and <span class="pi-author">C. Kim</span>, &ldquo;Semi-supervised transfer learning for language expansion of end-to-end speech recognition models to low-resource languages,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 984&ndash;988.</li>
          <li>J. Kim, M. Kumar, D. Gowda, A. Garg, and <span class="pi-author">C. Kim</span>, &ldquo;A comparison of streaming models and data augmentation methods for robust speech recognition,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 989&ndash;995.</li>
          <li>D. Gowda, A. Garg, J. Kim, M. Kumar, S. Singh, A. Gupta, A. Kumar, N. Dawalatabad, A. Maghan, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Hitnet: Byte-to-bpe hierarchical transcription network for end-to-end speech recognition,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 395&ndash;402.</li>
          <li>N. Dawalatabad, T. Vatsal, A. Gupta, S. Kim, S. Singh, D. Gowda, and <span class="pi-author">C. Kim</span>, &ldquo;Two-pass end-to-end asr model compression,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 403&ndash;410.</li>
          <li>S. Singh, A. Gupta, A. Maghan, D. Gowda, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Comparative study of different tokenization strategies for streaming end-to-end asr,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 388&ndash;394.</li>
          <li>A. Gupta, A. Jayasimha, A. Maghan, S. Singh, D. Gowda, and <span class="pi-author">C. Kim</span>, &ldquo;Voice to action: Spoken language understanding for memory-constrained systems,&rdquo; in <em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 473&ndash;479.</li>
          <li><span class="pi-author">C. Kim</span>, A. Garg, D. Gowda, S. Mun, and C. Han, &ldquo;Streaming end-to-end speech recognition with jointly trained neural feature enhancement,&rdquo; in <em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 6773&ndash;6777. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Gupta, A. Kumar, D. Gowda, K. Kim, S. Singh, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Neural utterance confidence measure for rnn-transducers and two pass models,&rdquo; in <em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 6398&ndash;6402. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Indurthi, M. A. Zaidi, N. Kumar Lakumarapu, B. Lee, H. Han, S. Ahn, S. Kim, <span class="pi-author">C. Kim</span>, and I. Hwang, &ldquo;Task aware multi-task learning for speech to text tasks,&rdquo; in <em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 7723&ndash;7727. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>J. Park, <span class="pi-author">C. Kim</span>, and W. Sung, &ldquo;Convolution-based attention model with positional encoding for streaming speech recognition on embedded devices,&rdquo; in <em>2021 IEEE Spoken Language Technology Workshop (SLT)</em>, 2021, pp. 30&ndash;37.</li>
        </ul>
        <h3 class="year-head">2020</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, D. Gowda, D. Lee, J. Kim, A. Kumar, S. Kim, A. Garg, and C. Han, &ldquo;A review of on-device fully neural end-to-end automatic speech recognition algorithms,&rdquo; in <em>2020 54th Asilomar Conference on Signals, Systems, and Computers</em>, Nov. 2020.</li>
          <li>A. Garg, G. P. Vadisetti, D. Gowda, S. Jin, A. Jayasimha, Y. Han, J. Kim, J. Park, K. Kim, S. Kim, Y. yoon Lee, K. Min, and <span class="pi-author">C. Kim</span>, &ldquo;Streaming On-Device End-to-End ASR System for Privacy-Sensitive Voice-Typing,&rdquo; in <em>Proc. Interspeech 2020</em>, 2020, pp. 3371&ndash;3375. <a href="http://dx.doi.org/10.21437/Interspeech.2020-3172">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Garg, A. Gupta, D. Gowda, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Hierarchical Multi-Stage Word-to-Grapheme Named Entity Corrector for Automatic Speech Recognition,&rdquo; in <em>Proc. Interspeech 2020</em>, 2020, pp. 1793&ndash;1797. <a href="http://dx.doi.org/10.21437/Interspeech.2020-3174">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Kumar, S. Singh, D. Gowda, A. Garg, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Utterance confidence measure for end-to-end speech recognition with applications to distributed speech recognition scenarios,&rdquo; in <em>INTERSPEECH-2020</em>, Oct. 2020. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>D. Gowda, A. Kumar, K. Kim, H. Yang, A. Garg, S. Singh, J. Kim, M. Kumar, S. Jin, S. Singh, and <span class="pi-author">C. Kim</span>, &ldquo;Utterance Invariant Training for Hybrid Two-Pass End-to-End Speech Recognition,&rdquo; in <em>Proc. Interspeech 2020</em>, 2020, pp. 2827&ndash;2831. <a href="http://dx.doi.org/10.21437/Interspeech.2020-3230">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, K. Kim, and S. Indurthi, &ldquo;Small energy masking for improved neural network training for end-to-end speech recognition,&rdquo; in <em>2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2020, pp. 7684&ndash;7688. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>S. Indurthi, H. Han, N. K. Lakumarapu, B. Lee, I. Chung, S. Kim, and <span class="pi-author">C. Kim</span>, &ldquo;End-end speech-to-text translation with modality agnostic meta-learning,&rdquo; in <em>2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2020, pp. 7904&ndash;7908. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2019</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, M. Kumar, K. Kim, and D. Gowda, &ldquo;Power-law nonlinearity with maximally uniform distribution criterion for improved neural network training in automatic speech recognition,&rdquo; in <em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 988&ndash;995.</li>
          <li><span class="pi-author">C. Kim</span>, S. Kim, K. Kim, M. Kumar, J. Kim, K. Lee, C. Han, A. Garg, E. Kim, M. Shin, S. Singh, L. Heck, and D. Gowda, &ldquo;End-to-end training of a large vocabulary end-to-end speech recognition system,&rdquo; in <em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 562&ndash;569.</li>
          <li>A. Garg, D. Gowda, A. Kumar, K. Kim, M. Kumar, and <span class="pi-author">C. Kim</span>, &ldquo;Improved multi-stage training of online attention-based encoder-decoder models,&rdquo; in <em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 70&ndash;77.</li>
          <li>K. Kim, K. Lee, D. Gowda, J. Park, S. Kim, S. Jin, Y.-Y. Lee, J. Yeo, D. Kim, S. Jung, J. Lee, M. Han, and <span class="pi-author">C. Kim</span>, &ldquo;Attention based on-device streaming speech recognition with large speech corpus,&rdquo; in <em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 956&ndash;963.</li>
          <li><span class="pi-author">C. Kim</span>, M. Shin, A. Garg, and D. Gowda, &ldquo;Improved vocal tract length perturbation for a state-of-the-art end-to-end speech recognition system,&rdquo; in <em>INTERSPEECH-2019</em>, Graz, Austria, Sept. 2019, pp. 739&ndash;743. <a href="http://dx.doi.org/10.21437/Interspeech.2019-3227">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>D. Gowda, A. Garg, K. Kim, M. Kumar, and <span class="pi-author">C. Kim</span>, &ldquo;Multi-task multi-resolution char-to-bpe cross-attention decoder for end-to-end speech recognition,&rdquo; in <em>INTERSPEECH-2019</em>, Graz, Austria, Sept. 2019, pp. 2783&ndash;2787. <a href="http://dx.doi.org/10.21437/Interspeech.2019-3216">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Menon, <span class="pi-author">C. Kim</span>, and R. M. Stern, &ldquo;Robust recognition of reverberant and noisy speech using coherence-based processing,&rdquo; in <em>ICASSP 2019 - 2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2019, pp. 6775&ndash;6779. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2018</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, E. Variani, A. Narayanan, and M. Bacchiani, &ldquo;Efficient implementation of the room simulator for training deep neural network acoustic models,&rdquo; in <em>INTERSPEECH-2018</em>, Sept 2018, pp. 3028&ndash;3032. <a href="http://dx.doi.org/10.21437/Interspeech.2018-2566">[link]</a> <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>X. Zhou, C. Kwan, B. Ayhan, <span class="pi-author">C. Kim</span>, K. Kumar, and R. Stern, &ldquo;A comparative study of spatial speech separation techniques to improve speech recognition,&rdquo; in <em>International Symposium on Neural Networks</em>, June 2018, pp. 494&ndash;502.</li>
          <li><span class="pi-author">C. Kim</span>, T. Sainath, A. Narayanan, A. Misra, R. Nongpiur, and M. Bacchiani, &ldquo;Spectral distortion model for training phase-sensitive deep-neural networks for far-field speech recognition,&rdquo; in <em>2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, April 2018, pp. 5729&ndash;5733. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, A. Menon, M. Bacchiani, and R. Stern, &ldquo;Sound source separation using phase difference and reliable mask selection selection,&rdquo; in <em>2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, April 2018, pp. 5559&ndash;5563. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2017</h3>
        <ul>
          <li>A. Menon, <span class="pi-author">C. Kim</span>, U. Kurokawa, and R. M. Stern, &ldquo;Binaural processing for robust recognition of degraded speech,&rdquo; in <em>2017 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec 2017, pp. 24&ndash;31.</li>
          <li><span class="pi-author">C. Kim</span>, A. Misra, K.K. Chin, T. Hughes, A. Narayanan, T. Sainath, and M. Bacchiani, &ldquo;Generation of simulated utterances in virtual rooms to train deep-neural networks for far-field speech recognition in Google Home,&rdquo; in <em>INTERSPEECH-2017</em>, Aug. 2017, pp. 379&ndash;383. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>B. Li, T. Sainath, A. Narayanan, J. Caroselli, M. Bacchiani, A. Misra, I. Shafran, H. Sak, G. Pundak, K. Chin, K-C Sim, R. Weiss, K. Wilson, E. Variani, <span class="pi-author">C. Kim</span>, O. Siohan, M. Weintraub, E. McDermott, R. Rose, and M. Shannon, &ldquo;Acoustic modeling for Google Home,&rdquo; in <em>INTERSPEECH-2017</em>, Aug. 2017, pp. 399&ndash;403. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>A. Menon, <span class="pi-author">C. Kim</span>, and R. M. Stern, &ldquo;Robust Speech Recognition Based on Binaural Auditory Processing,&rdquo; in <em>INTERSPEECH-2017</em>, Aug. 2017, pp. 3872&ndash;3876. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2015</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and K. Chin, &ldquo;Sound source separation algorithm using phase difference and angle distribution modeling near the target,&rdquo; in <em>INTERSPEECH-2015</em>, Sept. 2015, pp. 751&ndash;755. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2014</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, K. Chin, M. Bacchiani, and R. M. Stern, &ldquo;Robust speech recognition using temporal masking and thresholding algorithm,&rdquo; in <em>INTERSPEECH-2014</em>, Sept. 2014, pp. 2734&ndash;2738. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>H. Park, M. Maciejewski, <span class="pi-author">C. Kim</span>, and R. M. Stern, &ldquo;Robust speech recognition in reverberant environments using subband-based steady-state monaural and binaural suppression,&rdquo; in <em>INTERSPEECH-2014</em>, Sept. 2014, pp. 2715&ndash;2718. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2012</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, C. Khawand, and R. M. Stern, &ldquo;Two-microphone source separation algorithm based on statistical modeling of angle distributions,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2012, pp. 4629&ndash;4632. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Power-normalized cepstral coefficients (PNCC) for robust speech recognition,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2012, pp. 4101&ndash;4104, <span class="award">(17th Samsung Humantech Thesis Bronze Prize)</span>. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2011</h3>
        <ul>
          <li>K. Kumar, <span class="pi-author">C. Kim</span>, and R. M. Stern, &ldquo;Delta-spectral cepstral coefficients for robust speech recognition,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, May 2011, pp. 4784&ndash;4787. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, K. Kumar, and R. M. Stern, &ldquo;Binaural sound source separation motivated by auditory processing,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, May 2011, pp. 5072&ndash;5075. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2010</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Feature extraction for robust speech recognition based on maximizing the sharpness of the power distribution and on power flooring,&rdquo; in <em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2010, pp. 4574&ndash;4577. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Nonlinear enhancement of onset for robust speech recognition,&rdquo; in <em>INTERSPEECH-2010</em>, Sept. 2010, pp. 2058&ndash;2061. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, K. Eom, J. Lee, and R. M. Stern, &ldquo;Automatic selection of thresholds for signal separation algorithms based on interaural delay,&rdquo; in <em>INTERSPEECH-2010</em>, Sept. 2010, pp. 729&ndash;732. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2009</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, K. Kumar and R. M. Stern, &ldquo;Robust speech recognition using small power boosting algorithm,&rdquo; in <em>IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2009, pp. 243&ndash;248, <span class="award">(16th Samsung Humantech Thesis Honour Prize)</span>.</li>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Power function-based power distribution normalization algorithm for robust speech recognition,&rdquo; in <em>IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2009, pp. 188&ndash;193.</li>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Feature extraction for robust speech recognition using a power-law nonlinearity and power-bias subtraction,&rdquo; in <em>INTERSPEECH-2009</em>, Sept. 2009, pp. 28&ndash;31. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, K. Kumar, B. Raj, and R. M. Stern, &ldquo;Signal separation for robust speech recognition based on phase difference information obtained in the frequency domain,&rdquo; in <em>INTERSPEECH-2009</em>, Sept. 2009, pp. 2495&ndash;2498. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2008</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and R. M. Stern, &ldquo;Robust signal-to-noise ratio estimation based on waveform amplitude distribution analysis,&rdquo; in <em>INTERSPEECH-2008</em>, Sept. 2008, pp. 2598&ndash;2601. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li>R. M. Stern, E. Gouvea, <span class="pi-author">C. Kim</span>, K. Kumar, and H.-M. Park, &ldquo;Binaural and multiple-microphone signal processing motivated by auditory perception,&rdquo; in <em>Hands-Free Speech Communication and Microphone Arrays (HSCMA)</em>, May. 2008, pp. 98&ndash;103.</li>
        </ul>
        <h3 class="year-head">2006</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, Y.-H. Chiu, and R. M. Stern, &ldquo;Physiologically-motivated synchrony-based processing for robust automatic speech recognition,&rdquo; in <em>INTERSPEECH-2006</em>, Sept. 2006, pp. 1975&ndash;1978. <span class="kiise">한국정보과학회 우수학술대회</span></li>
          <li><span class="pi-author">C. Kim</span>, K. Seo, W. Sung, and S. Jung, &ldquo;Efficient audio/video synchronization method for video telephony system in consumer cellular phones,&rdquo; in <em>IEEE Int. Conf. on Consumer Electronics</em>, Jan. 2006, pp. 137&ndash;138.</li>
        </ul>
        <h3 class="year-head">2005</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and K. Seo, &ldquo;Robust dtw-based recognition algorithm for hand-held consumer device,&rdquo; in <em>IEEE Int. Conf. on Consumer Electronics</em>, Jan. 2005, pp. 433&ndash;434.</li>
        </ul>
        <h3 class="year-head">2002</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and W. Sung, &ldquo;Implementation of intonational quality assessment system,&rdquo; in <em>INTERSPEECH-2002</em>, Sept. 2002, pp. 1225&ndash;1228. <span class="kiise">한국정보과학회 우수학술대회</span></li>
        </ul>
        <h3 class="year-head">2001</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and W. Sung, &ldquo;Vowel pronunciation accuracy checking system based on phoneme segmentation and formants extraction,&rdquo; in <em>Int. Conf. Speech Processing</em>, Aug. 2001, pp. 447&ndash;452.</li>
        </ul>
    </details>
    <details class="full-list">
      <summary>International Conference Papers (Non-Peer-Reviewed) (1)</summary>
        <h3 class="year-head">2016</h3>
        <ul>
          <li>R. M. Stern, <span class="pi-author">C. Kim</span>, A. R. Moghimi, and A. Menon, &ldquo;Binaural technology and automatic speech recognition,&rdquo; in <em>International Congress on Acoustics, ICA1016-633</em>, Buenos Aires, Argentina, Sept. 2016, pp. 1&ndash;10. <a href="http://www.ica2016.org.ar/ica2016proceedings/ica2016/ICA2016-0633.pdf">[link]</a></li>
        </ul>
    </details>
    <details class="full-list">
      <summary>Domestic Conference Papers (1)</summary>
        <h3 class="year-head">2005</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> S. Park and K. Seo, &ldquo;Efficient audio/video synchronization method for video mobile communication terminals (in korean),&rdquo; in <em>Korea Computer Congress</em>, July 2005, pp. 355&ndash;357.</li>
        </ul>
    </details>
  </div>

  <div class="section-block">
    <h1 id="patents">Patents</h1>
    <details class="full-list">
      <summary>US Patents Issued (23)</summary>
        <h3 class="year-head">2022</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, D. N. Gowda, K. Kim, and K. Lee, &ldquo;System and method for recognizing user's speech,&rdquo; Patent US 11,523,310, Dec. 20, 2022.</li>
          <li><span class="pi-author">C. Kim</span>, D. N. Gowda, A. Garg, and K. Lee, &ldquo;System and method for modifying speech recognition result,&rdquo; Patent US 11,521,619, Dec. 6, 2022.</li>
          <li><span class="pi-author">C. Kim</span>, J. Sichen, K. Lee, D. N. Gowda, and K. Kim, &ldquo;Server that supports speech recognition of device, and operation method of the server,&rdquo; Patent US 11,514,916, Nov. 29, 2022.</li>
          <li>R. Nongpiur, A. Misra, and <span class="pi-author">C. Kim</span>, &ldquo;Auralization for multi-microphone devices,&rdquo; Patent US 11,470,419, Oct. 11, 2022.</li>
          <li><span class="pi-author">C. Kim</span>, R. Nongpiur, and M. Bacchiani, &ldquo;Query endpointing based on lip detection,&rdquo; Patent US 11,308,963, Apr. 19, 2022.</li>
          <li>D. N. Gowda, K. Kim, A. Garg, and <span class="pi-author">C. Kim</span>, &ldquo;Method and device for speech recognition,&rdquo; Patent US 11,302,331, Apr. 12, 2022.</li>
        </ul>
        <h3 class="year-head">2019</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, and T. Sainath, &ldquo;Device-specific multi-channel data compression neural network,&rdquo; Patent US 10,490,198, Nov. 26, 2019.</li>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, V. Peddinti, and M. Bacchiani, &ldquo;Speech recognition using acoustic features in conjunction with distance information,&rdquo; Patent US 10,339,929, July 2, 2019.</li>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, and M. Bacchiani, &ldquo;query endpointing based on lip detection,&rdquo; Patent US 10,332,515, June 25, 2019.</li>
        </ul>
        <h3 class="year-head">2018</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, and A. Narayanan, &ldquo;Sound source estimation using neural networks,&rdquo; Patent US 10,063,965, Aug. 28, 2018.</li>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, and A. Misra, &ldquo;Auralization for multi-microphone devices,&rdquo; Patent US 9,992,570, June 5, 2018.</li>
          <li><span class="pi-author">C. Kim</span>, R. C. Nongpiur, and T. Sainath, &ldquo;Device specific multi-channel data compression,&rdquo; Patent US 9,875,747, Jan. 23, 2018.</li>
        </ul>
        <h3 class="year-head">2016</h3>
        <ul>
          <li>C. Khwand and <span class="pi-author">C. Kim</span>, &ldquo;Target object angle determination using multiple cameras, United States Patents,&rdquo; Patent US 9,269,146, Feb. 23, 2016.</li>
        </ul>
        <h3 class="year-head">2015</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span> and C. Khwand, &ldquo;Multi-microphone Audio Source Separation Based On Combined Statistical Angle Distributions,&rdquo; Patent US 9,131,295, Sept. 8, 2015.</li>
        </ul>
        <h3 class="year-head">2014</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, K. Eom, J. Lee, and R. M. Stern, &ldquo;Signal separation system and method for automatically selecting threshold to separate sound sources,&rdquo; Patent US 8,718,293, May 6, 2014.</li>
        </ul>
        <h3 class="year-head">2011</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Formants extracting method combining spectral peak picking and roots extraction,&rdquo; Patent US 8,000,959, Aug. 16, 2011.</li>
        </ul>
        <h3 class="year-head">2010</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Speech distinction method,&rdquo; Patent US 7,761,294, July 20, 2010.</li>
          <li>K. Seo and <span class="pi-author">C. Kim</span>, &ldquo;Synchronizing video/audio data of mobile communication terminal,&rdquo; Patent US 7,710,943, May 4, 2010.</li>
        </ul>
        <h3 class="year-head">2009</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Method of filtering speech signals to enhance quality of speech and apparatus thereof,&rdquo; Patent US 7,590,524, Sept. 15, 2009.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Baseband modem for speech recognition and mobile communication terminal using the same,&rdquo; Patent US 7,593,853, Sept. 22, 2009.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Mobile device and method for preventing undesired key depression in the same,&rdquo; Patent US 7,602,377, Oct. 13, 2009.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Speech coding apparatus with perceptual weighting and method therefor,&rdquo; Patent US 7,603,271, Oct. 13, 2009.</li>
        </ul>
        <h3 class="year-head">2008</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Telephone number retrieval system and method,&rdquo; Patent US 7,356,356, Apr. 8, 2008.</li>
        </ul>
    </details>
    <details class="full-list">
      <summary>US Patent Applications (7)</summary>
        <h3 class="year-head">2012</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, C. Khawand, and J. Moon, &ldquo;Automatically optimizing capture of images of one or more subjects,&rdquo; Patent Application US 2012/0300092, Nov. 29, 2012. <a href="http://www.lens.org/lens/patent/US_2012_0300092_A1">[link]</a></li>
        </ul>
        <h3 class="year-head">2006</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Voice coding/decoding method and apparatus,&rdquo; Patent Application US 2006/0015330, Jan. 19, 2006. <a href="http://www.lens.org/lens/patent/US_2006_0015330_A1">[link]</a></li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Voice coding apparatus and method using PLP in mobile communications terminal,&rdquo; Patent Application US 2006/0025991, Feb 2, 2006. <a href="http://www.lens.org/lens/patent/US_2006_0025991_A1">[link]</a></li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Mobile terminal having support power pack,&rdquo; Patent Application US 2006/0111155, May 25, 2006. <a href="http://www.lens.org/lens/patent/US_2006_0111155_A1">[link]</a></li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Method for extracting feature vectors for speech recognition,&rdquo; Patent Application US 2006/0129392, June 15, 2006. <a href="http://www.lens.org/lens/patent/US_2006_0129392_A1">[link]</a></li>
        </ul>
        <h3 class="year-head">2005</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Apparatus and method for reducing power consumption in a mobile communication terminal,&rdquo; Patent Application US 2005/0057548, March 17, 2005. <a href="http://www.lens.org/lens/patent/US_2005_0057548_A1">[link]</a></li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Voice recognition method,&rdquo; Patent Application US 2005/0131693, June 16, 2005. <a href="http://www.lens.org/lens/patent/US_2005_0131693_A1">[link]</a></li>
        </ul>
    </details>
    <details class="full-list">
      <summary>Korea Patents Issued (14)</summary>
        <h3 class="year-head">2007</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;A mobile terminal having a support power pack,&rdquo; Patent Korea 10-0677397, Jan. 26, 2007.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Separable mobile terminal,&rdquo; Patent Korea 10-0677347, Jan. 26, 2007.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Voice coding/decoding method, and apparatus for the same,&rdquo; Patent Korea 10-0672355, Jan. 16, 2007.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Mobile phone,&rdquo; Patent Korea 10-0677304, Jan., 2007.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;A multi-party system and method for requires reduced computational amount,&rdquo; Patent Korea 10-0733713, June 23, 2007.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Apparatus for removing noise by using hands-free mike of mobile terminal,&rdquo; Patent Korea 10-0739178, July 6, 2007.</li>
        </ul>
        <h3 class="year-head">2006</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Slide type mobile communication terminal applying subdisplay device,&rdquo; Patent Korea 10-0560919, March 7, 2006.</li>
          <li><span class="pi-author">C. Kim</span> and K. Seo, &ldquo;A method and a apparatus of synchronization videosignal with audio signal for mobile phone,&rdquo; Patent Korea 10-0565333, March, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Guidance method and apparatus for telephone number,&rdquo; Patent Korea 10-0595610, June, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Key pushing prevention method for portable apparatus,&rdquo; Patent Korea 10-0595614, June 23, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;A method and a apparatus of advanced low bit rate linear prediction coding with plp coefficient for mobile phone,&rdquo; Patent Korea 10-0619893, Aug. 28, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Method and apparatus for enhancing quality of speech,&rdquo; Patent Korea 10-0640865, Oct. 25, 2006.</li>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Baseband modem and mobile terminal for voice recognition,&rdquo; Patent Korea 10-0640893, Oct. 25, 2006.</li>
        </ul>
        <h3 class="year-head">2005</h3>
        <ul>
          <li><span class="pi-author">C. Kim</span>, &ldquo;Formant frequency detecting method of voice signal,&rdquo; Patent Korea 10-0511316, Aug. 23, 2005.</li>
        </ul>
    </details>
  </div>
</div><!-- /.page-wrapper -->

  

