---
permalink: /
homepage: true
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<section id="about" class="homepage-intro" aria-labelledby="about-title">
  <h1 id="about-title"><em>Hi!</em></h1>
  <p>Thanks for stopping by, I’m <strong>Jiaxun Jossie JIANG (蒋佳迅)</strong>.</p>
  <p>I earned my MSc in <strong>Geoinformatics Engineering</strong> from <strong>Politecnico di Milano</strong>. I am currently a visiting student in <a href="https://panhui.people.ust.hk/">Prof. Pan Hui</a>’s <a href="https://mc2.hkust-gz.edu.cn/people">MC² Lab</a> at <strong>The Hong Kong University of Science and Technology (Guangzhou)</strong>. I work closely with <a href="https://pzhang.cn/">Pu Zhang</a> on social sensing and spatial analysis of environmental policy and urban service requests. My visit began in May 2026 and is scheduled to continue through December 2026.</p>
  <p>My research uses spatial data, digital traces, and administrative records to study how public concerns and urban conditions vary across places. I am interested in connecting computational social science with geospatial analysis to support urban governance and environmental decision-making.</p>
  <p>My master’s thesis on the <strong>2025 Los Angeles wildfires</strong> was supervised by <a href="https://www.dica.polimi.it/en/il-dipartimento/persone/docenti/daniele.oxoli/">Prof. Daniele Oxoli</a> and co-supervised by <a href="https://panhui.people.ust.hk/">Prof. Pan Hui</a>. I received my bachelor’s degree in Computer Science and Technology from Nanning Normal University.</p>
</section>

<section id="interests" class="homepage-section" aria-labelledby="interests-title">
  <h2 id="interests-title">Research Interests</h2>
  <ul class="homepage-interests" role="list">
    <li>Social Sensing &amp; Computational Social Science</li>
    <li>Explainable Spatial Analytics &amp; GeoAI</li>
    <li>Urban Analytics &amp; Digital Governance</li>
    <li>Environmental Risk &amp; Disaster Resilience</li>
  </ul>
</section>

<section id="research" class="homepage-section" aria-labelledby="research-title">
  <h2 id="research-title">Research &amp; Projects</h2>

  <article id="la-wildfires" class="homepage-project" aria-labelledby="la-wildfires-title">
    <figure class="homepage-project__figure">
      <a class="homepage-project__image homepage-project__image--cover" href="{{ '/images/projects/la-wildfires-nasa.jpg' | relative_url }}">
        <img src="{{ '/images/projects/la-wildfires-nasa.jpg' | relative_url }}" width="960" height="639" loading="lazy" decoding="async" alt="View the satellite image of smoke plumes from the Palisades and Eaton fires near Los Angeles">
      </a>
      <figcaption>Palisades and Eaton fires, 10 Jan 2025. <a href="https://science.nasa.gov/earth/earth-observatory/smoke-streams-from-palisades-and-eaton-fires-153813/">NASA Earth Observatory</a> image by Wanmei Liang, using MODIS data from NASA EOSDIS LANCE and GIBS/Worldview.</figcaption>
    </figure>
    <div>
      <span class="homepage-project__status homepage-project__status--review">Under Review</span>
      <h3 id="la-wildfires-title">Spatial Damage and Permit Entry after the 2025 Los Angeles Wildfires</h3>
      <p class="homepage-project__meta">MSc thesis defended on December 16, 2026 · Journal manuscript under review</p>
      <p>My MSc thesis examines residential damage in the Eaton and Palisades fires and the timing of first recorded permit applications after the Eaton Fire. It combines spatial and administrative data to study where severe damage coincides with limited early application activity. The journal extension focuses on comparable application milestones across city and county permit systems, with plans to test whether models transfer between the two fires.</p>
      <p><strong>MSc research:</strong> Data integration, spatial and time-to-entry analysis, and thesis writing. Advised by Daniele Oxoli and co-advised by Pan Hui.</p>
      <details class="homepage-project__reference">
        <summary>Full thesis title</summary>
        <p><cite>From Structure Loss to Early Rebuilding: Spatial Damage Disparities in the 2025 Los Angeles Fires and Permit Entry after the Eaton Fire</cite></p>
      </details>
    </div>
  </article>

  <article id="crop-residue-policy" class="homepage-project" aria-labelledby="crop-residue-policy-title">
    <figure class="homepage-project__figure">
      <a class="homepage-project__image" href="{{ '/images/projects/crop-residue-policy-equity.png' | relative_url }}">
        <img src="{{ '/images/projects/crop-residue-policy-equity.png' | relative_url }}" width="1200" height="1000" loading="lazy" decoding="async" alt="View the provincial map of policy equity concerns about crop-residue burning restrictions in China">
      </a>
      <figcaption>Spatial variation in policy equity concerns. Figure from the accepted manuscript.</figcaption>
    </figure>
    <div>
      <span class="homepage-project__status homepage-project__status--accepted">Published online</span>
      <h3 id="crop-residue-policy-title"><a href="https://www.sciencedirect.com/science/article/pii/S0195925526005007">Public Concerns about Crop-Residue Burning Restrictions in China</a></h3>
      <p class="homepage-project__meta"><cite>Environmental Impact Assessment Review</cite> · Vol. 123 (Feb 2027) · Second author</p>
      <p>This study examines geographic variation in concerns expressed online about China’s crop-residue burning restrictions. It connects policy discussions with local conditions to inform environmental governance.</p>
      <p><strong>My role:</strong> I collected, cleaned, and organized the data, supported the research throughout the project, and wrote the initial manuscript draft.</p>
      <details class="homepage-project__reference">
        <summary>Paper details</summary>
        <p><cite>Spatial Heterogeneity of Platform-Expressed Concerns about Environmental Policy Implementation: Evidence from China’s Crop-Residue Burning Restrictions</cite>. <cite>Environmental Impact Assessment Review</cite>, 123, 108826 (2027). <a href="https://doi.org/10.1016/j.eiar.2026.108826">DOI</a>.</p>
      </details>
    </div>
  </article>

  <article id="nyc-311" class="homepage-project" aria-labelledby="nyc-311-title">
    <figure class="homepage-project__figure">
      <a class="homepage-project__image" href="{{ '/images/projects/nyc-311-workflow.png' | relative_url }}" aria-label="View the full NYC 311 research workflow">
        <img src="{{ '/images/projects/nyc-311-shap.png' | relative_url }}" width="600" height="344" loading="lazy" decoding="async" alt="NYC maps of local SHAP contributions for Department of Buildings violation counts. The 300 m grid is on the left and the 1,000 m grid is on the right; each has its own color scale.">
      </a>
      <figcaption>Local SHAP for Department of Buildings violation counts at 300 m (left) and 1,000 m (right). Maps use separate color scales. <a href="{{ '/images/projects/nyc-311-workflow.png' | relative_url }}">View full workflow</a>.</figcaption>
    </figure>
    <div>
      <span class="homepage-project__status homepage-project__status--review">Under review</span>
      <h3 id="nyc-311-title">Predictive stability but explanatory sensitivity across urban grid resolutions: Evidence from NYC 311 service requests</h3>
      <p class="homepage-project__meta"><cite>Applied Geography</cite> · Collaborative research with Pu Zhang</p>
      <p>This study examines how 2018 NYC 311 service requests vary with urban conditions across 300 m and 1,000 m grids. We use spatial validation, XGBoost with SHAP, and residual diagnostics to compare what the models predict and how those predictions are explained at each scale.</p>
      <p><strong>My role:</strong> I prepared data and contributed to writing the manuscript.</p>
      <details class="homepage-project__reference">
        <summary>Authors and methods</summary>
        <p>Corresponding author: Pu Zhang. Co-authors: Jiaxun Jiang and Pan Hui.</p>
        <p>We log-transform the number of requests in each grid cell and model it using urban predictors. Spatial GroupKFold and repeated spatial holdouts test prediction across areas. SHAP and out-of-fold residual diagnostics help compare the models at the two resolutions.</p>
      </details>
    </div>
  </article>

  <article id="land-cover-toolbox" class="homepage-project" aria-labelledby="land-cover-toolbox-title">
    <figure class="homepage-project__figure">
      <a class="homepage-project__image" href="{{ '/images/projects/land-cover-forest-fraction.png' | relative_url }}">
        <img src="{{ '/images/projects/land-cover-forest-fraction.png' | relative_url }}" width="2424" height="1403" loading="lazy" decoding="async" alt="View the toolbox output map of mean CCI forest cover fraction around the Mediterranean from 1992 to 2022">
      </a>
      <figcaption>Mean CCI forest fraction around the Mediterranean, 1992–2022. Toolbox output.</figcaption>
    </figure>
    <div>
      <span class="homepage-project__status">Completed</span>
      <h3 id="land-cover-toolbox-title">Python Toolbox for Land-Cover Fractions and Forest Dynamics</h3>
      <p class="homepage-project__meta">With Xinchen Yu · Supervised by Daniele Oxoli</p>
      <p>We developed a Python toolbox to analyze CCI and GLC land-cover fractions over time. Reusable modules and demonstration notebooks support data loading, quality control, forest cover comparisons, regional summaries, and reproducible figures.</p>
    </div>
  </article>
</section>

<section id="news" class="homepage-section" aria-labelledby="news-title">
  <h2 id="news-title">🎉 News</h2>
  <ul class="homepage-news">
    <li>
      <time class="homepage-news__date" datetime="2026-12-16">Dec 16, 2026</time>
      <span>I successfully defended my thesis on the <a href="#la-wildfires">2025 Los Angeles wildfires</a> and received my MSc in Geoinformatics Engineering from Politecnico di Milano.</span>
    </li>
    <li>
      <time class="homepage-news__date" datetime="2026-11">Nov 2026</time>
      <span>Our <a href="https://www.sciencedirect.com/science/article/pii/S0195925526005007">paper on platform-expressed concerns about crop-residue burning restrictions</a> is now online in <cite>Environmental Impact Assessment Review</cite>.</span>
    </li>
    <li>
      <time class="homepage-news__date" datetime="2026-05">May 2026</time>
      <span>Started as a visiting student in Prof. Pan Hui’s MC² Lab at HKUST(GZ), working with <a href="https://pzhang.cn/">Pu Zhang</a>.</span>
    </li>
  </ul>
</section>
