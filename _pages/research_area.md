---
permalink: /research_area/
title: "Research Areas"
toc: true
#sidebar:
#  nav: "docs"
---



<style>
  .section {
    display: flex; align-items: center; justify-content: space-between; gap: 40px;
    padding: 40px 44px; margin: 0 0 28px; color: #fff; border-radius: 18px;
    background: linear-gradient(135deg, #0b2545 0%, #13315c 100%);
    box-shadow: 0 10px 28px rgba(11,37,69,0.15);
  }
  .section:nth-of-type(even) { flex-direction: row-reverse; background: linear-gradient(135deg, #13315c 0%, #1d4ed8 100%); }
  .section { scroll-margin-top: 20px; }
  .content { flex: 1 1 55%; }
  .image { flex: 1 1 40%; }
  .section h2 { font-size: 24px; margin: 0 0 14px; color: #fff; border: none; }
  .section p, .section li { font-size: 16px !important; line-height: 1.6; color: #e5edf8; }
  .section ul { list-style: none; padding: 0; margin: 14px 0 0; }
  .section li { margin: 0 0 8px; padding-left: 26px; position: relative; }
  .features-list li:before { content: "✔"; color: #7dd3fc; position: absolute; left: 0; font-size: 15px; }
  .image img { width: 100%; height: 300px; object-fit: cover; border-radius: 12px; background: #fff; display: block; }
  @media (max-width: 800px) {
    .section, .section:nth-of-type(even) { flex-direction: column; padding: 26px 20px; gap: 20px; }
    .image img { height: 220px; }
  }
</style>


<div class="section" id="genspeech">
  <div class="content">
    <h2>1. Generative Speech/Language Model</h2>
    <p>Researching techniques to engineer AI models that generate text or speech closely resembling human communication.</p>
    <ul class="features-list">
      <li>Analyze and generate language to support coherent and contextually relevant dialogue.</li>
      <li>Automate the production of diverse textual content with minimal human input.</li>
      <li>Maintain accuracy, style, and cultural context across translations between languages.</li>
      <li>Assess emotional tone from text for enhanced consumer insights and decision-making.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/genspeech.PNG" alt="Generate Speech">
  </div>
</div>
<div class="section" id="compression">
  <div class="content">
    <h2>2. Model Compression & Optimization</h2>
    <p>Developing methods to reduce the size and computational demands of AI models while preserving or enhancing their performance.</p>
    <ul class="features-list">
      <li>Remove redundant or non-contributory parameters from models to streamline processing without sacrificing accuracy.</li>
      <li>Reduce the precision of the numerical values in models to lower memory usage and speed up inference.</li>
      <li>Transfer knowledge from large, complex models to smaller, more efficient models to retain effectiveness with less resource consumption.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/compression.PNG" alt="Model Compression">
  </div>
</div>
<div class="section" id="multimodal">
  <div class="content">
    <h2>3. Multimodal Processing</h2>
    <p>Investigating approaches to integrate and analyze data from multiple sensory modes to improve AI's interpretation and response accuracy.</p>
    <ul class="features-list">
      <li>Combine information from different modalities, such as visual, auditory, and textual, to enhance decision-making processes.</li>
      <li>Develop shared representations that capture the essence of multiple modalities, facilitating better learning and prediction.</li>
      <li>Study how different data types interact and influence each other to refine AI's comprehension and output relevance.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/multimodal.PNG" alt="Multimodal">
  </div>
</div>
<div class="section" id="speech">
  <div class="content">
    <h2>4. Speech Recognition/Synthesis</h2>
    <p>Exploring techniques to accurately transcribe spoken language into text and generate spoken language from text, aiming to mirror natural human speech.</p>
    <ul class="features-list">
      <li>Construct models that map audio signals to phonetic units, crucial for understanding spoken words.</li>
      <li>Develop models to predict the probability of sequences of words, enhancing the fluency and accuracy of generated text and speech.</li>
      <li>Create synthetic speech that sounds natural by manipulating tone, intonation, and rhythm.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/speech.PNG" alt="Speech">
  </div>
</div>
<div class="section" id="nlu">
  <div class="content">
    <h2>5. Natural Language Understanding</h2>
    <p>Advancing methods to enable AI systems to comprehend, interpret, and reason about human language in a manner that mirrors human understanding.</p>
    <ul class="features-list">
      <li>Break down and analyze the structure of sentences to grasp their meaning and relationships between concepts.</li>
      <li>Examine the broader context in which language is used to accurately infer the intended message and nuances.</li>
      <li>Identify and categorize key elements within text and understand their interrelationships.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/nlu.PNG" alt="nlu">
  </div>
</div>
<div class="section" id="biomedical">
  <div class="content">
    <h2>6. Biomedical AI & Biosignal Processing</h2>
    <p>Developing AI-driven methods to analyze biomedical signals and healthcare data for improved health assessment, monitoring, and clinical decision support.</p>
    <ul class="features-list">
      <li>Analyze physiological signals such as ECG, PPG, EEG, and respiratory signals to identify meaningful health-related patterns.</li>
      <li>Develop deep learning models for disease detection, health monitoring, and prediction using biomedical and clinical data.</li>
      <li>Integrate heterogeneous biomedical information, including physiological signals, medical images, and clinical text, for comprehensive health assessment.</li>
      <li>Design robust and interpretable AI systems that can support reliable decision-making in real-world healthcare environments.</li>
    </ul>
  </div>
  <div class="image">
    <img src="../assets/images/research_area/biomedical.png" alt="Biomedical AI">
  </div>
</div>

