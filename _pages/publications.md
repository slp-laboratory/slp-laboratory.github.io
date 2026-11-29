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
  .pub-venue .award { color: #b91c1c; font-weight: 600; font-style: normal; }
  .pub-venue .kiise { font-style: normal; }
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
    padding: 6px 14px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
  }
  .pub-filter button.active { background: #0b2545; color: #fff; border-color: #0b2545; }
  .pub-filter a { margin-left: auto; font-size: 14px; font-weight: 600; color: #1d4ed8; }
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
  .pub-doi {
    font-family: Menlo, Consolas, monospace;
    font-size: 14px;
    font-weight: 600;
    color: #1f2937 !important;
    margin-right: 8px;
    text-decoration: none !important;
  }
  .pub-doi:hover { color: #1d4ed8 !important; text-decoration: underline !important; }
  .rank { font-size: 12px; font-weight: 700; color: #b91c1c; }

  .year-n { font-size: 0.7em; font-weight: 700; color: #5b6472; }
  .year-count {
    font-size: 14px;
    color: #374151;
    margin: 4px 0 6px 17px;
  }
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

  <!-- ── Publications (single list, newest first; older entries synced from CV) ── -->
  <h1 class="section-title">
    Publications
    <span class="sub-link">
      (<a href="https://scholar.google.com/citations?user=pJoZXxYAAAAJ&hl=en&oi=ao">Google Scholar</a>)
    </span>
  </h1>

  <div class="pub-legend-container">
    <p class="legend-line"><span class="pub-no j">J</span> International journal &nbsp;<span class="pub-no b">B</span> Book chapter &nbsp;<span class="pub-no c">C</span> International conference &nbsp;<span class="pub-no dc">DC</span> Domestic conference (numbered from the oldest)</p>
    <p class="legend-line">Authors with <u><strong>underlined bold text</strong></u> represent the first authors of the publication.</p>
    <p class="legend-line"><span class="kiise">한국정보과학회 우수학술대회</span> marks KIISE-recognized top-tier conferences (e.g., ICASSP, INTERSPEECH, EMNLP).</p>
    <p class="legend-line">The superscript asterisk (<span class="legend-star">*</span>) indicates the corresponding author.</p>
  </div>

  <div class="pub-filter" role="tablist">
    <button class="active" data-filter="all">All (93)</button>
    <button data-filter="journal">Journals &amp; Book Chapter (13)</button>
    <button data-filter="conf">Conferences (80)</button>
    <a class="bib-all" href="/assets/files/slp_publications.bib" download>Download all (.bib)</a>
    <a href="/patents/">Patents &rarr;</a>
  </div>

  <div class="pub-list">

    <h2 class="year-head recent" data-year="2026">2026 <span class="year-n">(14 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 4, EMNLP(F): 2, BioCAS: 2, J-BHI<span class="rank">(6.7%)</span>: 1, TASLP<span class="rank">(8.5%)</span>: 1, Pharmaceutics<span class="rank">(9.4%)</span>: 1, Information Sciences<span class="rank">(18.2%)</span>: 1, IJCNN: 1, ICASSP: 1</p>

    <div class="pub-item" data-type="journal">
      <img class="pub-thumb" src="../assets/images/paper/jbhi_2026_fig_2.png" alt="Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-12]</span> Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification </p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span>, Iksoo Choi, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Journal of Biomedical and Health Informatics (J-BHI), Nov. 2026.
        <span style="color: red;">(JIF Top 6.7 % in the JCR category of "Mathematical & Computational Biology")</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/jbhi.2026.3756002">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/jbhi.2026.3756002">DOI: 10.1109/jbhi.2026.3756002</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{park2026self,
  title     = {Self-Supervised Delta2Gamma Multi-Band EEG Representation Learning for Dementia Classification},
  author    = {Park, Chanwoo and Choi, Iksoo and Kim, Chanwoo},
  journal   = {IEEE Journal of Biomedical and Health Informatics},
  pages     = {1--13},
  year      = {2026},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/jbhi.2026.3756002},
  url       = {https://doi.org/10.1109/jbhi.2026.3756002}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/higraph.PNG" alt="HiGraph: Explicit Discrepancy Reasoning with Hierarchical Graph Propagation for Joint Pronunciation Assessment">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-79]</span> HiGraph: Explicit Discrepancy Reasoning with Hierarchical Graph Propagation for Joint Pronunciation Assessment</p>
        <p class="pub-authors"><span class="first-author">Hyunku Kang</span>, Eunseo Choi, Ireh Kim and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. Empirical Methods in Natural Language
Processing (EMNLP) (Findings), Oct. 2026. 
        <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.18653/2026.findings-emnlp.1060">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.18653/2026.findings-emnlp.1060">DOI: 10.18653/2026.findings-emnlp.1060</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kang2026higraph,
  title     = {HiGraph: Explicit Discrepancy Reasoning with Hierarchical Graph Propagation for Joint Pronunciation Assessment},
  author    = {Kang, Hyunku and Choi, Eunseo and Kim, Ireh and Kim, Chanwoo},
  booktitle = {Findings of the Association for Computational Linguistics: EMNLP 2026},
  pages     = {22441--22455},
  year      = {2026},
  publisher = {Association for Computational Linguistics},
  doi       = {10.18653/2026.findings-emnlp.1060},
  url       = {https://doi.org/10.18653/2026.findings-emnlp.1060}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/tooldf.PNG" alt="TOOLDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-78]</span> TOOLDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection</p>
        <p class="pub-authors"><span class="first-author">Taewoo Kim</span>, Younghan Lee, Namin Park and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. Empirical Methods in Natural Language
Processing (EMNLP) (Findings), Oct. 2026. 
        <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.18653/2026.findings-emnlp.842">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.18653/2026.findings-emnlp.842">DOI: 10.18653/2026.findings-emnlp.842</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2026tooldf,
  title     = {ToolDF: Tool-Integrated Reasoning for Mixed-Authenticity Audio Deepfake Detection},
  author    = {Kim, Taewoo and Lee, Young Han and Park, Nam IN and Kim, Chanwoo},
  booktitle = {Findings of the Association for Computational Linguistics: EMNLP 2026},
  pages     = {17814--17826},
  year      = {2026},
  publisher = {Association for Computational Linguistics},
  doi       = {10.18653/2026.findings-emnlp.842},
  url       = {https://doi.org/10.18653/2026.findings-emnlp.842}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/delta2gamma.PNG" alt="Delta2Gamma: Band-Wise Adaptive Contrastive Learning of EEG Rhythms for Alzheimer's Disease Detection">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-77]</span> Delta2Gamma: Band-Wise Adaptive Contrastive Learning of EEG Rhythms for Alzheimer's Disease Detection</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Biomedical Circuits And Systems (BioCAS), Oct. 2026.</p>
        <p class="pub-links"><button class="pub-bib-btn" type="button">BibTeX</button> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2026delta2gamma,
  title     = {Delta2Gamma: Band-Wise Adaptive Contrastive Learning of EEG Rhythms for Alzheimer's Disease Detection},
  author    = {Chanwoo Park and Chanwoo Kim},
  booktitle = {IEEE Biomedical Circuits And Systems (BioCAS)},
  year      = {2026}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/ale.PNG" alt="Adaptive Line Enhancer-Derived ECG Separation and Weighted Reconstruction for Sleep Apnea Detection">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-76]</span> Adaptive Line Enhancer-Derived ECG Separation and Weighted Reconstruction for Sleep Apnea Detection</p>
        <p class="pub-authors"><span class="first-author">Iksoo Choi</span>, Chanwoo Park, <span class="pi-author">Kyung-Joon Park</span><sup>*</sup> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Biomedical Circuits And Systems (BioCAS), Oct. 2026.</p>
        <p class="pub-links"><button class="pub-bib-btn" type="button">BibTeX</button> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{choi2026adaptive,
  title     = {Adaptive Line Enhancer-Derived ECG Separation and Weighted Reconstruction for Sleep Apnea Detection},
  author    = {Iksoo Choi and Chanwoo Park and Kyung-Joon Park and Chanwoo Kim},
  booktitle = {IEEE Biomedical Circuits And Systems (BioCAS)},
  year      = {2026}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <img class="pub-thumb" src="../assets/images/paper/taslp_ale.png" alt="End-to-End Sleep Sound Event Detection from Ambient Audio via Adaptive Line Enhancer Confidence Fusion">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-11]</span> End-to-End Sleep Sound Event Detection from Ambient Audio via Adaptive Line Enhancer Confidence Fusion</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Trans. On Audio, Speech and Language Processing (TASLP), Sept. 2026.
        <span style="color: red;">(JIF Top 8.5 % in the JCR category of "Acoustics")</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/taslpro.2026.3739137">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/taslpro.2026.3739137">DOI: 10.1109/taslpro.2026.3739137</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{park2026end,
  title     = {End-to-End Sleep Sound Event Detection From Ambient Audio via Adaptive Line Enhancer Confidence Fusion},
  author    = {Park, Chanwoo and Kim, Chanwoo},
  journal   = {IEEE Transactions on Audio, Speech and Language Processing},
  volume    = {34},
  pages     = {5084--5099},
  year      = {2026},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/taslpro.2026.3739137},
  url       = {https://doi.org/10.1109/taslpro.2026.3739137}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <img class="pub-thumb" src="../assets/images/paper/pharmaceutics_overview.png" alt="Long-Term Survival Heterogeneity Across PD-L1-Defined Subgroups in Pembrolizumab-Treated Non-Small-Cell Lung Cancer: A Model-Based Analysis">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-10]</span> 
Long-Term Survival Heterogeneity Across PD-L1-Defined Subgroups in Pembrolizumab-Treated Non-Small-Cell Lung Cancer: A Model-Based Analysis
</p>
        <p class="pub-authors"><span class="first-author">Heungjo Kim</span>, Sungjae Lee, Hongjae Lee, Ji Won Lim, Tahir Sher, <span class="pi-author">Chanwoo Kim</span>, Junejeong Choi, Sun Min Lim, and <strong style="color: #111;">Min Jung Chang</strong><sup>*</sup></p>
        <p class="pub-venue">  Pharmaceutics,   Sept. 2026.
        <span style="color: red;">(JIF Top 9.4 % in the JCR category of "Pharmacology & Pharmacy")</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.3390/pharmaceutics18091177">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.3390/pharmaceutics18091177">DOI: 10.3390/pharmaceutics18091177</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2026long,
  title     = {Long-Term Survival Heterogeneity Across PD-L1-Defined Subgroups in Pembrolizumab-Treated Non-Small-Cell Lung Cancer: A Model-Based Analysis},
  author    = {Kim, Heungjo and Lee, Sungjae and Lee, Hongjae and Lim, Ji Woo and Sher, Tahir and Kim, Chanwoo and Choi, Junjeong and Lim, Sun Min and Chang, Min Jung},
  journal   = {Pharmaceutics},
  volume    = {18},
  number    = {9},
  pages     = {1177},
  year      = {2026},
  month     = {Sept},
  publisher = {MDPI AG},
  doi       = {10.3390/pharmaceutics18091177},
  url       = {https://doi.org/10.3390/pharmaceutics18091177}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/sleep.PNG" alt="Sleep Sound Event Detection Powered by Learnable Multi-Resolution Adaptive Line Enhancer">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-75]</span> Sleep Sound Event Detection Powered by Learnable Multi-Resolution Adaptive Line Enhancer</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 
        <span style="color: blue;"> (The Long Paper Track)</span>, Sept. 2026
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2026-130">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2026-130">DOI: 10.21437/interspeech.2026-130</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2026sleep,
  title     = {Sleep Sound Event Detection Powered by Learnable Multi-Resolution Adaptive Line Enhancer},
  author    = {Park, Chanwoo and Kim, Chanwoo},
  booktitle = {Interspeech 2026},
  pages     = {2780--2789},
  year      = {2026},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2026-130},
  url       = {https://doi.org/10.21437/interspeech.2026-130}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/siser.PNG" alt="SISER : Speaker Invariant Speech Emotion Recognition with Entropy-Based Adversarial Training">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-74]</span> SISER : Speaker Invariant Speech Emotion
Recognition with Entropy-Based Adversarial Training</p>
        <p class="pub-authors"><span class="first-author">Eunseo Choi</span>, Hyunku Kang, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2026-2186">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2026-2186">DOI: 10.21437/interspeech.2026-2186</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{choi2026siser,
  title     = {SISER: Speaker-Invariant Speech Emotion Recognition with Entropy-Based Adversarial Training},
  author    = {Choi, Eunseo and Kang, Hyunku and Kim, Chanwoo},
  booktitle = {Interspeech 2026},
  pages     = {7479--7484},
  year      = {2026},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2026-2186},
  url       = {https://doi.org/10.21437/interspeech.2026-2186}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/tvamsp.PNG" alt="Beyond Short Segments : Expanding Speaker Embeddings with Vector Archives">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-73]</span> Beyond Short Segments : Expanding Speaker Embeddings with Vector Archives</p>
        <p class="pub-authors"><span class="first-author">Hyunku Kang</span>, <span class="first-author">Minkyu Cho</span>, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2026-3192">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2026-3192">DOI: 10.21437/interspeech.2026-3192</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kang2026beyond,
  title     = {Beyond Short Segments : Expanding Speaker Embeddings with Vector Archives},
  author    = {Kang, Hyunku and Cho, Minkyu and Kim, Chanwoo},
  booktitle = {Interspeech 2026},
  pages     = {387--392},
  year      = {2026},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2026-3192},
  url       = {https://doi.org/10.21437/interspeech.2026-3192}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/minhee.PNG" alt="From Masking to Merging: Rethinking SpecAugment for Efficient Audio Spectrogram Transformer">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-72]</span> From Masking to Merging: Rethinking SpecAugment for Efficient Audio Spectrogram Transformer</p>
        <p class="pub-authors"><span class="first-author">Minhee Park</span>, Hyowon Ahn, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, Sept. 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2026-3273">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2026-3273">DOI: 10.21437/interspeech.2026-3273</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2026from,
  title     = {From Masking to Merging: Rethinking SpecAugment for Efficient Audio Spectrogram Transformer},
  author    = {Park, Minhee and Ahn, Hyowon and Kim, Chanwoo},
  booktitle = {Interspeech 2026},
  pages     = {2625--2629},
  year      = {2026},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2026-3273},
  url       = {https://doi.org/10.21437/interspeech.2026-3273}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <img class="pub-thumb" src="../assets/images/paper/lmmse_overview.png" alt="LMMSE: A Clinically Inspired Framework for Cognitive Evaluation of Large Language Models">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-9]</span>  LMMSE: A Clinically Inspired Framework for Cognitive Evaluation of Large Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        Information Sciences, July 2026
        <span style="color: blue;">(JIF Top 18.2% in the JCR category of "Computer Science, Information Systems")</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1016/j.ins.2026.123956">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1016/j.ins.2026.123956">DOI: 10.1016/j.ins.2026.123956</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{park2027lmmse,
  title     = {LMMSE: A clinically inspired framework for cognitive evaluation of large language models},
  author    = {Park, Chanwoo and Kim, Chanwoo},
  journal   = {Information Sciences},
  volume    = {758},
  pages     = {123956},
  year      = {2027},
  month     = {Jan},
  publisher = {Elsevier BV},
  doi       = {10.1016/j.ins.2026.123956},
  url       = {https://doi.org/10.1016/j.ins.2026.123956}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/sungmook.PNG" alt="Efficient Punctuation Restoration via Weighted Lookahead Scoring Method for Streaming ASR Systems">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-71]</span> Efficient Punctuation Restoration via Weighted Lookahead Scoring Method for Streaming ASR Systems</p>
        <p class="pub-authors"><span class="first-author">Sungmook Woo</span>, Hyunku Kang, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. International Joint Conference on Neural Networks (IJCNN), June, 2026.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/ijcnn69854.2026.11729481">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/ijcnn69854.2026.11729481">DOI: 10.1109/ijcnn69854.2026.11729481</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{woo2026efficient,
  title     = {Efficient Punctuation Restoration via Weighted Lookahead Scoring Method for Streaming ASR Systems},
  author    = {Woo, Sungmook and Kang, Hyunku and Kim, Chanwoo},
  booktitle = {2026 International Joint Conference on Neural Networks (IJCNN)},
  pages     = {1--6},
  year      = {2026},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/ijcnn69854.2026.11729481},
  url       = {https://doi.org/10.1109/ijcnn69854.2026.11729481}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/doc-llm.PNG" alt="Enhancing Document-Level Machine Translation via filtered synthetic corpora and two-stage LLM adaptation">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-70]</span> Enhancing Document-Level Machine Translation via filtered synthetic corpora and two-stage LLM adaptation</p>
        <p class="pub-authors"><span class="first-author">Ireh Kim</span>, Tesia Sker, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), May, 2026.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp55912.2026.11461046">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp55912.2026.11461046">DOI: 10.1109/icassp55912.2026.11461046</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2026enhancing,
  title     = {Enhancing Document-Level Machine Translation via Filtered Synthetic Corpora and Two-Stage LLM Adaptation},
  author    = {Kim, Ireh and Sker, Tesia and Kim, Chanwoo},
  booktitle = {ICASSP 2026 - 2026 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {18582--18586},
  year      = {2026},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp55912.2026.11461046},
  url       = {https://doi.org/10.1109/icassp55912.2026.11461046}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2025">2025 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">ASRU: 1, TNSRE<span class="rank">(1.4%)</span>: 1, INTERSPEECH: 1, ICASSP: 1</p>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/controllable-energy.PNG" alt="Controllable Singing Voice Synthesis using Phoneme-Level Energy Sequence">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-69]</span> Controllable Singing Voice Synthesis using Phoneme-Level Energy Sequence</p>
        <p class="pub-authors"><span class="first-author">Yerin Ryu</span>, Inseop Shin, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Automatic Speech Recognition and Understanding Workshop (ASRU), Dec. 2025.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru65441.2025.11434790">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru65441.2025.11434790">DOI: 10.1109/asru65441.2025.11434790</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{ryu2025controllable,
  title     = {Controllable Singing Voice Synthesis using Phoneme-Level Energy Sequence},
  author    = {Ryu, Yerin and Shin, Inseop and Kim, Chanwoo},
  booktitle = {2025 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {1--7},
  year      = {2025},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru65441.2025.11434790},
  url       = {https://doi.org/10.1109/asru65441.2025.11434790}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <img class="pub-thumb" src="../assets/images/paper/novelcot.PNG" alt="A Novel Chain-of-Thought Reasoning Approach for Alzheimer’s Disease Detection Using Large Language and Vision-Language Models">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-8]</span> A Novel Chain-of-Thought Reasoning Approach for Alzheimer’s Disease Detection Using Large Language and Vision-Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span> and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">
        IEEE Trans. Neural Systems and Rehabilitation Engineering (TNSRE), Nov. 2025.
        <span style="color: red;">(JIF Top 1.4 % in the JCR category of "Rehabilitation")</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/tnsre.2025.3624762">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/tnsre.2025.3624762">DOI: 10.1109/tnsre.2025.3624762</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{park2025novel,
  title     = {A Novel Chain-of-Thought Reasoning Approach for Alzheimer’s Disease Detection Using Large Language and Vision-Language Models},
  author    = {Park, Chanwoo and Kim, Chanwoo},
  journal   = {IEEE Transactions on Neural Systems and Rehabilitation Engineering},
  volume    = {33},
  pages     = {4386--4395},
  year      = {2025},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/tnsre.2025.3624762},
  url       = {https://doi.org/10.1109/tnsre.2025.3624762}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/resoningbasedcot.PNG" alt="Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-68]</span> Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models</p>
        <p class="pub-authors"><span class="first-author">Chanwoo Park</span>, Anna Seo Gyoung Choi, Sunghye Cho and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 2025.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2025-1226">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2025-1226">DOI: 10.21437/interspeech.2025-1226</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2025reasoning,
  title     = {Reasoning-Based Approach with Chain-of-Thought for Alzheimer’s Detection Using Speech and Large Language Models},
  author    = {Park, Chanwoo and Choi, Anna Seo Gyeong and Cho, Sunghye and Kim, Chanwoo},
  booktitle = {Interspeech 2025},
  pages     = {2185--2189},
  year      = {2025},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2025-1226},
  url       = {https://doi.org/10.21437/interspeech.2025-1226}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/wavumamba.PNG" alt="Wave-U-Mamba: An End-To-End Framework For High-Quality And Efficient Speech Super Resolution">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-67]</span> Wave-U-Mamba: An End-To-End Framework For High-Quality And Efficient Speech Super Resolution</p>
        <p class="pub-authors"><span class="first-author">Yongjoon Lee<sup>*</sup></span> and 
            <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2025.
        <span class="kiise">한국정보과학회 우수학술대회</span>
    </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp49660.2025.10890511">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp49660.2025.10890511">DOI: 10.1109/icassp49660.2025.10890511</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{lee2025wave,
  title     = {Wave-U-Mamba: An End-To-End Framework For High-Quality And Efficient Speech Super Resolution},
  author    = {Lee, Yongjoon and Kim, Chanwoo},
  booktitle = {ICASSP 2025 - 2025 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {1--5},
  year      = {2025},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp49660.2025.10890511},
  url       = {https://doi.org/10.1109/icassp49660.2025.10890511}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2024">2024 <span class="year-n">(5 Papers)</span></h2>
    <p class="year-count">ICASSP: 4, TMLR: 1</p>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/melt-tts.PNG" alt="Mels-Tts: Multi-Emotion Multi-Lingual Multi-Speaker Text-To-Speech System Via Disentangled Style Tokens">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-66]</span> Mels-Tts: Multi-Emotion Multi-Lingual Multi-Speaker Text-To-Speech System Via Disentangled Style Tokens</p>
        <p class="pub-authors"><span class="first-author">Heejin Choi</span>, Jae-Sung Bae, Joun Yeop Lee, Seongkyu Mun, Jihwan Lee, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2024.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp48485.2024.10446852">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp48485.2024.10446852">DOI: 10.1109/icassp48485.2024.10446852</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{choi2024mels,
  title     = {Mels-Tts : Multi-Emotion Multi-Lingual Multi-Speaker Text-To-Speech System Via Disentangled Style Tokens},
  author    = {Choi, Heejin and Bae, Jae-Sung and Lee, Joun Yeop and Mun, Seongkyu and Lee, Jihwan and Cho, Hoon-Young and Kim, Chanwoo},
  booktitle = {ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {12682--12686},
  year      = {2024},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp48485.2024.10446852},
  url       = {https://doi.org/10.1109/icassp48485.2024.10446852}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/latent-filling.PNG" alt="Latent Filling: Latent Space Data Augmentation for Zero-Shot Speech Synthesis">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-65]</span> Latent Filling: Latent Space Data Augmentation for Zero-Shot Speech Synthesis</p>
        <p class="pub-authors"><span class="first-author">Jae-Sung Bae</span>, Joun Yeop Lee, Ji-Hyun Lee, Seongkyu Mun, Taehwa Kang, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2024.
        <span class="kiise">한국정보과학회 우수학술대회</span>
    </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp48485.2024.10446098">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp48485.2024.10446098">DOI: 10.1109/icassp48485.2024.10446098</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{bae2024latent,
  title     = {Latent Filling: Latent Space Data Augmentation for Zero-Shot Speech Synthesis},
  author    = {Bae, Jae-Sung and Lee, Joun Yeop and Lee, Ji-Hyun and Mun, Seongkyu and Kang, Taehwa and Cho, Hoon-Young and Kim, Chanwoo},
  booktitle = {ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {11166--11170},
  year      = {2024},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp48485.2024.10446098},
  url       = {https://doi.org/10.1109/icassp48485.2024.10446098}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label">TMLR</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-7]</span> Physics informed distillation for diffusion models</p>
        <p class="pub-authors"><span class="first-author">J. T. J. Tee</span>, K. Zhang, H. S. Yoon, D. N. Gowda, <span class="pi-author">Chanwoo Kim</span>, and C. D. Yoo</p>
        <p class="pub-venue"><em>Transactions on Machine Learning Research</em>, 2024.</p>
        <p class="pub-links"><a class="pub-link" href="https://openreview.net/forum?id=rOvaUsF996">Paper Link</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{tee2024physics,
  title     = {Physics informed distillation for diffusion models},
  author    = {J. T. J. Tee and K. Zhang and H. S. Yoon and D. N. Gowda and Chanwoo Kim and C. D. Yoo},
  journal   = {Transactions on Machine Learning Research},
  year      = {2024},
  url       = {https://openreview.net/forum?id=rOvaUsF996}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-64]</span> Data driven grapheme-to-phoneme representations for a lexicon-free text-to-speech</p>
        <p class="pub-authors"><span class="first-author">A. Garg</span>, J. Kim, S. Khyalia, <span class="pi-author">Chanwoo Kim</span>, and D. Gowda</p>
        <p class="pub-venue"><em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 11091&ndash;11095. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp48485.2024.10446275">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp48485.2024.10446275">DOI: 10.1109/icassp48485.2024.10446275</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{garg2024data,
  title     = {Data Driven Grapheme-to-Phoneme Representations for a Lexicon-Free Text-to-Speech},
  author    = {Garg, Abhinav and Kim, Jiyeon and Khyalia, Sushil and Kim, Chanwoo and Gowda, Dhananjaya},
  booktitle = {ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {11091--11095},
  year      = {2024},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp48485.2024.10446275},
  url       = {https://doi.org/10.1109/icassp48485.2024.10446275}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-63]</span> Adamer-ctc: Connectionist temporal classification with adaptive maximum entropy regularization for automatic speech recognition</p>
        <p class="pub-authors"><span class="first-author">S. Eom</span>, E. Yoon, H. S. Yoon, <span class="pi-author">Chanwoo Kim</span>, M. Hasegawa-Johnson, and C. D. Yoo</p>
        <p class="pub-venue"><em>ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2024, pp. 12707&ndash;12711. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp48485.2024.10446721">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp48485.2024.10446721">DOI: 10.1109/icassp48485.2024.10446721</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{eom2024adamer,
  title     = {AdaMER-CTC: Connectionist Temporal Classification with Adaptive Maximum Entropy Regularization for Automatic Speech Recognition},
  author    = {Eom, SooHwan and Yoon, Eunseop and Yoon, Hee Suk and Kim, Chanwoo and Hasegawa-Johnson, Mark and Yoo, Chang D.},
  booktitle = {ICASSP 2024 - 2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {12707--12711},
  year      = {2024},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp48485.2024.10446721},
  url       = {https://doi.org/10.1109/icassp48485.2024.10446721}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2023">2023 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 2, ICASSP: 2</p>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/tica.PNG" alt="Hierarchical Timbre-Cadence Speaker Encoder for Zero-shot Speech Synthesis">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-62]</span> Hierarchical Timbre-Cadence Speaker Encoder for Zero-shot Speech Synthesis</p>
        <p class="pub-authors"><span class="first-author">Joun Yeop Lee</span>, Jae-Sung Bae, Seongkyu Mun, Jihwan Lee, Ji-Hyun Lee, Hoon-Young Cho, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. INTERSPEECH, 2023.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2023-1128">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2023-1128">DOI: 10.21437/interspeech.2023-1128</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{lee2023hierarchical,
  title     = {Hierarchical Timbre-Cadence Speaker Encoder for Zero-shot Speech Synthesis},
  author    = {Lee, Joun Yeop and Bae, Jae-Sung and Mun, Seongkyu and Lee, Jihwan and Lee, Ji-Hyun and Cho, Hoon-Young and Kim, Chanwoo},
  booktitle = {INTERSPEECH 2023},
  pages     = {4334--4338},
  year      = {2023},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2023-1128},
  url       = {https://doi.org/10.21437/interspeech.2023-1128}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/ssl-accent.PNG" alt="Self-Supervised Accent Learning for Under-Resourced Accents Using Native Language Data">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-61]</span> Self-Supervised Accent Learning for Under-Resourced Accents Using Native Language Data</p>
        <p class="pub-authors"><span class="first-author">Mehul Kumar</span>, Jiyeon Kim, Dhananjaya Gowda, Abhinav Garg, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2023.
        <span class="kiise">한국정보과학회 우수학술대회</span>
        </p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp49357.2023.10096854">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp49357.2023.10096854">DOI: 10.1109/icassp49357.2023.10096854</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kumar2023self,
  title     = {Self-Supervised Accent Learning for Under-Resourced Accents Using Native Language Data},
  author    = {Kumar, Mehul and Kim, Jiyeon and Gowda, Dhananjaya and Garg, Abhinav and Kim, Chanwoo},
  booktitle = {ICASSP 2023 - 2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {1--5},
  year      = {2023},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/icassp49357.2023.10096854},
  url       = {https://doi.org/10.1109/icassp49357.2023.10096854}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-60]</span> Mitigating the exposure bias in sentence-level grapheme-to-phoneme (g2p) transduction</p>
        <p class="pub-authors"><span class="first-author">E. Yoon</span>, H. S. Yoon, D. Gowda, S. Eom, D. Kim, J. Harvill, H. Gao, M. Hasegawa-Johnson, <span class="pi-author">Chanwoo Kim</span>, and C. D. Yoo</p>
        <p class="pub-venue"><em>Proc. Interspeech 2023</em>, 2023 (accepted). <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2023-2336">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2023-2336">DOI: 10.21437/interspeech.2023-2336</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{yoon2023mitigating,
  title     = {Mitigating the Exposure Bias in Sentence-Level Grapheme-to-Phoneme (G2P) Transduction},
  author    = {Yoon, Eunseop and Yoon, Hee Suk and Gowda, Dhananjaya and Eom, SooHwan and Kim, Daehyeok and Harvill, John and Gao, Heting and Hasegawa-Johnson, Mark and Kim, Chanwoo and Yoo, Chang D.},
  booktitle = {INTERSPEECH 2023},
  pages     = {2028--2032},
  year      = {2023},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2023-2336},
  url       = {https://doi.org/10.21437/interspeech.2023-2336}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-59]</span> Counterfactual two-stage debiasing for video corpus moment retrieval</p>
        <p class="pub-authors"><span class="first-author">S. Yoon</span>, J. W. Hong, S. Eom, H. S. Yoon, E. Yoon, D. Kim, J. Kim, <span class="pi-author">Chanwoo Kim</span>, and C. D. Yoo</p>
        <p class="pub-venue"><em>ICASSP 2023 - 2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2023, pp. 1&ndash;5. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp49357.2023.10095182">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp49357.2023.10095182">DOI: 10.1109/icassp49357.2023.10095182</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{yoon2023counterfactual,
  title     = {Counterfactual Two-Stage Debiasing For Video Corpus Moment Retrieval},
  author    = {Yoon, Sunjae and Hong, Ji Woo and Eom, Soohwan and Yoon, Hee Suk and Yoon, Eunseop and Kim, Daehyeok and Kim, Junyeong and Kim, Chanwoo and Yoo, Chang D.},
  booktitle = {ICASSP 2023 - 2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {1--5},
  year      = {2023},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/icassp49357.2023.10095182},
  url       = {https://doi.org/10.1109/icassp49357.2023.10095182}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2022">2022 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">SLT: 2, INTERSPEECH: 2</p>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/conformer.PNG" alt="Conformer-Based on-Device Streaming Speech Recognition with KD Compression and Two-Pass Architecture">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-58]</span> Conformer-Based on-Device Streaming Speech Recognition with KD Compression and Two-Pass Architecture</p>
        <p class="pub-authors"><span class="first-author">Jinhwan Park</span>, Sichen Jin, Junmo Park, Sungsoo Kim, Dhairya Sandhyana, Changheon Lee, Myoungji Han, Jungin Lee, Seokyeong Jung, Changwoo Han, and <span class="pi-author">Chanwoo Kim</span><sup>*</sup></p>
        <p class="pub-venue">Proc. IEEE Spoken Language Technology Workshop (SLT), 2022.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/slt54892.2023.10023291">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/slt54892.2023.10023291">DOI: 10.1109/slt54892.2023.10023291</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2023conformer,
  title     = {Conformer-Based on-Device Streaming Speech Recognition with KD Compression and Two-Pass Architecture},
  author    = {Park, Jinhwan and Jin, Sichen and Park, Junmo and Kim, Sungsoo and Sandhyana, Dhairya and Lee, Changheon and Han, Myoungji and Lee, Jungin and Jung, Seokyeong and Han, Changwoo and Kim, Chanwoo},
  booktitle = {2022 IEEE Spoken Language Technology Workshop (SLT)},
  pages     = {92--99},
  year      = {2023},
  month     = {Jan},
  publisher = {IEEE},
  doi       = {10.1109/slt54892.2023.10023291},
  url       = {https://doi.org/10.1109/slt54892.2023.10023291}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <img class="pub-thumb" src="../assets/images/paper/macro.PNG" alt="Macro-Block Dropout for Improved Regularization in Training End-to-End Speech Recognition Models">
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-57]</span> Macro-Block Dropout for Improved Regularization in Training End-to-End Speech Recognition Models</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, Sathish Indurti, Jinhwan Park, and Wonyong Sung</p>
        <p class="pub-venue">Proc. IEEE Spoken Language Technology Workshop (SLT), 2022.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/slt54892.2023.10023451">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/slt54892.2023.10023451">DOI: 10.1109/slt54892.2023.10023451</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2023macro,
  title     = {Macro-Block Dropout for Improved Regularization in Training End-to-End Speech Recognition Models},
  author    = {Kim, Chanwoo and Indurti, Sathish and Park, Jinhwan and Sung, Wonyong},
  booktitle = {2022 IEEE Spoken Language Technology Workshop (SLT)},
  pages     = {331--338},
  year      = {2023},
  month     = {Jan},
  publisher = {IEEE},
  doi       = {10.1109/slt54892.2023.10023451},
  url       = {https://doi.org/10.1109/slt54892.2023.10023451}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-56]</span> Cross-Modal Decision Regularization for Simultaneous Speech Translation</p>
        <p class="pub-authors"><span class="first-author">M. A. Zaidi</span>, B. Lee, S. Kim, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>Proc. Interspeech 2022</em>, 2022, pp. 116&ndash;120. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2022-10617">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2022-10617">DOI: 10.21437/interspeech.2022-10617</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{zaidi2022cross,
  title     = {Cross-Modal Decision Regularization for Simultaneous Speech Translation},
  author    = {Zaidi, Mohd Abbas and Lee, Beomseok and Kim, Sangha and Kim, Chanwoo},
  booktitle = {Interspeech 2022},
  pages     = {116--120},
  year      = {2022},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2022-10617},
  url       = {https://doi.org/10.21437/interspeech.2022-10617}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-55]</span> Prototypical speaker-interference loss for target voice separation using non-parallel audio samples</p>
        <p class="pub-authors"><span class="first-author">S. Mun</span>, D. Gowda, J. Lee, C. Han, D. Lee, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>Proc. Interspeech 2022</em>, 2022, pp. 276&ndash;280. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2022-11236">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2022-11236">DOI: 10.21437/interspeech.2022-11236</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{mun2022prototypical,
  title     = {Prototypical speaker-interference loss for target voice separation using non-parallel audio samples},
  author    = {Mun, Seongkyu and Gowda, Dhananjaya and Lee, Jihwan and Han, Changwoo and Lee, Dokyun and Kim, Chanwoo},
  booktitle = {Interspeech 2022},
  pages     = {276--280},
  year      = {2022},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2022-11236},
  url       = {https://doi.org/10.21437/interspeech.2022-11236}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2021">2021 <span class="year-n">(10 Papers)</span></h2>
    <p class="year-count">ASRU: 6, ICASSP: 3, SLT: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-54]</span> Semi-supervised transfer learning for language expansion of end-to-end speech recognition models to low-resource languages</p>
        <p class="pub-authors"><span class="first-author">J. Kim</span>, M. Kumar, D. Gowda, A. Garg, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 984&ndash;988.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9688019">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9688019">DOI: 10.1109/asru51503.2021.9688019</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2021semi,
  title     = {Semi-Supervised Transfer Learning for Language Expansion of End-to-End Speech Recognition Models to Low-Resource Languages},
  author    = {Kim, Jiyeon and Kumar, Mehul and Gowda, Dhananjaya and Garg, Abhinav and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {984--988},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9688019},
  url       = {https://doi.org/10.1109/asru51503.2021.9688019}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-53]</span> A comparison of streaming models and data augmentation methods for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author">J. Kim</span>, M. Kumar, D. Gowda, A. Garg, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 989&ndash;995.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9688002">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9688002">DOI: 10.1109/asru51503.2021.9688002</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2021comparison,
  title     = {A Comparison of Streaming Models and Data Augmentation Methods for Robust Speech Recognition},
  author    = {Kim, Jiyeon and Kumar, Mehul and Gowda, Dhananjaya and Garg, Abhinav and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {989--995},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9688002},
  url       = {https://doi.org/10.1109/asru51503.2021.9688002}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-52]</span> Hitnet: Byte-to-bpe hierarchical transcription network for end-to-end speech recognition</p>
        <p class="pub-authors"><span class="first-author">D. Gowda</span>, A. Garg, J. Kim, M. Kumar, S. Singh, A. Gupta, A. Kumar, N. Dawalatabad, A. Maghan, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 395&ndash;402.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9687943">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9687943">DOI: 10.1109/asru51503.2021.9687943</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{gowda2021hitnet,
  title     = {HiTNet: Byte-to-BPE Hierarchical Transcription Network for End-to-End Speech Recognition},
  author    = {Gowda, Dhananjaya and Garg, Abhinav and Kim, Jiyeon and Kumar, Mehul and Singh, Sachin and Gupta, Ashutosh and Kumar, Ankur and Dawalatabad, Nauman and Maghan, Aman and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {395--402},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9687943},
  url       = {https://doi.org/10.1109/asru51503.2021.9687943}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-51]</span> Two-pass end-to-end asr model compression</p>
        <p class="pub-authors"><span class="first-author">N. Dawalatabad</span>, T. Vatsal, A. Gupta, S. Kim, S. Singh, D. Gowda, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 403&ndash;410.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9688121">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9688121">DOI: 10.1109/asru51503.2021.9688121</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{dawalatabad2021two,
  title     = {Two-Pass End-to-End ASR Model Compression},
  author    = {Dawalatabad, Nauman and Vatsal, Tushar and Gupta, Ashutosh and Kim, Sungsoo and Singh, Shatrughan and Gowda, Dhananjaya and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {403--410},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9688121},
  url       = {https://doi.org/10.1109/asru51503.2021.9688121}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-50]</span> Comparative study of different tokenization strategies for streaming end-to-end asr</p>
        <p class="pub-authors"><span class="first-author">S. Singh</span>, A. Gupta, A. Maghan, D. Gowda, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 388&ndash;394.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9687921">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9687921">DOI: 10.1109/asru51503.2021.9687921</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{singh2021comparative,
  title     = {Comparative Study of Different Tokenization Strategies for Streaming End-to-End ASR},
  author    = {Singh, Sachin and Gupta, Ashutosh and Maghan, Aman and Gowda, Dhananjaya and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {388--394},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9687921},
  url       = {https://doi.org/10.1109/asru51503.2021.9687921}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-49]</span> Voice to action: Spoken language understanding for memory-constrained systems</p>
        <p class="pub-authors"><span class="first-author">A. Gupta</span>, A. Jayasimha, A. Maghan, S. Singh, D. Gowda, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, 2021, pp. 473&ndash;479.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru51503.2021.9688150">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru51503.2021.9688150">DOI: 10.1109/asru51503.2021.9688150</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{gupta2021voice,
  title     = {Voice to Action: Spoken Language Understanding for Memory-Constrained Systems},
  author    = {Gupta, Ashutosh and Jayasimha, Aditya and Maghan, Aman and Singh, Shatrughan and Gowda, Dhananjaya and Kim, Chanwoo},
  booktitle = {2021 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {473--479},
  year      = {2021},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru51503.2021.9688150},
  url       = {https://doi.org/10.1109/asru51503.2021.9688150}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-48]</span> Streaming end-to-end speech recognition with jointly trained neural feature enhancement</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, A. Garg, D. Gowda, S. Mun, and C. Han</p>
        <p class="pub-venue"><em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 6773&ndash;6777. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp39728.2021.9414117">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp39728.2021.9414117">DOI: 10.1109/icassp39728.2021.9414117</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2021streaming,
  title     = {Streaming End-to-End Speech Recognition with Jointly Trained Neural Feature Enhancement},
  author    = {Kim, Chanwoo and Garg, Abhinav and Gowda, Dhananjaya and Mun, Seongkyu and Han, Changwoo},
  booktitle = {ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {6773--6777},
  year      = {2021},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/icassp39728.2021.9414117},
  url       = {https://doi.org/10.1109/icassp39728.2021.9414117}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-47]</span> Neural utterance confidence measure for rnn-transducers and two pass models</p>
        <p class="pub-authors"><span class="first-author">A. Gupta</span>, A. Kumar, D. Gowda, K. Kim, S. Singh, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 6398&ndash;6402. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp39728.2021.9414467">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp39728.2021.9414467">DOI: 10.1109/icassp39728.2021.9414467</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{gupta2021neural,
  title     = {Neural Utterance Confidence Measure for RNN-Transducers and Two Pass Models},
  author    = {Gupta, Ashutosh and Kumar, Ankur and Gowda, Dhananjaya and Kim, Kwangyoun and Singh, Sachin and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {6398--6402},
  year      = {2021},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/icassp39728.2021.9414467},
  url       = {https://doi.org/10.1109/icassp39728.2021.9414467}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-46]</span> Task aware multi-task learning for speech to text tasks</p>
        <p class="pub-authors"><span class="first-author">S. Indurthi</span>, M. A. Zaidi, N. Kumar Lakumarapu, B. Lee, H. Han, S. Ahn, S. Kim, <span class="pi-author">Chanwoo Kim</span>, and I. Hwang</p>
        <p class="pub-venue"><em>ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, 2021, pp. 7723&ndash;7727. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp39728.2021.9414703">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp39728.2021.9414703">DOI: 10.1109/icassp39728.2021.9414703</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{indurthi2021task,
  title     = {Task Aware Multi-Task Learning for Speech to Text Tasks},
  author    = {Indurthi, Sathish and Zaidi, Mohd Abbas and Kumar Lakumarapu, Nikhil and Lee, Beomseok and Han, Hyojung and Ahn, Seokchan and Kim, Sangha and Kim, Chanwoo and Hwang, Inchul},
  booktitle = {ICASSP 2021 - 2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {7723--7727},
  year      = {2021},
  month     = {June},
  publisher = {IEEE},
  doi       = {10.1109/icassp39728.2021.9414703},
  url       = {https://doi.org/10.1109/icassp39728.2021.9414703}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">SLT</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-45]</span> Convolution-based attention model with positional encoding for streaming speech recognition on embedded devices</p>
        <p class="pub-authors"><span class="first-author">J. Park</span>, <span class="pi-author">Chanwoo Kim</span>, and W. Sung</p>
        <p class="pub-venue"><em>2021 IEEE Spoken Language Technology Workshop (SLT)</em>, 2021, pp. 30&ndash;37.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/slt48900.2021.9383583">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/slt48900.2021.9383583">DOI: 10.1109/slt48900.2021.9383583</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2021convolution,
  title     = {Convolution-Based Attention Model With Positional Encoding For Streaming Speech Recognition On Embedded Devices},
  author    = {Park, Jinhwan and Kim, Chanwoo and Sung, Wonyong},
  booktitle = {2021 IEEE Spoken Language Technology Workshop (SLT)},
  pages     = {30--37},
  year      = {2021},
  month     = {Jan},
  publisher = {IEEE},
  doi       = {10.1109/slt48900.2021.9383583},
  url       = {https://doi.org/10.1109/slt48900.2021.9383583}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2020">2020 <span class="year-n">(7 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 4, ICASSP: 2, Asilomar: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">Asilomar</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-44]</span> A review of on-device fully neural end-to-end automatic speech recognition algorithms</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, D. Gowda, D. Lee, J. Kim, A. Kumar, S. Kim, A. Garg, and C. Han</p>
        <p class="pub-venue"><em>2020 54th Asilomar Conference on Signals, Systems, and Computers</em>, Nov. 2020.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/ieeeconf51394.2020.9443456">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/ieeeconf51394.2020.9443456">DOI: 10.1109/ieeeconf51394.2020.9443456</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2020review,
  title     = {A Review of On-Device Fully Neural End-to-End Automatic Speech Recognition Algorithms},
  author    = {Kim, Chanwoo and Gowda, Dhananjaya and Lee, Dongsoo and Kim, Jiyeon and Kumar, Ankur and Kim, Sungsoo and Garg, Abhinav and Han, Changwoo},
  booktitle = {2020 54th Asilomar Conference on Signals, Systems, and Computers},
  pages     = {277--283},
  year      = {2020},
  month     = {Nov},
  publisher = {IEEE},
  doi       = {10.1109/ieeeconf51394.2020.9443456},
  url       = {https://doi.org/10.1109/ieeeconf51394.2020.9443456}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-43]</span> Streaming On-Device End-to-End ASR System for Privacy-Sensitive Voice-Typing</p>
        <p class="pub-authors"><span class="first-author">A. Garg</span>, G. P. Vadisetti, D. Gowda, S. Jin, A. Jayasimha, Y. Han, J. Kim, J. Park, K. Kim, S. Kim, Y. yoon Lee, K. Min, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>Proc. Interspeech 2020</em>, 2020, pp. 3371&ndash;3375. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2020-3172">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2020-3172">DOI: 10.21437/interspeech.2020-3172</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{garg2020streaming,
  title     = {Streaming On-Device End-to-End ASR System for Privacy-Sensitive Voice-Typing},
  author    = {Garg, Abhinav and Vadisetti, Gowtham P. and Gowda, Dhananjaya and Jin, Sichen and Jayasimha, Aditya and Han, Youngho and Kim, Jiyeon and Park, Junmo and Kim, Kwangyoun and Kim, Sooyeon and Lee, Young-yoon and Min, Kyungbo and Kim, Chanwoo},
  booktitle = {Interspeech 2020},
  pages     = {3371--3375},
  year      = {2020},
  month     = {Oct},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2020-3172},
  url       = {https://doi.org/10.21437/interspeech.2020-3172}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-42]</span> Hierarchical Multi-Stage Word-to-Grapheme Named Entity Corrector for Automatic Speech Recognition</p>
        <p class="pub-authors"><span class="first-author">A. Garg</span>, A. Gupta, D. Gowda, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>Proc. Interspeech 2020</em>, 2020, pp. 1793&ndash;1797. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2020-3174">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2020-3174">DOI: 10.21437/interspeech.2020-3174</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{garg2020hierarchical,
  title     = {Hierarchical Multi-Stage Word-to-Grapheme Named Entity Corrector for Automatic Speech Recognition},
  author    = {Garg, Abhinav and Gupta, Ashutosh and Gowda, Dhananjaya and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {Interspeech 2020},
  pages     = {1793--1797},
  year      = {2020},
  month     = {Oct},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2020-3174},
  url       = {https://doi.org/10.21437/interspeech.2020-3174}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-41]</span> Utterance confidence measure for end-to-end speech recognition with applications to distributed speech recognition scenarios</p>
        <p class="pub-authors"><span class="first-author">A. Kumar</span>, S. Singh, D. Gowda, A. Garg, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>INTERSPEECH-2020</em>, Oct. 2020. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2020-3216">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2020-3216">DOI: 10.21437/interspeech.2020-3216</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kumar2020utterance,
  title     = {Utterance Confidence Measure for End-to-End Speech Recognition with Applications to Distributed Speech Recognition Scenarios},
  author    = {Kumar, Ankur and Singh, Sachin and Gowda, Dhananjaya and Garg, Abhinav and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {Interspeech 2020},
  pages     = {4357--4361},
  year      = {2020},
  month     = {Oct},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2020-3216},
  url       = {https://doi.org/10.21437/interspeech.2020-3216}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-40]</span> Utterance Invariant Training for Hybrid Two-Pass End-to-End Speech Recognition</p>
        <p class="pub-authors"><span class="first-author">D. Gowda</span>, A. Kumar, K. Kim, H. Yang, A. Garg, S. Singh, J. Kim, M. Kumar, S. Jin, S. Singh, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>Proc. Interspeech 2020</em>, 2020, pp. 2827&ndash;2831. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2020-3230">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2020-3230">DOI: 10.21437/interspeech.2020-3230</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{gowda2020utterance,
  title     = {Utterance Invariant Training for Hybrid Two-Pass End-to-End Speech Recognition},
  author    = {Gowda, Dhananjaya and Kumar, Ankur and Kim, Kwangyoun and Yang, Hejung and Garg, Abhinav and Singh, Sachin and Kim, Jiyeon and Kumar, Mehul and Jin, Sichen and Singh, Shatrughan and Kim, Chanwoo},
  booktitle = {Interspeech 2020},
  pages     = {2827--2831},
  year      = {2020},
  month     = {Oct},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2020-3230},
  url       = {https://doi.org/10.21437/interspeech.2020-3230}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-39]</span> Small energy masking for improved neural network training for end-to-end speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Kim, and S. Indurthi</p>
        <p class="pub-venue"><em>2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2020, pp. 7684&ndash;7688. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp40776.2020.9054382">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp40776.2020.9054382">DOI: 10.1109/icassp40776.2020.9054382</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2020small,
  title     = {Small Energy Masking for Improved Neural Network Training for End-To-End Speech Recognition},
  author    = {Kim, Chanwoo and Kim, Kwangyoun and Reddy Indurthi, Sathish},
  booktitle = {ICASSP 2020 - 2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {7684--7688},
  year      = {2020},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp40776.2020.9054382},
  url       = {https://doi.org/10.1109/icassp40776.2020.9054382}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-38]</span> End-end speech-to-text translation with modality agnostic meta-learning</p>
        <p class="pub-authors"><span class="first-author">S. Indurthi</span>, H. Han, N. K. Lakumarapu, B. Lee, I. Chung, S. Kim, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2020, pp. 7904&ndash;7908. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp40776.2020.9054759">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp40776.2020.9054759">DOI: 10.1109/icassp40776.2020.9054759</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{indurthi2020end,
  title     = {End-end Speech-to-Text Translation with Modality Agnostic Meta-Learning},
  author    = {Indurthi, Sathish and Han, Houjeung and Lakumarapu, Nikhil Kumar and Lee, Beomseok and Chung, Insoo and Kim, Sangha and Kim, Chanwoo},
  booktitle = {ICASSP 2020 - 2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {7904--7908},
  year      = {2020},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp40776.2020.9054759},
  url       = {https://doi.org/10.1109/icassp40776.2020.9054759}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2019">2019 <span class="year-n">(7 Papers)</span></h2>
    <p class="year-count">ASRU: 4, INTERSPEECH: 2, ICASSP: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-37]</span> Power-law nonlinearity with maximally uniform distribution criterion for improved neural network training in automatic speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, M. Kumar, K. Kim, and D. Gowda</p>
        <p class="pub-venue"><em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 988&ndash;995.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru46091.2019.9003973">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru46091.2019.9003973">DOI: 10.1109/asru46091.2019.9003973</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2019power,
  title     = {Power-Law Nonlinearity with Maximally Uniform Distribution Criterion for Improved Neural Network Training in Automatic Speech Recognition},
  author    = {Kim, Chanwoo and Kumar, Mehul and Kim, Kwangyoun and Gowda, Dhananjaya},
  booktitle = {2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {988--995},
  year      = {2019},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru46091.2019.9003973},
  url       = {https://doi.org/10.1109/asru46091.2019.9003973}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-36]</span> End-to-end training of a large vocabulary end-to-end speech recognition system</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, S. Kim, K. Kim, M. Kumar, J. Kim, K. Lee, C. Han, A. Garg, E. Kim, M. Shin, S. Singh, L. Heck, and D. Gowda</p>
        <p class="pub-venue"><em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 562&ndash;569.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru46091.2019.9003976">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru46091.2019.9003976">DOI: 10.1109/asru46091.2019.9003976</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2019end,
  title     = {End-to-End Training of a Large Vocabulary End-to-End Speech Recognition System},
  author    = {Kim, Chanwoo and Kim, Sungsoo and Kim, Kwangyoun and Kumar, Mehul and Kim, Jiyeon and Lee, Kyungmin and Han, Changwoo and Garg, Abhinav and Kim, Eunhyang and Shin, Minkyoo and Singh, Shatrughan and Heck, Larry and Gowda, Dhananjaya},
  booktitle = {2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {562--569},
  year      = {2019},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru46091.2019.9003976},
  url       = {https://doi.org/10.1109/asru46091.2019.9003976}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-35]</span> Improved multi-stage training of online attention-based encoder-decoder models</p>
        <p class="pub-authors"><span class="first-author">A. Garg</span>, D. Gowda, A. Kumar, K. Kim, M. Kumar, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 70&ndash;77.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru46091.2019.9003936">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru46091.2019.9003936">DOI: 10.1109/asru46091.2019.9003936</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{garg2019improved,
  title     = {Improved Multi-Stage Training of Online Attention-Based Encoder-Decoder Models},
  author    = {Garg, Abhinav and Gowda, Dhananjaya and Kumar, Ankur and Kim, Kwangyoun and Kumar, Mehul and Kim, Chanwoo},
  booktitle = {2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {70--77},
  year      = {2019},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru46091.2019.9003936},
  url       = {https://doi.org/10.1109/asru46091.2019.9003936}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-34]</span> Attention based on-device streaming speech recognition with large speech corpus</p>
        <p class="pub-authors"><span class="first-author">K. Kim</span>, K. Lee, D. Gowda, J. Park, S. Kim, S. Jin, Y.-Y. Lee, J. Yeo, D. Kim, S. Jung, J. Lee, M. Han, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2019, pp. 956&ndash;963.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru46091.2019.9004027">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru46091.2019.9004027">DOI: 10.1109/asru46091.2019.9004027</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2019attention,
  title     = {Attention Based On-Device Streaming Speech Recognition with Large Speech Corpus},
  author    = {Kim, Kwangyoun and Lee, Kyungmin and Gowda, Dhananjaya and Park, Junmo and Kim, Sungsoo and Jin, Sichen and Lee, Young-Yoon and Yeo, Jinsu and Kim, Daehyun and Jung, Seokyeong and Lee, Jungin and Han, Myoungji and Kim, Chanwoo},
  booktitle = {2019 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {956--963},
  year      = {2019},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru46091.2019.9004027},
  url       = {https://doi.org/10.1109/asru46091.2019.9004027}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-33]</span> Improved vocal tract length perturbation for a state-of-the-art end-to-end speech recognition system</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, M. Shin, A. Garg, and D. Gowda</p>
        <p class="pub-venue"><em>INTERSPEECH-2019</em>, Graz, Austria, Sept. 2019, pp. 739&ndash;743. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2019-3227">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2019-3227">DOI: 10.21437/interspeech.2019-3227</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2019improved,
  title     = {Improved Vocal Tract Length Perturbation for a State-of-the-Art End-to-End Speech Recognition System},
  author    = {Kim, Chanwoo and Shin, Minkyu and Garg, Abhinav and Gowda, Dhananjaya},
  booktitle = {Interspeech 2019},
  pages     = {739--743},
  year      = {2019},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2019-3227},
  url       = {https://doi.org/10.21437/interspeech.2019-3227}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-32]</span> Multi-task multi-resolution char-to-bpe cross-attention decoder for end-to-end speech recognition</p>
        <p class="pub-authors"><span class="first-author">D. Gowda</span>, A. Garg, K. Kim, M. Kumar, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>INTERSPEECH-2019</em>, Graz, Austria, Sept. 2019, pp. 2783&ndash;2787. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2019-3216">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2019-3216">DOI: 10.21437/interspeech.2019-3216</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{gowda2019multi,
  title     = {Multi-Task Multi-Resolution Char-to-BPE Cross-Attention Decoder for End-to-End Speech Recognition},
  author    = {Gowda, Dhananjaya and Garg, Abhinav and Kim, Kwangyoun and Kumar, Mehul and Kim, Chanwoo},
  booktitle = {Interspeech 2019},
  pages     = {2783--2787},
  year      = {2019},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2019-3216},
  url       = {https://doi.org/10.21437/interspeech.2019-3216}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-31]</span> Robust recognition of reverberant and noisy speech using coherence-based processing</p>
        <p class="pub-authors"><span class="first-author">A. Menon</span>, <span class="pi-author">Chanwoo Kim</span>, and R. M. Stern</p>
        <p class="pub-venue"><em>ICASSP 2019 - 2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, May 2019, pp. 6775&ndash;6779. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2019.8682581">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2019.8682581">DOI: 10.1109/icassp.2019.8682581</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{menon2019robust,
  title     = {Robust Recognition of Reverberant and Noisy Speech Using Coherence-based Processing},
  author    = {Menon, Anjali and Kim, Chanwoo and Stern, Richard M.},
  booktitle = {ICASSP 2019 - 2019 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {6775--6779},
  year      = {2019},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2019.8682581},
  url       = {https://doi.org/10.1109/icassp.2019.8682581}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2018">2018 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">ICASSP: 2, INTERSPEECH: 1, ISNN: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-30]</span> Efficient implementation of the room simulator for training deep neural network acoustic models</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, E. Variani, A. Narayanan, and M. Bacchiani</p>
        <p class="pub-venue"><em>INTERSPEECH-2018</em>, Sept 2018, pp. 3028&ndash;3032. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2018-2566">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2018-2566">DOI: 10.21437/interspeech.2018-2566</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2018efficient,
  title     = {Efficient Implementation of the Room Simulator for Training Deep Neural Network Acoustic Models},
  author    = {Kim, Chanwoo and Variani, Ehsan and Narayanan, Arun and Bacchiani, Michiel},
  booktitle = {Interspeech 2018},
  pages     = {3028--3032},
  year      = {2018},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2018-2566},
  url       = {https://doi.org/10.21437/interspeech.2018-2566}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ISNN</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-29]</span> A comparative study of spatial speech separation techniques to improve speech recognition</p>
        <p class="pub-authors"><span class="first-author">X. Zhou</span>, C. Kwan, B. Ayhan, <span class="pi-author">Chanwoo Kim</span>, K. Kumar, and R. Stern</p>
        <p class="pub-venue"><em>International Symposium on Neural Networks</em>, June 2018, pp. 494&ndash;502.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1007/978-3-319-92537-0_57">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1007/978-3-319-92537-0_57">DOI: 10.1007/978-3-319-92537-0_57</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inbook{zhou2018comparative,
  title     = {A Comparative Study of Spatial Speech Separation Techniques to Improve Speech Recognition},
  author    = {Zhou, Xinhui and Kwan, Chiman and Ayhan, Bulent and Kim, Chanwoo and Kumar, K. and Stern, Richard},
  booktitle = {Advances in Neural Networks – ISNN 2018},
  pages     = {494--502},
  year      = {2018},
  publisher = {Springer International Publishing},
  doi       = {10.1007/978-3-319-92537-0_57},
  url       = {https://doi.org/10.1007/978-3-319-92537-0_57}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-28]</span> Spectral distortion model for training phase-sensitive deep-neural networks for far-field speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, T. Sainath, A. Narayanan, A. Misra, R. Nongpiur, and M. Bacchiani</p>
        <p class="pub-venue"><em>2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, April 2018, pp. 5729&ndash;5733. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2018.8462223">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2018.8462223">DOI: 10.1109/icassp.2018.8462223</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2018spectral,
  title     = {Spectral Distortion Model for Training Phase-Sensitive Deep-Neural Networks for Far-Field Speech Recognition},
  author    = {Kim, Chanwoo and Sainath, Tara and Narayanan, Arun and Misra, Ananya and Nongpiur, Rajeev and Bacchiani, Michiel},
  booktitle = {2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {5729--5733},
  year      = {2018},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2018.8462223},
  url       = {https://doi.org/10.1109/icassp.2018.8462223}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-27]</span> Sound source separation using phase difference and reliable mask selection selection</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, A. Menon, M. Bacchiani, and R. Stern</p>
        <p class="pub-venue"><em>2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)</em>, April 2018, pp. 5559&ndash;5563. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2018.8462269">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2018.8462269">DOI: 10.1109/icassp.2018.8462269</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2018sound,
  title     = {Sound Source Separation Using Phase Difference and Reliable Mask Selection Selection},
  author    = {Kim, Chanwoo and Menon, Anjali and Bacchiani, Michiel and Stern, Richard},
  booktitle = {2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {5559--5563},
  year      = {2018},
  month     = {Apr},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2018.8462269},
  url       = {https://doi.org/10.1109/icassp.2018.8462269}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2017">2017 <span class="year-n">(6 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 3, TASLP: 1, Book Chapter: 1, ASRU: 1</p>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label">TASLP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-6]</span> Multichannel signal processing with deep neural networks for automatic speech recognition</p>
        <p class="pub-authors"><span class="first-author">T. Sainath</span>, R. J. Weiss, K. W. Wilson, B. Li, A. Narayanan, E. Variani, M. Bacchiani, I. Shafran, A. Senior, K. Chin, A. Misra, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>IEEE/ACM Trans. Audio, Speech, Lang. Process.</em>, Feb. 2017.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/taslp.2017.2672401">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/taslp.2017.2672401">DOI: 10.1109/taslp.2017.2672401</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{sainath2017multichannel,
  title     = {Multichannel Signal Processing With Deep Neural Networks for Automatic Speech Recognition},
  author    = {Sainath, Tara N. and Weiss, Ron J. and Wilson, Kevin W. and Li, Bo and Narayanan, Arun and Variani, Ehsan and Bacchiani, Michiel and Shafran, Izhak and Senior, Andrew and Chin, Kean and Misra, Ananya and Kim, Chanwoo},
  journal   = {IEEE/ACM Transactions on Audio, Speech, and Language Processing},
  volume    = {25},
  number    = {5},
  pages     = {965--979},
  year      = {2017},
  month     = {May},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/taslp.2017.2672401},
  url       = {https://doi.org/10.1109/taslp.2017.2672401}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label small">Book Chapter</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no b">[B-1]</span> Raw Multichannel Processing Using Deep Neural Networks</p>
        <p class="pub-authors"><span class="first-author">T. Sainath</span>, R. J. Weiss, K. W. Wilson, B. Li, A. Narayanan, E. Variani, M. Bacchiani, I. Shafran, A. Senior, K. Chin, A. Misra, and <span class="pi-author">Chanwoo Kim</span></p>
        <p class="pub-venue"><em>New Era for Robust Speech Recognition: Exploiting Deep Learning</em>, S. Watanabe, M. Delcroix, F. Metze, and J. R. Hershey, Eds. Springer, Oct. 2017.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1007/978-3-319-64680-0_5">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1007/978-3-319-64680-0_5">DOI: 10.1007/978-3-319-64680-0_5</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@incollection{sainath2017raw,
  title     = {Raw Multichannel Processing Using Deep Neural Networks},
  author    = {Sainath, Tara N. and Weiss, Ron J. and Wilson, Kevin W. and Narayanan, Arun and Bacchiani, Michiel and Li, Bo and Variani, Ehsan and Shafran, Izhak and Senior, Andrew and Chin, Kean and Misra, Ananya and Kim, Chanwoo},
  booktitle = {New Era for Robust Speech Recognition},
  pages     = {105--133},
  year      = {2017},
  publisher = {Springer International Publishing},
  doi       = {10.1007/978-3-319-64680-0_5},
  url       = {https://doi.org/10.1007/978-3-319-64680-0_5}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-26]</span> Binaural processing for robust recognition of degraded speech</p>
        <p class="pub-authors"><span class="first-author">A. Menon</span>, <span class="pi-author">Chanwoo Kim</span>, U. Kurokawa, and R. M. Stern</p>
        <p class="pub-venue"><em>2017 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec 2017, pp. 24&ndash;31.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru.2017.8268912">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru.2017.8268912">DOI: 10.1109/asru.2017.8268912</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{menon2017binaural,
  title     = {Binaural processing for robust recognition of degraded speech},
  author    = {Menon, Anjali and Kim, Chanwoo and Kurokawa, Umpei and Stern, Richard M.},
  booktitle = {2017 IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)},
  pages     = {24--31},
  year      = {2017},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru.2017.8268912},
  url       = {https://doi.org/10.1109/asru.2017.8268912}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-25]</span> Generation of simulated utterances in virtual rooms to train deep-neural networks for far-field speech recognition in Google Home</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, A. Misra, K.K. Chin, T. Hughes, A. Narayanan, T. Sainath, and M. Bacchiani</p>
        <p class="pub-venue"><em>INTERSPEECH-2017</em>, Aug. 2017, pp. 379&ndash;383. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2017-1510">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2017-1510">DOI: 10.21437/interspeech.2017-1510</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2017generation,
  title     = {Generation of Large-Scale Simulated Utterances in Virtual Rooms to Train Deep-Neural Networks for Far-Field Speech Recognition in Google Home},
  author    = {Kim, Chanwoo and Misra, Ananya and Chin, Kean and Hughes, Thad and Narayanan, Arun and Sainath, Tara N. and Bacchiani, Michiel},
  booktitle = {Interspeech 2017},
  pages     = {379--383},
  year      = {2017},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2017-1510},
  url       = {https://doi.org/10.21437/interspeech.2017-1510}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-24]</span> Acoustic modeling for Google Home</p>
        <p class="pub-authors"><span class="first-author">B. Li</span>, T. Sainath, A. Narayanan, J. Caroselli, M. Bacchiani, A. Misra, I. Shafran, H. Sak, G. Pundak, K. Chin, K-C Sim, R. Weiss, K. Wilson, E. Variani, <span class="pi-author">Chanwoo Kim</span>, O. Siohan, M. Weintraub, E. McDermott, R. Rose, and M. Shannon</p>
        <p class="pub-venue"><em>INTERSPEECH-2017</em>, Aug. 2017, pp. 399&ndash;403. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2017-234">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2017-234">DOI: 10.21437/interspeech.2017-234</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{li2017acoustic,
  title     = {Acoustic Modeling for Google Home},
  author    = {Li, Bo and Sainath, Tara N. and Narayanan, Arun and Caroselli, Joe and Bacchiani, Michiel and Misra, Ananya and Shafran, Izhak and Sak, Haşim and Pundak, Golan and Chin, Kean and Sim, Khe Chai and Weiss, Ron J. and Wilson, Kevin W. and Variani, Ehsan and Kim, Chanwoo and Siohan, Olivier and Weintraub, Mitchel and McDermott, Erik and Rose, Richard and Shannon, Matt},
  booktitle = {Interspeech 2017},
  pages     = {399--403},
  year      = {2017},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2017-234},
  url       = {https://doi.org/10.21437/interspeech.2017-234}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-23]</span> Robust Speech Recognition Based on Binaural Auditory Processing</p>
        <p class="pub-authors"><span class="first-author">A. Menon</span>, <span class="pi-author">Chanwoo Kim</span>, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2017</em>, Aug. 2017, pp. 3872&ndash;3876. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2017-1665">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2017-1665">DOI: 10.21437/interspeech.2017-1665</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{menon2017robust,
  title     = {Robust Speech Recognition Based on Binaural Auditory Processing},
  author    = {Menon, Anjali and Kim, Chanwoo and Stern, Richard M.},
  booktitle = {Interspeech 2017},
  pages     = {3872--3876},
  year      = {2017},
  month     = {Aug},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2017-1665},
  url       = {https://doi.org/10.21437/interspeech.2017-1665}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2016">2016 <span class="year-n">(3 Papers)</span></h2>
    <p class="year-count">TASLP: 1, IEEE SPL: 1, ICA: 1</p>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label">TASLP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-5]</span> Power-normalized cepstral coefficients (PNCC) for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE/ACM Trans. Audio, Speech, Lang. Process.</em>, pp. 1315&ndash;1329, July 2016, <span class="award">(IEEE Signal Processing Society (SPS) Best Paper Award - 2019)</span>.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/taslp.2016.2545928">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/taslp.2016.2545928">DOI: 10.1109/taslp.2016.2545928</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2016power,
  title     = {Power-Normalized Cepstral Coefficients (PNCC) for Robust Speech Recognition},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  journal   = {IEEE/ACM Transactions on Audio, Speech, and Language Processing},
  volume    = {24},
  number    = {7},
  pages     = {1315--1329},
  year      = {2016},
  month     = {July},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/taslp.2016.2545928},
  url       = {https://doi.org/10.1109/taslp.2016.2545928}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label small">IEEE SPL</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-4]</span> A Subband-Based Stationary-Component Suppression Method Using Harmonics and Power Ratio for Reverberant Speech Recognition</p>
        <p class="pub-authors"><span class="first-author">B. Cho</span>, H. Kwon, J-W. Cho, <span class="pi-author">Chanwoo Kim</span>, R. M. Stern, and H. Park</p>
        <p class="pub-venue"><em>IEEE Signal Process. Lett.</em>, pp. 780&ndash;784, June 2016.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/lsp.2016.2554888">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/lsp.2016.2554888">DOI: 10.1109/lsp.2016.2554888</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{cho2016subband,
  title     = {A Subband-Based Stationary-Component Suppression Method Using Harmonics and Power Ratio for Reverberant Speech Recognition},
  author    = {Cho, Byung Joon and Kwon, Haeyong and Cho, Ji-Won and Kim, Chanwoo and Stern, Richard M. and Park, Hyung-Min},
  journal   = {IEEE Signal Processing Letters},
  volume    = {23},
  number    = {6},
  pages     = {780--784},
  year      = {2016},
  month     = {June},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/lsp.2016.2554888},
  url       = {https://doi.org/10.1109/lsp.2016.2554888}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICA</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-22]</span> Binaural technology and automatic speech recognition</p>
        <p class="pub-authors"><span class="first-author">R. M. Stern</span>, <span class="pi-author">Chanwoo Kim</span>, A. R. Moghimi, and A. Menon</p>
        <p class="pub-venue"><em>International Congress on Acoustics, ICA1016-633</em>, Buenos Aires, Argentina, Sept. 2016, pp. 1&ndash;10.</p>
        <p class="pub-links"><a class="pub-link" href="http://www.ica2016.org.ar/ica2016proceedings/ica2016/ICA2016-0633.pdf">PDF</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{stern2016binaural,
  title     = {Binaural technology and automatic speech recognition},
  author    = {R. M. Stern and Chanwoo Kim and A. R. Moghimi and A. Menon},
  booktitle = {International Congress on Acoustics, ICA1016-633},
  pages     = {1--10},
  year      = {2016},
  url       = {http://www.ica2016.org.ar/ica2016proceedings/ica2016/ICA2016-0633.pdf}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2015">2015 <span class="year-n">(1 Paper)</span></h2>
    <p class="year-count">INTERSPEECH: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-21]</span> Sound source separation algorithm using phase difference and angle distribution modeling near the target</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and K. Chin</p>
        <p class="pub-venue"><em>INTERSPEECH-2015</em>, Sept. 2015, pp. 751&ndash;755. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2015-250">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2015-250">DOI: 10.21437/interspeech.2015-250</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2015sound,
  title     = {Sound source separation algorithm using phase difference and angle distribution modeling near the target},
  author    = {Kim, Chanwoo and Chin, Kean K.},
  booktitle = {Interspeech 2015},
  pages     = {751--755},
  year      = {2015},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2015-250},
  url       = {https://doi.org/10.21437/interspeech.2015-250}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2014">2014 <span class="year-n">(2 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 2</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-20]</span> Robust speech recognition using temporal masking and thresholding algorithm</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Chin, M. Bacchiani, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2014</em>, Sept. 2014, pp. 2734&ndash;2738. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2014-157">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2014-157">DOI: 10.21437/interspeech.2014-157</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2014robust,
  title     = {Robust speech recognition using temporal masking and thresholding algorithm},
  author    = {Kim, Chanwoo and Chin, Kean K. and Bacchiani, Michiel and Stern, Richard M.},
  booktitle = {Interspeech 2014},
  pages     = {2734--2738},
  year      = {2014},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2014-157},
  url       = {https://doi.org/10.21437/interspeech.2014-157}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-19]</span> Robust speech recognition in reverberant environments using subband-based steady-state monaural and binaural suppression</p>
        <p class="pub-authors"><span class="first-author">H. Park</span>, M. Maciejewski, <span class="pi-author">Chanwoo Kim</span>, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2014</em>, Sept. 2014, pp. 2715&ndash;2718. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2014-153">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2014-153">DOI: 10.21437/interspeech.2014-153</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2014robust,
  title     = {Robust speech recognition in reverberant environments using subband-based steady-state monaural and binaural suppression},
  author    = {Park, Hyung-Min and Maciejewski, Matthew and Kim, Chanwoo and Stern, Richard M.},
  booktitle = {Interspeech 2014},
  pages     = {2715--2718},
  year      = {2014},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2014-153},
  url       = {https://doi.org/10.21437/interspeech.2014-153}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2012">2012 <span class="year-n">(2 Papers)</span></h2>
    <p class="year-count">ICASSP: 2</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-18]</span> Two-microphone source separation algorithm based on statistical modeling of angle distributions</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, C. Khawand, and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2012, pp. 4629&ndash;4632. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2012.6288950">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2012.6288950">DOI: 10.1109/icassp.2012.6288950</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2012two,
  title     = {Two-microphone source separation algorithm based on statistical modeling of angle distributions},
  author    = {Kim, Chanwoo and Khawand, Charbel and Stern, Richard M.},
  booktitle = {2012 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {4629--4632},
  year      = {2012},
  month     = {Mar},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2012.6288950},
  url       = {https://doi.org/10.1109/icassp.2012.6288950}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-17]</span> Power-normalized cepstral coefficients (PNCC) for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2012, pp. 4101&ndash;4104, <span class="award">(17th Samsung Humantech Thesis Bronze Prize)</span>. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2012.6288820">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2012.6288820">DOI: 10.1109/icassp.2012.6288820</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2012power,
  title     = {Power-Normalized Cepstral Coefficients (PNCC) for robust speech recognition},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {2012 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {4101--4104},
  year      = {2012},
  month     = {Mar},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2012.6288820},
  url       = {https://doi.org/10.1109/icassp.2012.6288820}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2011">2011 <span class="year-n">(2 Papers)</span></h2>
    <p class="year-count">ICASSP: 2</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-16]</span> Delta-spectral cepstral coefficients for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author">K. Kumar</span>, <span class="pi-author">Chanwoo Kim</span>, and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, May 2011, pp. 4784&ndash;4787. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2011.5947425">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2011.5947425">DOI: 10.1109/icassp.2011.5947425</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kumar2011delta,
  title     = {Delta-spectral cepstral coefficients for robust speech recognition},
  author    = {Kumar, Kshitiz and Kim, Chanwoo and Stern, Richard M.},
  booktitle = {2011 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {4784--4787},
  year      = {2011},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2011.5947425},
  url       = {https://doi.org/10.1109/icassp.2011.5947425}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-15]</span> Binaural sound source separation motivated by auditory processing</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Kumar, and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, May 2011, pp. 5072&ndash;5075. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2011.5947497">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2011.5947497">DOI: 10.1109/icassp.2011.5947497</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2011binaural,
  title     = {Binaural sound source separation motivated by auditory processing},
  author    = {Kim, Chanwoo and Kumar, Kshitiz and Stern, Richard M.},
  booktitle = {2011 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages     = {5072--5075},
  year      = {2011},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2011.5947497},
  url       = {https://doi.org/10.1109/icassp.2011.5947497}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2010">2010 <span class="year-n">(3 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 2, ICASSP: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICASSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-14]</span> Feature extraction for robust speech recognition based on maximizing the sharpness of the power distribution and on power flooring</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Acoustics, Speech, and Signal Processing (ICASSP)</em>, March 2010, pp. 4574&ndash;4577. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icassp.2010.5495570">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icassp.2010.5495570">DOI: 10.1109/icassp.2010.5495570</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2010feature,
  title     = {Feature extraction for robust speech recognition based on maximizing the sharpness of the power distribution and on power flooring},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {2010 IEEE International Conference on Acoustics, Speech and Signal Processing},
  pages     = {4574--4577},
  year      = {2010},
  publisher = {IEEE},
  doi       = {10.1109/icassp.2010.5495570},
  url       = {https://doi.org/10.1109/icassp.2010.5495570}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-13]</span> Nonlinear enhancement of onset for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2010</em>, Sept. 2010, pp. 2058&ndash;2061. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2010-581">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2010-581">DOI: 10.21437/interspeech.2010-581</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2010nonlinear,
  title     = {Nonlinear enhancement of onset for robust speech recognition},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {Interspeech 2010},
  pages     = {2058--2061},
  year      = {2010},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2010-581},
  url       = {https://doi.org/10.21437/interspeech.2010-581}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-12]</span> Automatic selection of thresholds for signal separation algorithms based on interaural delay</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Eom, J. Lee, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2010</em>, Sept. 2010, pp. 729&ndash;732. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2010-271">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2010-271">DOI: 10.21437/interspeech.2010-271</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2010automatic,
  title     = {Automatic selection of thresholds for signal separation algorithms based on interaural delay},
  author    = {Kim, Chanwoo and Stern, Richard M. and Eom, Kiwan and Lee, Jaewon},
  booktitle = {Interspeech 2010},
  pages     = {729--732},
  year      = {2010},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2010-271},
  url       = {https://doi.org/10.21437/interspeech.2010-271}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2009">2009 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">ASRU: 2, INTERSPEECH: 2</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-11]</span> Robust speech recognition using small power boosting algorithm</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Kumar and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2009, pp. 243&ndash;248, <span class="award">(16th Samsung Humantech Thesis Honour Prize)</span>.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru.2009.5373230">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru.2009.5373230">DOI: 10.1109/asru.2009.5373230</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2009robust,
  title     = {Robust speech recognition using a Small Power Boosting algorithm},
  author    = {Kim, Chanwoo and Kumar, Kshitiz and Stern, Richard M.},
  booktitle = {2009 IEEE Workshop on Automatic Speech Recognition &amp;amp; Understanding},
  pages     = {243--248},
  year      = {2009},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru.2009.5373230},
  url       = {https://doi.org/10.1109/asru.2009.5373230}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ASRU</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-10]</span> Power function-based power distribution normalization algorithm for robust speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>IEEE Automatic Speech Recognition and Understanding Workshop (ASRU)</em>, Dec. 2009, pp. 188&ndash;193.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/asru.2009.5373233">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/asru.2009.5373233">DOI: 10.1109/asru.2009.5373233</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2009power,
  title     = {Power function-based power distribution normalization algorithm for robust speech recognition},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {2009 IEEE Workshop on Automatic Speech Recognition &amp;amp; Understanding},
  pages     = {188--193},
  year      = {2009},
  month     = {Dec},
  publisher = {IEEE},
  doi       = {10.1109/asru.2009.5373233},
  url       = {https://doi.org/10.1109/asru.2009.5373233}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-9]</span> Feature extraction for robust speech recognition using a power-law nonlinearity and power-bias subtraction</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2009</em>, Sept. 2009, pp. 28&ndash;31. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2009-5">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2009-5">DOI: 10.21437/interspeech.2009-5</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2009feature,
  title     = {Feature extraction for robust speech recognition using a power-law nonlinearity and power-bias subtraction},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {Interspeech 2009},
  pages     = {28--31},
  year      = {2009},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2009-5},
  url       = {https://doi.org/10.21437/interspeech.2009-5}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-8]</span> Signal separation for robust speech recognition based on phase difference information obtained in the frequency domain</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Kumar, B. Raj, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2009</em>, Sept. 2009, pp. 2495&ndash;2498. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2009-372">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2009-372">DOI: 10.21437/interspeech.2009-372</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2009signal,
  title     = {Signal separation for robust speech recognition based on phase difference information obtained in the frequency domain},
  author    = {Kim, Chanwoo and Kumar, Kshitiz and Raj, Bhiksha and Stern, Richard M.},
  booktitle = {Interspeech 2009},
  pages     = {2495--2498},
  year      = {2009},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2009-372},
  url       = {https://doi.org/10.21437/interspeech.2009-372}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2008">2008 <span class="year-n">(2 Papers)</span></h2>
    <p class="year-count">INTERSPEECH: 1, HSCMA: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-7]</span> Robust signal-to-noise ratio estimation based on waveform amplitude distribution analysis</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2008</em>, Sept. 2008, pp. 2598&ndash;2601. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2008-644">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2008-644">DOI: 10.21437/interspeech.2008-644</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2008robust,
  title     = {Robust signal-to-noise ratio estimation based on waveform amplitude distribution analysis},
  author    = {Kim, Chanwoo and Stern, Richard M.},
  booktitle = {Interspeech 2008},
  pages     = {2598--2601},
  year      = {2008},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2008-644},
  url       = {https://doi.org/10.21437/interspeech.2008-644}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">HSCMA</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-6]</span> Binaural and multiple-microphone signal processing motivated by auditory perception</p>
        <p class="pub-authors"><span class="first-author">R. M. Stern</span>, E. Gouvea, <span class="pi-author">Chanwoo Kim</span>, K. Kumar, and H.-M. Park</p>
        <p class="pub-venue"><em>Hands-Free Speech Communication and Microphone Arrays (HSCMA)</em>, May. 2008, pp. 98&ndash;103.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/hscma.2008.4538697">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/hscma.2008.4538697">DOI: 10.1109/hscma.2008.4538697</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{stern2008binaural,
  title     = {Binaural and Multiple-Microphone Signal Processing Motivated by Auditory Perception},
  author    = {Stern, Richard M. and Gouvea, Evandro and Kim, Chanwoo and Kumar, Kshitiz and Park, Hyung-Min},
  booktitle = {2008 Hands-Free Speech Communication and Microphone Arrays},
  pages     = {98--103},
  year      = {2008},
  month     = {May},
  publisher = {IEEE},
  doi       = {10.1109/hscma.2008.4538697},
  url       = {https://doi.org/10.1109/hscma.2008.4538697}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2006">2006 <span class="year-n">(4 Papers)</span></h2>
    <p class="year-count">EURASIP: 1, IEICE: 1, INTERSPEECH: 1, ICCE: 1</p>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label">EURASIP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-3]</span> A robust formant extraction algorithm combining spectral peak-picking and roots polishing</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Seo, and W. Sung</p>
        <p class="pub-venue"><em>Eurasip Journ. on Applied Signal Processing</em>, vol. 2006, pp. Article ID 67960, 16 pages, 2006.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1155/asp/2006/67960">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1155/asp/2006/67960">DOI: 10.1155/asp/2006/67960</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2006robust,
  title     = {A Robust Formant Extraction Algorithm Combining Spectral Peak Picking and Root Polishing},
  author    = {Kim, Chanwoo and Seo, Kwang-deok and Sung, Wonyong},
  journal   = {EURASIP Journal on Advances in Signal Processing},
  volume    = {2006},
  number    = {1},
  year      = {2006},
  month     = {Feb},
  publisher = {Springer Science and Business Media LLC},
  doi       = {10.1155/asp/2006/67960},
  url       = {https://doi.org/10.1155/asp/2006/67960}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label">IEICE</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-2]</span> Efficient media synchronization method for video telephony system</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Seo, and W. Sung</p>
        <p class="pub-venue"><em>IEICE Trans. Information and Systems</em>, vol. E89-D, no. 6, pp. 1901&ndash;1905, June 2006.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1093/ietisy/e89-d.6.1901">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1093/ietisy/e89-d.6.1901">DOI: 10.1093/ietisy/e89-d.6.1901</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2006efficient,
  title     = {Efficient Media Synchronization Method for Video Telephony System},
  author    = {KIM, C.},
  journal   = {IEICE Transactions on Information and Systems},
  volume    = {E89-D},
  number    = {6},
  pages     = {1901--1905},
  year      = {2006},
  month     = {June},
  publisher = {Institute of Electronics, Information and Communications Engineers (IEICE)},
  doi       = {10.1093/ietisy/e89-d.6.1901},
  url       = {https://doi.org/10.1093/ietisy/e89-d.6.1901}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-5]</span> Physiologically-motivated synchrony-based processing for robust automatic speech recognition</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, Y.-H. Chiu, and R. M. Stern</p>
        <p class="pub-venue"><em>INTERSPEECH-2006</em>, Sept. 2006, pp. 1975&ndash;1978. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/interspeech.2006-424">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/interspeech.2006-424">DOI: 10.21437/interspeech.2006-424</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2006physiologically,
  title     = {Physiologically-motivated synchrony-based processing for robust automatic speech recognition},
  author    = {Kim, Chanwoo and Chiu, Yu-Hsiang and Stern, Richard M.},
  booktitle = {Interspeech 2006},
  pages     = {paper 1975--Wed1A2O.2--0},
  year      = {2006},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/interspeech.2006-424},
  url       = {https://doi.org/10.21437/interspeech.2006-424}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICCE</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-4]</span> Efficient audio/video synchronization method for video telephony system in consumer cellular phones</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, K. Seo, W. Sung, and S. Jung</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Consumer Electronics</em>, Jan. 2006, pp. 137&ndash;138.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/icce.2006.1598348">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/icce.2006.1598348">DOI: 10.1109/icce.2006.1598348</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kimefficient,
  title     = {Efficient Audio/Video Synchronization Method for Video Telephony System in Consumer Cellular Phones},
  author    = {Chanwoo Kim and Kwang-deok Seo and Wonyong Sung and Soon-heung Jung},
  booktitle = {2006 Digest of Technical Papers International Conference on Consumer Electronics},
  pages     = {137--138},
  publisher = {IEEE},
  doi       = {10.1109/icce.2006.1598348},
  url       = {https://doi.org/10.1109/icce.2006.1598348}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2005">2005 <span class="year-n">(3 Papers)</span></h2>
    <p class="year-count">IEEE T-CE: 1, ICCE: 1, KCC: 1</p>

    <div class="pub-item" data-type="journal">
      <div class="pub-thumb pub-thumb-ph journal"><span class="ph-label small">IEEE T-CE</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no j">[J-1]</span> Robust DTW-based recognition algorithm for hand-held consumer devices</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and K. Seo</p>
        <p class="pub-venue"><em>IEEE Trans. Consumer Electronics</em>, vol. 51, no. 2, pp. 699&ndash;709, May 2005.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/tce.2005.1468022">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/tce.2005.1468022">DOI: 10.1109/tce.2005.1468022</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2005robust,
  title     = {Robust DTW-based recognition algorithm for hand-held consumer devices},
  author    = {Chanwoo Kim and Kwang-deok Seo},
  journal   = {IEEE Transactions on Consumer Electronics},
  volume    = {51},
  number    = {2},
  pages     = {699--709},
  year      = {2005},
  month     = {May},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/tce.2005.1468022},
  url       = {https://doi.org/10.1109/tce.2005.1468022}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICCE</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-3]</span> Robust dtw-based recognition algorithm for hand-held consumer device</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and K. Seo</p>
        <p class="pub-venue"><em>IEEE Int. Conf. on Consumer Electronics</em>, Jan. 2005, pp. 433&ndash;434.</p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.1109/tce.2005.1468022">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.1109/tce.2005.1468022">DOI: 10.1109/tce.2005.1468022</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@article{kim2005robustb,
  title     = {Robust DTW-based recognition algorithm for hand-held consumer devices},
  author    = {Chanwoo Kim and Kwang-deok Seo},
  journal   = {IEEE Transactions on Consumer Electronics},
  volume    = {51},
  number    = {2},
  pages     = {699--709},
  year      = {2005},
  month     = {May},
  publisher = {Institute of Electrical and Electronics Engineers (IEEE)},
  doi       = {10.1109/tce.2005.1468022},
  url       = {https://doi.org/10.1109/tce.2005.1468022}
}</pre>
      </div>
    </div>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">KCC</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no dc">[DC-1]</span> Efficient audio/video synchronization method for video mobile communication terminals (in korean)</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span>, S. Park, and K. Seo</p>
        <p class="pub-venue"><em>Korea Computer Congress</em>, July 2005, pp. 355&ndash;357.</p>
        <p class="pub-links"><button class="pub-bib-btn" type="button">BibTeX</button> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{park2005efficient,
  title     = {Efficient audio/video synchronization method for video mobile communication terminals (in korean)},
  author    = {Chanwoo Kim and S. Park and K. Seo},
  booktitle = {Korea Computer Congress},
  pages     = {355--357},
  year      = {2005}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2002">2002 <span class="year-n">(1 Paper)</span></h2>
    <p class="year-count">INTERSPEECH: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label small">INTERSPEECH</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-2]</span> Implementation of intonational quality assessment system</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and W. Sung</p>
        <p class="pub-venue"><em>INTERSPEECH-2002</em>, Sept. 2002, pp. 1225&ndash;1228. <span class="kiise">한국정보과학회 우수학술대회</span></p>
        <p class="pub-links"><a class="pub-link" href="https://doi.org/10.21437/icslp.2002-250">Paper Link</a> <a class="pub-doi" href="https://doi.org/10.21437/icslp.2002-250">DOI: 10.21437/icslp.2002-250</a> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2002implementation,
  title     = {Implementation of an intonational quality assessment system},
  author    = {Kim, Chanwoo and Sung, Wonyong},
  booktitle = {7th International Conference on Spoken Language Processing (ICSLP 2002)},
  pages     = {1225--1228},
  year      = {2002},
  month     = {Sept},
  publisher = {ISCA},
  doi       = {10.21437/icslp.2002-250},
  url       = {https://doi.org/10.21437/icslp.2002-250}
}</pre>
      </div>
    </div>

    <h2 class="year-head recent" data-year="2001">2001 <span class="year-n">(1 Paper)</span></h2>
    <p class="year-count">ICSP: 1</p>

    <div class="pub-item" data-type="conf">
      <div class="pub-thumb pub-thumb-ph conf"><span class="ph-label">ICSP</span></div>
      <div class="pub-info">
        <p class="pub-title"><span class="pub-no c">[C-1]</span> Vowel pronunciation accuracy checking system based on phoneme segmentation and formants extraction</p>
        <p class="pub-authors"><span class="first-author pi-author">Chanwoo Kim</span> and W. Sung</p>
        <p class="pub-venue"><em>Int. Conf. Speech Processing</em>, Aug. 2001, pp. 447&ndash;452.</p>
        <p class="pub-links"><button class="pub-bib-btn" type="button">BibTeX</button> <button class="pub-bib-btn" type="button">BibTeX</button></p>
        <pre class="pub-bib" hidden>@inproceedings{kim2001vowel,
  title     = {Vowel pronunciation accuracy checking system based on phoneme segmentation and formants extraction},
  author    = {Chanwoo Kim and W. Sung},
  booktitle = {Int. Conf. Speech Processing},
  pages     = {447--452},
  year      = {2001}
}</pre>
      </div>
    </div>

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


  

