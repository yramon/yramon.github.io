---
layout: default
title: About me
---

## About me

I'm an **AI Engineer at ML6**, and I teach **"Data Science for Business" in the Master in Management** at Antwerp Management School.

**I love designing and building data & AI solutions that make businesses run better**. I hold a PhD in Data Science with a focus on explainable AI, and I bring **5+ years of hands-on industry experience** from technology consulting and a fast-growing e-commerce scale-up.

My work **focuses on AI in customer experience (CX)**. CX covers every touchpoint a customer has with a business, from marketing and sales to product use and support, and it shapes how customers see and feel about the brand. I've delivered AI × CX projects in applied research, at QuantumBlack, at Loop Earplugs, and now at ML6. Check out the full portfolio below.

## Project portfolio: AI x Customer Experience

Each bar is a project, stretched across the customer journey stages where it had impact.

<!--
  AI x CX projects along the customer journey.
  Each project is a button placed with grid-row (its line) and grid-column (start / end stage, 1-6).
  Clicking a project opens its .project-details in the popup below.
-->
<div class="journey">
  <div class="journey-grid">
    <div class="journey-col" style="grid-column: 1"></div>
    <div class="journey-col" style="grid-column: 2"></div>
    <div class="journey-col" style="grid-column: 3"></div>
    <div class="journey-col" style="grid-column: 4"></div>
    <div class="journey-col" style="grid-column: 5"></div>

    <div class="journey-stage" style="grid-column: 1"><strong>Awareness</strong>Making potential customers discover your brand or solution</div>
    <div class="journey-stage" style="grid-column: 2"><strong>Consideration</strong>Helping prospects evaluate how your offering fits their needs</div>
    <div class="journey-stage" style="grid-column: 3"><strong>Conversion</strong>Turning interested prospects into paying customers</div>
    <div class="journey-stage" style="grid-column: 4"><strong>Loyalty</strong>Strengthening customer relationships to drive repeat business</div>
    <div class="journey-stage" style="grid-column: 5"><strong>Advocacy</strong>Expanding brand reach again through referral, advocacy, or renewed engagement</div>

    <button type="button" class="journey-project" style="grid-row: 2; grid-column: 2 / 5">
      <img class="logo logo-ml6" src="/img/ML6_logo.svg" alt="ML6" />
      <span class="title">RAG Assistant for internal knowledge discovery</span>
      <div class="project-details">
        <p>Built a retrieval-augmented assistant that answers employee questions from an internal knowledge base, with source citations and no hallucinations. This replaced slow manual searches across handbooks, case files and contracts.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 3; grid-column: 1 / 4">
      <img class="logo logo-loop" src="/img/8e884b86-1e6c-4033-96ea-a0f11c3fc55a.png" alt="Loop Earplugs" />
      <span class="title">Smart product recommendations</span>
      <div class="project-details">
        <p>Developed a recommendations engine leveraging a fine-tuned OpenAI model to match user queries to the relevant product, bypassing rigid use-case selection. Resulted in higher conversion rates.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 3; grid-column: 4 / 6">
      <img class="logo logo-loop" src="/img/8e884b86-1e6c-4033-96ea-a0f11c3fc55a.png" alt="Loop Earplugs" />
      <span class="title">Customer support data enrichment</span>
      <div class="project-details">
        <p>Built a classification pipeline using fine-tuned OpenAI model to auto-tag sentiment & topics in customer reviews and support interactions. Enabled faster, more consistent insights for decision-making across business teams.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 4; grid-column: 1 / 4">
      <img class="logo logo-loop" src="/img/8e884b86-1e6c-4033-96ea-a0f11c3fc55a.png" alt="Loop Earplugs" />
      <span class="title">GenAI campaign visuals at scale</span>
      <div class="project-details">
        <p>Used open-source Stable Diffusion models with fine-tuned LoRAs to generate large batches of static marketing images aligned with brand identity (e.g., color, vibe, style). Project in collaboration with Inect.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 5; grid-column: 1 / 4">
      <img class="logo logo-loop" src="/img/8e884b86-1e6c-4033-96ea-a0f11c3fc55a.png" alt="Loop Earplugs" />
      <span class="title">Generative ideation for creative teams</span>
      <div class="project-details">
        <p>Built a GenAI toolchain to assist marketers with ad concepting, variant briefings, and creative angles. Prompted on brand tone and audience profiles to reduce campaign development time & increase ideation throughput.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 6; grid-column: 2 / 5">
      <img class="logo logo-qb" src="/img/McK_QuantumBlack_Logo_RGB_DeepBlue.original.png" alt="QuantumBlack, AI by McKinsey" />
      <span class="title">Demand forecasting & Workforce optimization</span>
      <div class="project-details">
        <p>Contributed to QuantumBlack's Frontline.ai module, an integrated demand & supply planning engine using time-series forecasting & optimization. Applied this solution across industries, from call center planning to energy tank maintenance.</p>
      </div>
    </button>
    <button type="button" class="journey-project" style="grid-row: 7; grid-column: 4 / 6">
      <img class="logo logo-saverlife" src="/img/saverlife-b772c9bc93d86023a9d15a75ea29bc16c0e75235cb95d9b432dacb9453a4fa43.svg" alt="SaverLife" />
      <span class="title">Personality-matched interactions</span>
      <div class="project-details">
        <p>Built a prediction engine that infers personality traits from transaction data. Its predictions drive personality-matched incentives and messaging that help users save money more effectively.</p>
      </div>
    </button>
  </div>
</div>
<p class="journey-hint">Click a project to see the details.</p>

<style>
  .journey { overflow-x: auto; margin: 8px 0 4px; }
  .journey-grid {
    display: grid; grid-template-columns: repeat(5, minmax(0, 1fr));
    grid-template-rows: auto repeat(6, auto) 0; /* stage headers, 6 project lines, bottom padding */
    column-gap: 6px; row-gap: 8px; min-width: 480px;
  }
  .journey-col { grid-row: 1 / -1; background: #f8f8f8; border: 1px solid #e6e6e6; border-radius: 12px; }
  .journey-stage { grid-row: 1; padding: 10px 6px 4px; font-size: 10.5px; line-height: 1.35; color: #444; }
  .journey-stage strong { display: block; margin-bottom: 4px; font-size: 12px; color: #222; text-align: center; }
  .journey-project {
    z-index: 1; display: flex; align-items: center; gap: 6px; margin: 0 2px;
    padding: 4px 10px; background: #fff; border: 1px solid #666; border-radius: 16px;
    font: inherit; font-size: 11px; line-height: 1.3; color: #222; text-align: left; cursor: pointer;
    transition: border-color .2s, color .2s, box-shadow .2s;
  }
  .journey-project:hover, .journey-project:focus-visible { border-color: #267CB9; color: #267CB9; box-shadow: 0 2px 8px rgba(38,124,185,.25); outline: none; }
  .journey-project:hover .title, .journey-project:focus-visible .title { text-decoration: underline; }
  .journey-project .logo { flex: none; height: 14px; width: auto; }
  .journey-project .logo-loop { height: 20px; margin: -4px -2px; } /* the PNG has wide transparent padding */
  .journey-project .logo-qb { height: 13px; }
  .journey-project .logo-ml6 { height: 10px; }
  .journey-project .logo-saverlife { height: 16px; } /* the wordmark is ~40% of the SVG's height */
  .journey-hint { margin: 0 0 24px; font-size: 12px; color: #777; }
  .project-details { display: none; }
  /* Phones: fit the 5 stages on screen without sideways scrolling */
  @media (max-width: 600px) {
    .journey-grid { min-width: 0; column-gap: 3px; row-gap: 6px; }
    .journey-col { border-radius: 8px; }
    .journey-stage { padding: 8px 2px 2px; }
    .journey-stage strong { margin: 0; font-size: 8.5px; letter-spacing: -.1px; }
    .journey-stage { font-size: 0; } /* hide the stage descriptions, keep the names */
    .journey-project { gap: 4px; margin: 0 1px; padding: 4px 7px; border-radius: 12px; font-size: 10px; line-height: 1.25; }
    .journey-project .logo { height: 11px; }
    .journey-project .logo-loop { height: 16px; margin: -3px -2px; }
    .journey-project .logo-qb { height: 10px; }
    .journey-project .logo-ml6 { height: 8px; }
    .journey-project .logo-saverlife { height: 13px; }
  }
  #project-dialog { box-sizing: border-box; max-width: 560px; width: 90%; border: 0; border-radius: 10px; padding: 24px; box-shadow: 0 10px 40px rgba(0,0,0,.35); }
  #project-dialog::backdrop { background: rgba(0,0,0,.55); }
  #project-dialog .close-btn { float: right; font-size: 28px; line-height: 1; background: none; border: 0; cursor: pointer; }
  @media (max-width: 600px) {
    #project-dialog { width: calc(100% - 24px); padding: 18px; }
  }
</style>

<dialog id="project-dialog">
  <button type="button" class="close-btn" aria-label="Close">&times;</button>
  <div id="project-dialog-content"></div>
</dialog>

<script>
  (function () {
    var dialog = document.getElementById('project-dialog');
    var content = document.getElementById('project-dialog-content');
    document.querySelectorAll('.journey-project').forEach(function (card) {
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

## Teaching
* **2025-present: Lecturer of "Data Science for Business"** to students of the Master in Management program at the Antwerp Management School.
  
* **2022-25: Guest lecturer "AI for Everyone: Demystifying Artificial Intelligence"** at the Master's course Business Contracts & Technology of Prof. Jan Blockx (Faculty of Law, University of Antwerp). Find the presentation [here](https://yramon.github.io/files/06052024-GastlesBCT-IntroductionAI_vS.pdf){:target="_blank"}.

* **2022-24: Ambassador of [Women in Data Science](https://www.widsconference.org/){:target="_blank"}**. More information about WiDS Belgium [here](https://www.womenindatascience.be/){:target="_blank"}.

* **2018-22: Teaching assistant** of "Data Mining", "Ethics in Data Science", "Case studies & trends in Data Mining", and "Data Engineering" (Major Data Science, University of Antwerp).

## Research

* **Implications of Cloaking Digital Footprints for Privacy and Personalization.** (2023). Sofie Goethals, Sandra Matz, Foster Provost, David Martens and Yanou Ramon. Working paper available [here](https://arxiv.org/pdf/2312.15000.pdf){:target="_blank"}.

* **Explainable AI for Psychological Profiling from Behavioral Data: An Application to Big Five Personality Predictions from Financial Transaction Records.** (2021). Yanou Ramon, R.A. Farrokhnia, Sandra C. Matz, and David Martens. *Information*, 12(12), 518. Available [online](https://www.mdpi.com/2078-2489/12/12/518){:target="_blank"}.

* **Can Metafeatures Help Improve Explanations of Prediction Models When Using Behavioral and Textual Data?** (2021). Yanou Ramon, David Martens, Theodoros Evgeniou and Stiene Praet. *Machine Learning*. Available [online](https://link.springer.com/article/10.1007/s10994-021-05981-0#citeas){:target="_blank"}. Full pdf available [here](https://link.springer.com/epdf/10.1007/s10994-021-05981-0?sharing_token=UhikrL5fVbTRkaJgjAoBqfe4RwlQNchNByi7wbcMAY4mMt6gxPSxKCKd9BPYQSuf5zLQYhUV1_adBGWxA1RnGB2SMPSPUzkwPISe7XrHEEAgiVVMuLTJADQUV2_xN9kkojNrF7fIEXJhg9l2O-cfwyFGmQnOh5JEucBJimZ0c_Y%3D){:target="_blank"}.  

* **A Comparison of Instance-level Counterfactual Explanation Algorithms for Behavioral and Textual Data: SEDC, LIME-C and SHAP-C.** (2020). Yanou Ramon, David Martens, Foster Provost, and Theodoros Evgeniou. *Advances in Data Analysis and Classification*. Available [online](https://link.springer.com/article/10.1007/s11634-020-00418-3){:target="_blank"}. Full pdf available [here](https://rdcu.be/b6HCl){:target="_blank"}. 

* **Deep Learning on Big, Sparse, Behavioral Data.** (2019). <br/>Sofie De Cnudde, Yanou Ramon, David Martens, and Foster Provost.<br/> *Big Data*, 7(4), p.286-307. Available [online](https://www.liebertpub.com/doi/abs/10.1089/big.2019.0095){:target="_blank"}. Full pdf available [here](https://www.researchgate.net/publication/338091651_Deep_Learning_on_Big_Sparse_Behavioral_Data){:target="_blank"}.

* **Understanding Consumer Preferences for Explanations Generated by XAI Algorithms.** (2021). Yanou Ramon, Tom Vermeire, Olivier Toubia, David Martens and Theodoros Evgeniou. Working paper available [here](https://arxiv.org/abs/2107.02624){:target="_blank"}.