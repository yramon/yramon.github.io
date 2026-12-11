---
layout: default
title: About me
---

## About me

I love designing and building data & AI solutions that make businesses run better. I hold a PhD in Data Science with a focus on explainable AI, and I bring 5+ years of hands-on industry experience from technology consulting (ML6, QuantumBlack by McKinsey) and a fast-growing e-commerce scale-up (Loop Earplugs).

Today, I'm an AI Engineer at ML6, and I teach "Data Science for Business" in the Master in Management at Antwerp Management School.

My work focuses on AI in customer experience (CX). CX covers every touchpoint a customer has with a business, from marketing and sales to product use and support, and it shapes how customers see and feel about the brand. I've delivered AI × CX projects in applied research, at QuantumBlack, at Loop, and now at ML6. Browse the full portfolio below.

## Project Highlights

<style>
  .project-grid { display: flex; flex-wrap: wrap; gap: 24px 16px; justify-content: center; align-items: flex-start; }
  .project-card { flex: 0 0 30%; cursor: pointer; text-align: center; background: none; border: 0; padding: 0; font: inherit; color: inherit; }
  .project-card .thumb { width: 100%; aspect-ratio: 1 / 1; overflow: hidden; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,.12); }
  .project-card img { width: 100%; height: 100%; object-fit: cover; transition: transform .25s ease; }
  .project-card:hover img, .project-card:focus-visible img { transform: scale(1.05); }
  .project-card .title { display: block; margin-top: 10px; font-size: 17px; font-weight: bold; line-height: 1.25; color: #222; }
  .project-card .more { display: block; margin-top: 6px; font-size: 12px; color: #267CB9; }
  .project-card:hover .title, .project-card:focus-visible .title { color: #267CB9; text-decoration: underline; }
  .project-card:hover .more, .project-card:focus-visible .more { text-decoration: underline; }
  .project-card:focus-visible { outline: 2px solid #267CB9; outline-offset: 4px; border-radius: 8px; }
  .project-details { display: none; }
  #project-dialog { max-width: 560px; width: 90%; border: 0; border-radius: 10px; padding: 24px; box-shadow: 0 10px 40px rgba(0,0,0,.35); }
  #project-dialog::backdrop { background: rgba(0,0,0,.55); }
  #project-dialog .close-btn { float: right; font-size: 28px; line-height: 1; background: none; border: 0; cursor: pointer; }
  @media (max-width: 600px) { .project-card { flex: 0 0 45%; } }
</style>

<div class="project-grid">
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/demand.png" alt="" /></div>
    <span class="title">Demand forecasting & supply planning</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Contributed to QuantumBlack's Frontline.ai module, an integrated demand & supply planning engine using time-series forecasting & optimization. Applied this solution across industries, from call center planning to energy tank maintenance.</p>
    </div>
  </button>
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/Calls.png" alt="" /></div>
    <span class="title">Service-level-aware workforce optimization</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Implemented service-level constraints (e.g. average wait time &lt; 60 sec) in an optimization model for workforce planning. Integrated into QuantumBlack's Frontline.ai package.</p>
      <a href="https://www.mckinsey.com/capabilities/quantumblack/labs/our-products" target="_blank">Read more about Frontline.ai →</a>
    </div>
  </button>
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/AIAdsLoop.png" alt="" /></div>
    <span class="title">GenAI campaign visuals at scale</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Used open-source Stable Diffusion models with fine-tuned LoRAs to generate large batches of static marketing images aligned with brand identity (e.g., color, vibe, style). Project in collaboration with Inect.</p>
    </div>
  </button>
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/loops.jpg" alt="" /></div>
    <span class="title">Semantic search recommendations</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Developed a recommendations engine leveraging a fine-tuned OpenAI model to match user queries to the relevant product, bypassing rigid use-case selection. Resulted in higher conversion rates.</p>
    </div>
  </button>
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/topictags.jpg" alt="" /></div>
    <span class="title">Auto-tagging of sentiment & topics in customer data</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Built a classification pipeline using fine-tuned OpenAI model to auto-tag sentiment & topics in customer reviews and support interactions. Enabled faster, more consistent insights for decision-making across business teams.</p>
    </div>
  </button>
  <button type="button" class="project-card">
    <div class="thumb"><img src="/img/teamwork.png" alt="" /></div>
    <span class="title">Generative ideation for creative teams</span>
    <span class="more">Click for details →</span>
    <div class="project-details">
      <p>Built a GenAI toolchain to assist marketers with ad concepting, variant briefings, and creative angles. Prompted on brand tone and audience profiles to reduce campaign development time & increase ideation throughput.</p>
    </div>
  </button>
</div>

<dialog id="project-dialog">
  <button type="button" class="close-btn" aria-label="Close">&times;</button>
  <div id="project-dialog-content"></div>
</dialog>

<script>
  (function () {
    var dialog = document.getElementById('project-dialog');
    var content = document.getElementById('project-dialog-content');
    document.querySelectorAll('.project-card').forEach(function (card) {
      card.addEventListener('click', function () {
        content.innerHTML =
          '<h3>' + card.querySelector('.title').innerHTML + '</h3>' +
          card.querySelector('.project-details').innerHTML;
        dialog.showModal();
      });
    });
    dialog.querySelector('.close-btn').addEventListener('click', function () { dialog.close(); });
    // click on backdrop closes
    dialog.addEventListener('click', function (e) { if (e.target === dialog) dialog.close(); });
  })();
</script>

<br/>

## Teaching
* 2025 - present: Lecturer of the course "Data Science for Business" to students of the Master in Management program at the Antwerp Management School (Belgium).
  
* 2022 - 2025: Guest lecturer 'AI for Everyone: Demystifying Artificial Intelligence' at the Master's course Business Contracts & Technology of Prof. Jan Blockx (Faculty of Law, University of Antwerp, Belgium). Find the presentation [here](https://yramon.github.io/files/06052024-GastlesBCT-IntroductionAI_vS.pdf){:target="_blank"}.

* 2022-24: Ambassador of [Women in Data Science](https://www.widsconference.org/){:target="_blank"}. More information about WiDS Belgium [here](https://www.womenindatascience.be/){:target="_blank"}.

* 2018-22: Teaching assistant of 'Data Mining', 'Ethics in Data Science', 'Case studies & trends in Data Mining', and 'Data Engineering' ([Major Data Science](https://www.uantwerpen.be/en/research-groups/applied-data-mining/education/){:target="_blank"}, University of Antwerp, Belgium). Responsible for the Python tutorials and the Data Science Challenge in collaboration with AXA Insurance.

## Research

<div class="social-links">
  <a href="https://scholar.google.com/citations?user=CSPx20wAAAAJ" target="_blank" rel="noopener">
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5.242 13.769L0 9.5 12 0l12 9.5-5.242 4.269C17.548 11.249 14.978 9.5 12 9.5c-2.977 0-5.548 1.748-6.758 4.269zM12 10a7 7 0 1 0 0 14 7 7 0 0 0 0-14z"/></svg>
    Google Scholar
  </a>
</div>

* Implications of Cloaking Digital Footprints for Privacy and Personalization. (2023). Sofie Goethals, Sandra Matz, Foster Provost, David Martes and Yanou Ramon. Working paper available [here](https://arxiv.org/pdf/2312.15000.pdf){:target="_blank"}.

* Explainable AI for Psychological Profiling from Behavioral Data: An Application to Big Five Personality Predictions from Financial Transaction Records. (2021). Yanou Ramon, R.A. Farrokhnia, Sandra C. Matz, and David Martens. *Information*, 12(12), 518. Available [online](https://www.mdpi.com/2078-2489/12/12/518){:target="_blank"}.

* Can Metafeatures Help Improve Explanations of Prediction Models When Using Behavioral and Textual Data? (2021). Yanou Ramon, David Martens, Theodoros Evgeniou and Stiene Praet. *Machine Learning*. Available [online](https://link.springer.com/article/10.1007/s10994-021-05981-0#citeas){:target="_blank"}. Full pdf available [here](https://link.springer.com/epdf/10.1007/s10994-021-05981-0?sharing_token=UhikrL5fVbTRkaJgjAoBqfe4RwlQNchNByi7wbcMAY4mMt6gxPSxKCKd9BPYQSuf5zLQYhUV1_adBGWxA1RnGB2SMPSPUzkwPISe7XrHEEAgiVVMuLTJADQUV2_xN9kkojNrF7fIEXJhg9l2O-cfwyFGmQnOh5JEucBJimZ0c_Y%3D){:target="_blank"}.  

* A Comparison of Instance-level Counterfactual Explanation Algorithms for Behavioral and Textual Data: SEDC, LIME-C and SHAP-C. (2020). Yanou Ramon, David Martens, Foster Provost, and Theodoros Evgeniou. *Advances in Data Analysis and Classification*. Available [online](https://link.springer.com/article/10.1007/s11634-020-00418-3){:target="_blank"}. Full pdf available [here](https://rdcu.be/b6HCl){:target="_blank"}. 

* Deep Learning on Big, Sparse, Behavioral Data. (2019). <br/>Sofie De Cnudde, Yanou Ramon, David Martens, and Foster Provost.<br/> *Big Data*, 7(4), p.286-307. Available [online](https://www.liebertpub.com/doi/abs/10.1089/big.2019.0095){:target="_blank"}. Full pdf available [here](https://www.researchgate.net/publication/338091651_Deep_Learning_on_Big_Sparse_Behavioral_Data){:target="_blank"}.

* Understanding Consumer Preferences for Explanations Generated by XAI Algorithms. (2021). Yanou Ramon, Tom Vermeire, Olivier Toubia, David Martens and Theodoros Evgeniou. Working paper available [here](https://arxiv.org/abs/2107.02624){:target="_blank"}.