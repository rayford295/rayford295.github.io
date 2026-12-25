---
permalink: /about/
layout: profile
title: "Yifan Yang"
excerpt: ""
author_profile: true
redirect_from:
  - /about.html
---

<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>{{ page.title }}</title>
  <!-- 如果你有全局的样式表，也一并加载： -->
  <!-- <link rel="stylesheet" href="/assets/css/main.css" /> -->

  <!-- 把你的局部 CSS 放到这里 -->
  <style>
    /* 每条记录的容器 */
    .item {
      display: flex;
      align-items: center;    /* ← 垂直居中 */
      margin-bottom: 0.6em;
    }
    /* logo 大小统一 */
    img.logo {
      width: 2.5em;
      height: 2.5em;
      object-fit: contain;
      vertical-align: middle;
      margin-right: 0.5em;
    }
    .item .text {
      line-height: 1.5;
    }

    .experience-timeline {
      position: relative;
      display: grid;
      gap: 2.1rem;
      margin: 1.5rem 0 0.5rem;
      padding: 0.35rem 0 0.15rem;
    }

    .experience-timeline::before {
      position: absolute;
      top: 1rem;
      bottom: 1rem;
      left: 2.3rem;
      width: 3px;
      border-radius: 999px;
      background: #e4e9ef;
      content: "";
    }

    .experience-entry {
      position: relative;
      z-index: 0;
      display: grid;
      grid-template-columns: 4.7rem minmax(0, 1fr);
      gap: 1.6rem;
      align-items: start;
    }

    .experience-logo-card {
      z-index: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 4.7rem;
      height: 4.7rem;
      padding: 0.45rem;
      border: 1px solid #e4e9ef;
      border-radius: 0.7rem;
      background: #fff;
      box-shadow: 0 3px 11px rgba(31, 41, 55, 0.12);
    }

    .experience-logo-card img {
      width: 100%;
      height: 100%;
      object-fit: contain;
    }

    .experience-content {
      padding-top: 0.1rem;
      line-height: 1.45;
    }

    .experience-date {
      margin: 0 0 0.2rem;
      color: #4b5563;
      font-size: 0.9em;
      font-weight: 600;
    }

    .experience-role {
      margin: 0;
      color: inherit;
      font-size: 1em;
      font-weight: 700;
    }

    .experience-summary {
      margin: 0.12rem 0 0;
      color: inherit;
      font-size: 0.94em;
    }

    .experience-organization {
      margin: 0.15rem 0 0;
      color: #1684dc;
      font-size: 0.96em;
      font-weight: 600;
    }

    .experience-organization a {
      color: inherit;
      text-decoration: none;
    }

    .experience-organization a:hover,
    .experience-organization a:focus-visible {
      text-decoration: underline;
    }

    [data-theme="dark"] .experience-timeline::before {
      background: #303746;
    }

    [data-theme="dark"] .experience-logo-card {
      border-color: #303746;
      background: #fff;
      box-shadow: 0 3px 11px rgba(0, 0, 0, 0.28);
    }

    [data-theme="dark"] .experience-date {
      color: #aab4c1;
    }

    @media (max-width: 640px) {
      .experience-timeline {
        gap: 1.7rem;
      }

      .experience-timeline::before {
        left: 1.7rem;
      }

      .experience-entry {
        grid-template-columns: 3.5rem minmax(0, 1fr);
        gap: 1rem;
      }

      .experience-logo-card {
        width: 3.5rem;
        height: 3.5rem;
        padding: 0.35rem;
      }
    }

    #presentation .presentation-timeline {
      list-style: none;
      margin: 0.9em 0 0 0;
      padding: 0;
    }

    #presentation .presentation-year {
      list-style: none;
      margin: 0 0 1.4rem;
      padding: 0;
    }

    #presentation .presentation-year-label {
      display: block;
      font-size: 1.12em;
      font-weight: 750;
      line-height: 1.3;
      margin-bottom: 0.55rem;
    }

    #presentation .presentation-items {
      list-style: disc;
      margin: 0;
      padding: 0 0 0 1.5rem;
    }

    #presentation .presentation-items > li {
      margin: 0 0 0.6rem;
      line-height: 1.55;
    }

    #presentation .presentation-items > li:last-child {
      margin-bottom: 0;
    }

    #presentation .presentation-subitems {
      list-style: square;
      margin: 0.35rem 0 0;
      padding-left: 1.3rem;
    }

    #presentation .presentation-subitems li {
      margin: 0.25rem 0;
    }

    #presentation .conference-footprint {
      margin-top: 1.75rem;
      padding-top: 1rem;
      border-top: 1px solid #e3e8ef;
    }

    #presentation .conference-footprint h3 {
      margin: 0 0 0.8rem;
      font-size: 0.98em;
      font-weight: 750;
      line-height: 1.3;
    }

    #presentation .conference-logo-wall {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 1rem 1.25rem;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    #presentation .conference-logo-wall li {
      margin: 0;
    }

    #presentation .conference-logo-link {
      display: block;
      text-decoration: none;
      color: #42484f;
    }

    #presentation .conference-logo-frame {
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 5.5rem;
      padding: 0.4rem;
      border-bottom: 1px solid #d8e0ea;
      transition: border-color 0.18s ease, transform 0.18s ease;
    }

    #presentation .conference-logo {
      display: block;
      width: 100%;
      max-width: 10rem;
      height: 5rem;
      object-fit: contain;
    }

    #presentation .conference-logo-caption {
      display: block;
      padding-top: 0.45rem;
      font-size: 0.82rem;
      font-weight: 700;
      line-height: 1.25;
      text-align: center;
    }

    #presentation .conference-years {
      display: block;
      margin-top: 0.1rem;
      color: #66717d;
      font-size: 0.74rem;
      font-weight: 650;
    }

    #presentation .conference-logo-link:hover .conference-logo-frame,
    #presentation .conference-logo-link:focus .conference-logo-frame {
      border-color: #91a8c0;
      transform: translateY(-2px);
    }

    #professional-societies .society-footprint {
      margin-top: 1.75rem;
      padding-top: 1rem;
      border-top: 1px solid #e3e8ef;
    }

    #professional-societies .society-footprint h3 {
      margin: 0 0 0.8rem;
      font-size: 0.98em;
      font-weight: 750;
      line-height: 1.3;
    }

    #professional-societies .society-logo-wall {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 1rem 1.25rem;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    #professional-societies .society-logo-wall li {
      margin: 0;
    }

    #professional-societies .society-logo-link {
      display: block;
      color: #42484f;
      text-decoration: none;
    }

    #professional-societies .society-logo-frame {
      display: flex;
      align-items: center;
      justify-content: center;
      min-height: 5.5rem;
      padding: 0.4rem;
      border-bottom: 1px solid #d8e0ea;
      transition: border-color 0.18s ease, transform 0.18s ease;
    }

    #professional-societies .society-logo {
      display: block;
      width: 100%;
      max-width: 10rem;
      height: 5rem;
      object-fit: contain;
    }

    #professional-societies .society-logo-caption {
      display: block;
      padding-top: 0.45rem;
      font-size: 0.78rem;
      font-weight: 700;
      line-height: 1.25;
      text-align: center;
    }

    #professional-societies .society-logo-link:hover .society-logo-frame,
    #professional-societies .society-logo-link:focus .society-logo-frame {
      border-color: #91a8c0;
      transform: translateY(-2px);
    }

    @media (max-width: 520px) {
      #presentation .conference-logo-wall {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 1rem;
      }

      #presentation .conference-logo-frame {
        min-height: 4.75rem;
      }

      #professional-societies .society-logo-wall {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 1rem;
      }

      #professional-societies .society-logo-frame {
        min-height: 4.75rem;
      }
    }

    .industry-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 16px;
      margin-top: 12px;
    }

    .industry-card {
      background: linear-gradient(180deg, #ffffff 0%, #f8fbff 100%);
      border: 1px solid #dbe7f3;
      border-radius: 14px;
      padding: 16px 18px;
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.06);
    }

    .industry-kicker {
      display: inline-block;
      font-size: 0.72em;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: #1d4ed8;
      background: #e0edff;
      border-radius: 999px;
      padding: 4px 10px;
      margin-bottom: 10px;
    }

    .industry-card h3 {
      margin: 0 0 8px 0;
      font-size: 1.05em;
      line-height: 1.35;
    }

    .industry-card p {
      margin: 0;
      color: #374151;
      line-height: 1.6;
      font-size: 0.95em;
    }

    .industry-links {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .industry-links a {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      font-size: 0.86em;
      font-weight: 600;
      color: #0f3d91;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 999px;
      padding: 6px 11px;
      transition: all 0.18s ease;
    }

    .industry-links a:hover {
      background: #eff6ff;
      border-color: #93c5fd;
      color: #1d4ed8;
    }

    .writing-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 16px;
      margin-top: 12px;
    }

    .writing-card {
      background: linear-gradient(180deg, #ffffff 0%, #fcfcff 100%);
      border: 1px solid #e5e7eb;
      border-radius: 14px;
      padding: 18px 20px;
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.05);
    }

    .writing-card-featured {
      border-color: #d8dffe;
      background: linear-gradient(180deg, #ffffff 0%, #f7f9ff 100%);
    }

    .writing-kicker {
      display: inline-block;
      font-size: 0.72em;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      color: #4338ca;
      background: #eef2ff;
      border-radius: 999px;
      padding: 4px 10px;
      margin-bottom: 10px;
    }

    .writing-card h3 {
      margin: 0 0 8px 0;
      font-size: 1.08em;
      line-height: 1.4;
    }

    .writing-card p {
      margin: 0;
      color: #374151;
      line-height: 1.65;
      font-size: 0.95em;
    }

    .writing-meta {
      margin-top: 12px;
      font-size: 0.84em;
      color: #6b7280;
    }

    .writing-links {
      margin-top: 14px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .writing-links a {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      font-size: 0.86em;
      font-weight: 600;
      color: #312e81;
      background: #ffffff;
      border: 1px solid #c7d2fe;
      border-radius: 999px;
      padding: 6px 11px;
      transition: all 0.18s ease;
    }

    .writing-links a:hover {
      background: #eef2ff;
      border-color: #a5b4fc;
      color: #4338ca;
    }

    /* Keep the visitor-map fallback inline so stale cached CSS still renders it. */
    .visitor-map-wrap {
      margin-top: 30px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      overflow: hidden;
    }

    .visitor-map-widgets {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 22px;
      width: 100%;
    }

    .visitor-map-widgets > div {
      width: min(100%, 420px);
      display: flex;
      justify-content: center;
    }

    /* The MapMyVisitors flat map renders an <a><img>; keep it responsive
       within its container without forcing dimensions. */
    .visitor-map-widgets > div img {
      max-width: 100%;
      height: auto;
    }

    /* Total pageviews sits on the map itself, in the bottom-right corner
       (MapMyVisitors puts its zoom buttons bottom-left, its title top-center). */
    /* No fit-content here: MapMyVisitors reads the container width once at
       load and freezes it inline, so the container must already be sized. */
    .visitor-map-widgets > .visitor-map-flat {
      position: relative;
    }

    .visitor-map-total {
      position: absolute;
      right: 8px;
      bottom: 8px;
      padding: 3px 9px;
      color: #fff;
      background: rgba(15, 35, 60, .38);
      border-radius: 4px;
      font: 700 12px/1.3 Arial, Helvetica, sans-serif;
      letter-spacing: .01em;
      pointer-events: none;
      white-space: nowrap;
    }

    .visitor-map-total[hidden] {
      display: none;
    }

    .visitor-map-fallback {
      width: min(100%, 420px);
      display: flex;
      align-items: center;
      gap: 14px;
      padding: 14px 16px;
      background: #ffffff;
      border: 1px solid #d8dee8;
      border-radius: 8px;
      box-shadow: 0 4px 14px rgba(15, 23, 42, .08);
      color: #2f3a4a;
    }

    .visitor-map-fallback[hidden] {
      display: none;
    }

    .visitor-map-fallback__map {
      flex: 0 0 116px;
      width: 116px;
      max-width: 34%;
      height: auto;
      fill: #dbeafe;
      stroke: #3b82f6;
      stroke-width: 3;
    }

    .visitor-map-fallback__map circle {
      fill: #ef4444;
      stroke: #ffffff;
      stroke-width: 2;
    }

    .visitor-map-fallback strong {
      display: block;
      color: #1f2937;
      font-size: .92rem;
      line-height: 1.25;
    }

    .visitor-map-fallback span {
      display: block;
      margin-top: 4px;
      color: #52525b;
      font-size: .82rem;
      line-height: 1.35;
    }

    @media (max-width: 520px) {
      .visitor-map-fallback {
        align-items: flex-start;
      }

      .visitor-map-fallback__map {
        flex-basis: 96px;
      }
    }

  </style>
</head>

<section id="about-me">
  <div class="job-market" style="border: 1px solid rgba(38,69,99,0.14); border-radius: 10px; background: #ffffff; box-shadow: 0 0.4rem 1.2rem rgba(37,56,78,0.08); padding: 14px 18px; margin: 0 0 1.4em; line-height: 1.6; color: #2a3d50;">
    <strong style="color: #1b6682; font-size: 1.05em;">Open to opportunities · Fall 2027</strong><br>
    I am seeking <strong>postdoctoral fellowships</strong> and <strong>industry R&amp;D roles</strong> in AI for Science, multimodal AI, and agentic systems, starting Fall 2027.
    My expertise spans multi-agent systems, vision-language models, and high-performance computing.
    Please feel free to reach out at <a href="mailto:yyf990925@gmail.com">yyf990925@gmail.com</a>.
  </div>

  <h2>🗨 About Me</h2>

  <div>
<p>
  I am <strong>Yifan Yang</strong>, a final-year Ph.D. candidate in the Department of Geography at
  <a href="https://www.tamu.edu" target="_blank" rel="noopener">Texas&nbsp;A&amp;M University</a>,
  advised by <a href="https://www.geoearlab.com/people" target="_blank" rel="noopener">Dr. Lei Zou</a>
  in the <a href="https://www.geoearlab.com" target="_blank" rel="noopener">Geospatial Exploration and Resolution (GEAR) Lab</a>.
  My research focuses on <strong>AI for Science</strong>. I want to bring AI from the world of bits to real problems in the world of atoms that have been beyond its reach.
  I build autonomous and accountable systems that reason from incomplete or conflicting observations, adapt to unfamiliar regions, and indicate when the evidence is insufficient.
  Disaster assessment is my current testbed. I combine satellite, drone, and street-view imagery to assess what changed and give decision-makers evidence they can inspect.
  My doctoral committee members are
  <a href="https://artsci.tamu.edu/geography/contact/profiles/heng-cai.html" target="_blank" rel="noopener">Dr. Heng Cai</a>,
  <a href="https://artsci.tamu.edu/geography/contact/profiles/andrew-klein.html" target="_blank" rel="noopener">Dr. Andrew Klein</a>, and
  <a href="https://vztu.github.io/" target="_blank" rel="noopener">Dr. Zhengzhong Tu</a>.
</p>

<p>
  I founded
  <a href="https://autogeoai4sci.github.io/" target="_blank" rel="noopener">AutonomousGeoAI4Science</a>,
  an open community hub for papers, tools, benchmarks, and collaboration, and I lead
  <a href="https://rayford-ai.com/" target="_blank" rel="noopener">Rayford AI Lab</a>,
  which gathers the projects, live demos, papers, and code from this work in one place.
</p>

    
    <p>
     Before starting my Ph.D. studies, I earned a master’s degree in Spatial Data Science from the 
     <a href="https://www.usc.edu" target="_blank" rel="noopener">University of Southern California</a>.  
     During my master’s, I worked with 
     <a href="https://dornsife.usc.edu/spatial/profile/john-p-wilson/" target="_blank" rel="noopener">Dr. John P. Wilson</a> on the 
     <a href="https://publicexchange.usc.edu/urban-trees-initiative/" target="_blank" rel="noopener">Urban Trees Initiative</a>, 
     where I explored geospatial approaches to urban sustainability.  
     Under the mentorship of 
     <a href="https://dornsife.usc.edu/spatial/profile/siqin-sisi-wang/" target="_blank" rel="noopener">Dr. Siqin Wang</a>,  
     I also completed a research internship at the 
     <a href="https://sdl.gis.harvard.edu/" target="_blank" rel="noopener">Spatial Data Lab, Harvard University</a>,  
     where I gained experience in applying AI to spatial data and working across disciplines.
     </p>

    <p>
      Prior to graduate school, I received a bachelor’s degree in Software Engineering from 
      <a href="https://www.hainanu.edu.cn/" target="_blank" rel="noopener">Hainan University</a> in China.
    </p>

<p>
  📄 <strong>Curriculum Vitae:</strong> 
  <a href="/resume/Yifan_Yang_CV.pdf" target="_blank">
    View CV
  </a>
  · <a href="/resume/Yifan_Yang_CV_zh.pdf" target="_blank" hreflang="zh-CN">中文简历</a>
  <span style="color:#6b7280; font-size:0.92em;">(last updated: December 24, 2026)</span>
</p>

<h3>Research Interests</h3>

<style>
  .ri-list { margin: 0 0 26px; padding-left: 1.4em; }
  .ri-list li { margin-bottom: 10px; line-height: 1.65; }
  .ri-list strong { color: #005fa3; font-style: italic; text-decoration: underline; text-underline-offset: 3px; }
  html[data-theme="dark"] .ri-list strong { color: #7cb8e8; }
</style>
<ul class="ri-list">
  <li>
    <strong>Multimodal Reasoning</strong>.
    Satellite and street-level observations reveal different signs of damage, and pre-event imagery helps establish what changed.
    I study how AI can combine these observations, account for disagreements, and infer missing baselines.
  </li>
  <li>
    <strong>Generalization Across Real-World Settings</strong>.
    I study how foundation models and task-specific models transfer across regions, hazards, and sensor types while accounting for local conditions.
    I evaluate whether generated images preserve the features that matter for assessing damage.
  </li>
  <li>
    <strong>Accountable AI Agents</strong>.
    I build agents that record their sources and analysis steps, communicate uncertainty, and abstain when the evidence is insufficient.
    The goal is to help people check a finding before using it to make a decision.
  </li>
  <li>
    <strong>Autonomous AI</strong>.
    I study how AI agents can plan multistep scientific tasks, use tools to carry them out, and revise their plans based on the results.
  </li>
</ul>

<figure style="text-align: center; margin: 30px 0 35px;">
  <img
    src="{{ '/images/ai-for-science-autonomous-ai.png' | relative_url }}"
    alt="AI for Science connects multimodal reasoning, generalization across settings, accountable AI agents, and autonomous AI. Autonomous agents plan, use tools, check results, and revise their plans."
    style="max-width: 900px; width: 100%; height: auto; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.2);"
  >
</figure>

<p style="margin-bottom: 10px;"><strong>Keywords:</strong></p>
<div style="display:flex; flex-wrap:wrap; gap:10px; margin-bottom:10px;">
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:ai4science" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">AI for Science</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:generative_ai" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">Generative AI</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:agentic_ai" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">Agentic AI</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:multimodal_learning" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">Multimodal Learning</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:responsible_ai" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">Responsible AI</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:disaster_resilience" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">Disaster Resilience</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:geoai" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">GeoAI</span>
  </a>
  <a href="https://scholar.google.com/citations?view_op=search_authors&amp;hl=en&amp;mauthors=label:giscience" target="_blank" rel="noopener" style="text-decoration:none;" title="Google Scholar label">
    <span style="display:inline-block; padding:5px 14px; border-radius:999px; background:#eef4fb; color:#005fa3; border:1px solid #cfe0f1; font-size:0.92em; font-weight:500;">GIScience</span>
  </a>
</div>



  </div>


</section>

<section id="news">
  <h2>📰 News</h2>

  <div class="news-container">

<div class="news-item">
  <div class="news-date">Dec 2026</div>
  <div class="news-text">
    Our co-authored paper <strong>“Sparse-to-dense imputation of hyperlocal PM2.5 with geospatial foundation model embeddings and state-space spatial learning”</strong>
    has been accepted for publication in the <em>International Journal of Geographical Information Science</em>.
    DOI: <a href="https://doi.org/10.1080/13658816.2026.2785417">10.1080/13658816.2026.2785417</a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Nov 2026</div>
  <div class="news-text">
    Three of my submissions were selected as <strong>finalists</strong> at
    <a href="https://gisday.tamu.edu/" target="_blank" rel="noopener"><strong>Texas A&amp;M GIS Day 2026</strong></a>:
    the oral presentation and the poster <strong>“RAY (Resilience Assistant for You): An Accountable GeoAI Agent for Place-Based Disaster Intelligence”</strong>
    in the Graduate Student Research and Student Poster competitions, and the poster
    <strong>“GATES: A Geothermal Acceptance Tracking and Evaluation System Using Multi-Source Social Sensing”</strong>
    in the Student Poster competition. Presenting on <strong>November 17, 2026</strong>, Memorial Student Center, College Station, Texas.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Nov 2026</div>
  <div class="news-text">
    On <strong>November 13, 2026</strong>, I passed my <strong>dissertation proposal defense</strong>,
    <strong>“Advancing GeoAI for Disaster Resilience: From Damage Assessment to Insightful Decision Support”</strong>,
    and am now officially a <strong>Ph.D. candidate</strong>.
    Many thanks to my committee: Dr. Lei Zou (Chair), Dr. Heng Cai, Dr. Andrew Klein, and Dr. Zhengzhong Tu.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Nov 2026</div>
  <div class="news-text">
    Our co-authored paper <strong>“Monitoring Urban Traffic Dynamics at High Spatiotemporal Resolution Using Distributed Acoustic Sensing and Deep Learning”</strong>
    has been accepted for publication in the <em>Journal of Transport Geography</em>.
    DOI: <a href="https://doi.org/10.1016/j.jtrangeo.2026.104901">10.1016/j.jtrangeo.2026.104901</a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Oct 2026</div>
  <div class="news-text">
    Our co-authored paper <strong>“GeoProbe: Layer-wise Probing of Core Geospatial Concepts in Large Language Models”</strong>
    has been accepted for publication in the <em>International Journal of Geographical Information Science</em>.
    DOI: <a href="https://doi.org/10.1080/13658816.2026.2756583">10.1080/13658816.2026.2756583</a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Oct 2026</div>
  <div class="news-text">
    Serving as the <strong>Student Co-Lead</strong> of the
    <a href="https://gisersym.github.io/2027/" target="_blank" rel="noopener"><strong>AAG Symposium on GIScience for Human Experience and Responsibility (GISER 2027)</strong></a>,
    held at the <strong>AAG Annual Meeting 2027</strong> in New York, NY, <strong>February 8–12, 2027</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Oct 2026</div>
  <div class="news-text">
    Selected for a <strong>$500 Travel Award</strong> to attend the <strong>34th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems (SIGSPATIAL 2026)</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Oct 2026</div>
  <div class="news-text">
    Our co-authored paper <strong>“Modeling Hospital Visitation Flows Through Distance-Attractiveness Tradeoffs: Integrating Human Mobility, Hospital Attributes, and Socioeconomic Context”</strong>
    has been accepted and is now available online in <a href="https://onlinelibrary.wiley.com/doi/epdf/10.1111/tgis.70432" target="_blank" rel="noopener"><em>Transactions in GIS</em></a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Oct 2026</div>
  <div class="news-text">
    Our co-authored paper <strong>“Debris-Cast: A Two-Stage Machine Learning Framework for Hurricane Debris Prediction Using Multi-Source Geospatial Data”</strong>
    is now available online in the <a href="https://www.sciencedirect.com/science/article/pii/S2212420926004826" target="_blank" rel="noopener"><em>International Journal of Disaster Risk Reduction</em></a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Sep 2026</div>
  <div class="news-text">
    My paper <strong>“When Satellite and Street Views Disagree: Cross-View Complementarity in Disaster Damage Assessment”</strong>
    (with Lei Zou) has been accepted to the <a href="https://geosearch-workshop.github.io/geosearch2026/" target="_blank" rel="noopener"><strong>GeoSearch’26 Workshop</strong></a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Sep 2026</div>
  <div class="news-text">
    Honored to serve as the <strong>Student Director</strong> on the newly elected Board of Directors of the
    <a href="https://www.aag.org/groups/geographic-information-science-and-systems/" target="_blank" rel="noopener"><strong>AAG Geographic Information Science and Systems (GISS) Specialty Group</strong></a>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Sep 2026</div>
  <div class="news-text">
    Our abstract <strong>“GATES: A Geothermal Acceptance Tracking and Evaluation System Using Multi-Source Social Sensing”</strong>
    has been accepted for an oral/poster presentation at the <strong>10th Annual Texas A&amp;M Conference on Energy</strong>
    in College Station, Texas, on <strong>September 25, 2026</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Sep 2026</div>
  <div class="news-text">
    Our poster <strong>“Optimizing HPC Performance for CDC-Based Storage and Reconstruction of High-Resolution Imagery”</strong>
    has been accepted to the <a href="https://sc26.supercomputing.org/program/posters" target="_blank" rel="noopener"><strong>SC26 Poster Session</strong></a>
    (Chicago, November 2026), from my time as a Student Researcher at the
    <a href="https://idrt.tamu.edu/" target="_blank" rel="noopener"><strong>Institute for a Disaster Resilient Texas (IDRT), Texas A&amp;M University</strong></a>.
    It will be on display on <strong>Tuesday, November 17, 2026</strong> (10:00 AM&ndash;5:00 PM CST, North Pre-Function)
    [<a href="https://sc26.conference-program.com/presentation/?id=rpost101&amp;sess=sess313" target="_blank" rel="noopener">Program</a>]
    [<a href="https://rayford295.github.io/drone-compression-hpc/" target="_blank" rel="noopener">Project Page</a>].
  </div>
</div>

<div class="news-item">
  <div class="news-date">Sep 2026</div>
  <div class="news-text">
    Honored to serve on the <strong>Program Committee</strong> of
    <a href="https://geosearch-workshop.github.io/geosearch2026/" target="_blank" rel="noopener"><strong>GeoSearch 2026</strong></a>,
    the <strong>5th ACM SIGSPATIAL International Workshop on Searching and Mining Large Collections of Geospatial Data</strong>,
    held in conjunction with <strong>ACM SIGSPATIAL 2026</strong> on <strong>November 3, 2026</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Aug 2026</div>
  <div class="news-text">
    Honored to be selected as a <strong>Communications Fellow</strong> for the
    <a href="/assets/GeoSAT_Certificate_Yifan_Yang.pdf" target="_blank" rel="noopener"><strong>GeoSAT Student Fellowship Program</strong></a>
    for the 2026–2027 academic year.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Aug 2026</div>
  <div class="news-text">
    Honored to receive the <strong>2026 Geography Graduate Student Enhancement Scholarship</strong> from the <strong>Department of Geography, Texas A&amp;M University</strong>,
    with <strong>$1,111</strong> in scholarship support. I am grateful to the department for supporting my graduate research and academic development.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Aug 2026</div>
  <div class="news-text">
    Thrilled to share that our paper <strong>“RAPID: A Reproducible Multi-Agent Pipeline for Interpretable Disaster Damage Assessment from Satellite and Street-View Imagery”</strong>
    has been accepted as a <a href="https://sigspatial2026.sigspatial.org/application-accepted/" target="_blank" rel="noopener"><strong>full Applications Track paper</strong></a> at the <strong>34th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems (SIGSPATIAL 2026)</strong> after a highly competitive review process. Huge thanks to my collaborators, mentors, and the SIGSPATIAL reviewers.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Aug 2026</div>
  <div class="news-text">
    Excited to share that our short paper <strong>“BEACON: Behavioral and Semantic Enrichment of AlphaEarth Embeddings through Tri-Modal Contrastive Learning”</strong>
    has been accepted as a <a href="https://sigspatial2026.sigspatial.org/short-paper-accepted/" target="_blank" rel="noopener"><strong>short paper</strong></a> at <strong>ACM SIGSPATIAL 2026</strong>.
    Congratulations to Hao Tian and Heng Cai, and many thanks to the SIGSPATIAL reviewers.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Jul 2026</div>
  <div class="news-text">
    Honored to receive the <a href="https://cartogis.org/awards/students/" target="_blank" rel="noopener"><strong>2026 Cartography and Geographic Information Society (CaGIS) Doctoral Scholarship Award</strong></a>
    with <strong>$1,000</strong> in scholarship support. I am grateful to the CaGIS Scholarship Committee for recognizing my
    academic achievements and research contributions to cartography and geographic information science.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Jul 2026</div>
  <div class="news-text">
    The <a href="https://cartogis.org/conferences/cagis2026/program/" target="_blank" rel="noopener">
      <strong>CaGIS 2026 Conference program</strong>
    </a>
    lists our paper <strong>“RAPIDMap: Rapid multi-Agent Pipeline for Interpretable Disaster Mapping from Satellite and Street-view Imagery”</strong>
    in <strong>Session 1B: GeoAI, Disaster Mapping, and Hydrography (Research)</strong>,
    scheduled for <strong>Tuesday, September 8, 2026, 2:00 pm</strong> in <strong>Rooms 352/353</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Jun 2026</div>
  <div class="news-text">
    On <strong>June 24, 2026</strong>, I passed my <strong>preliminary examination</strong>.
    The date made the milestone especially meaningful: it is both Lionel Messi's birthday and
    <a href="https://artsci.tamu.edu/geography/contact/profiles/heng-cai.html" target="_blank" rel="noopener">
      <strong>Dr. Heng Cai</strong>
    </a>'s birthday. In the most Ph.D. way possible, I advanced from Ph.D. student to, somehow,
    still <strong>Ph.D. student</strong>.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Jun 2026</div>
  <div class="news-text">
    Heading to the <a href="https://stds.stcenter.net/index.php/resources/" target="_blank" rel="noopener">
      <strong>2026 Symposium on Spatiotemporal Data Science</strong>
    </a>
    (August 7–8, 2026, Virginia Tech Academic Building One, Alexandria, VA): organizing the session
    <strong>“Spatiotemporal AI for Urban and Environmental Intelligence: Sensing, Inference, and Human-Centered Applications,”</strong>
    and presenting an accepted onsite oral talk,
    <strong>“Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models.”</strong>
  </div>
</div>

<div class="news-item">
  <div class="news-date">May 2026</div>
  <div class="news-text">
    The <strong>IGARSS 2026</strong> technical program scheduled our paper
    <a href="https://2026.ieeeigarss.org/view_paper.php?PaperNum=2585&amp;SessionID=1704" target="_blank" rel="noopener">
      <strong>“Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models”</strong>
    </a>
    as <strong>Paper TH3.R6.4</strong> in Session <strong>TH3.R6</strong>,
    with presentation time <strong>Thursday, August 13, 2026, 14:30–14:45</strong>
    in Washington, D.C.
  </div>
</div>

<div class="news-item">
  <div class="news-date">May 2026</div>
  <div class="news-text">
    Received the <strong>Selected Travel Award</strong> for attending
    <a href="https://i-guide.io/summer-school/summer-school-2026/" target="_blank" rel="noopener">
      <strong>I-GUIDE Summer School 2026: Spatial AI &amp; Convergence Science</strong>
    </a>
    at the <strong>University of Illinois, Urbana-Champaign</strong> (July 13–17, 2026),
    an NSF-supported summer school.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Apr 2026</div>
  <div class="news-text">
    Received an <strong>IEEE GRSS Travel Grant</strong> to support my attendance and paper presentation at <strong>IGARSS 2026</strong> in Washington, D.C., with <strong>US $500</strong> in conference travel funding.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Apr 2026</div>
  <div class="news-text">
    Featured by <strong>Mosaic</strong> in the article 
    <a href="https://www.mosaic51.com/featured/how-texas-am-is-pioneering-damage-assessment-using-mosaic-imagery-from-hurricane-milton/" target="_blank" rel="noopener">
      <strong>“How Texas A&amp;M is Pioneering Damage Assessment Using Mosaic Imagery from Hurricane Milton”</strong>
    </a>, 
    highlighting how I use AI and before-and-after street-view imagery to assess disaster damage at street level.
  </div>
</div>

<div class="news-item">
  <div class="news-date">Mar 2026</div>
  <div class="news-text">
    Our paper <strong>“Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models”</strong> 
    has been <strong>accepted</strong> for presentation at <strong>IGARSS 2026</strong>.
  </div>
</div>

  <div class="news-item">
  <div class="news-date">Mar 2026</div>
  <div class="news-text">
    Received the <strong>2026 AAG-IGIF Scholarship Award</strong> from the 
    <strong>AAG International Geographic Information Fund (IGIF)</strong>, and was awarded 
    <strong>2nd Place</strong> in the <strong>2026 AAG-GISSG Student Honors Paper Competition</strong>, 
    recognizing contributions to AI for disaster assessment and spatial reasoning.
  </div>
</div>
    
    <div class="news-item">
     <div class="news-date">Mar 2026</div>
     <div class="news-text">
    Invited by <strong>Niantic Spatial</strong> to visit its San Francisco office for an 
    academic exchange on <strong>multimodal AI, spatial reasoning, and disaster analytics</strong>,
    with discussions focused on bridging academic research and large-scale spatial systems in industry.
    <a href="/images/niantic.png" target="_blank" rel="noopener">[Invitation Letter]</a>
      </div>
    </div>

    <div class="news-item">
      <div class="news-date">Mar 2026</div>
      <div class="news-text">
        Will attend the 
        <strong>American Association of Geographers (AAG) Annual Meeting 2026</strong> 
        in San Francisco and participate in multiple GeoAI and GIScience sessions.
      </div>
    </div>

    <div class="news-item">
      <div class="news-date">Mar 2026</div>
      <div class="news-text">
        Organized the TAMU Data Science Ambassador seminar 
        <strong>“From Signals to Society: Data Science for Understanding the Earth and Human Dynamics”</strong> 
        at Texas A&M University.
        <a href="https://tamids.tamu.edu/event/from-signals-to-society-data-science-for-understanding-the-earth-and-human-dynamics/" target="_blank">
          [Event Link]
        </a>
      </div>
    </div>

  </div>
</section>

<section id="educations">
  <h2>📖 Educations</h2>

  <div class="experience-timeline" aria-label="Education history">
    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/tamu_logo.webp" alt="Texas A&amp;M University logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Aug. 2024 – Present</p>
        <p class="experience-role">Ph.D. Candidate in Geography (GeoAI)</p>
        <p class="experience-summary">Advisor: Prof. Lei Zou, GEAR Lab.</p>
        <p class="experience-organization">Texas A&amp;M University</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/USC-Logo-cropped.png" alt="University of Southern California logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Aug. 2022 – May 2024</p>
        <p class="experience-role">M.S. in Spatial Data Science</p>
        <p class="experience-summary">Advisors: Prof. John Wilson and Prof. Siqin Wang.</p>
        <p class="experience-organization">University of Southern California</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/hainan_logo.jpeg" alt="Hainan University logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Aug. 2018 – May 2022</p>
        <p class="experience-role">B.S. in Software Engineering</p>
        <p class="experience-summary">Advisors: Prof. Jieren Cheng and Prof. Qi Qi.</p>
        <p class="experience-organization">Hainan University</p>
      </div>
    </article>
  </div>
</section>

<section id="experiences">
  <h2>💻 Experiences</h2>

  <div class="experience-timeline" aria-label="Experience history">
    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/autogeoai.png" alt="Autonomous GeoAI4Science logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Jan. 2026 – Present</p>
        <p class="experience-role">Founder</p>
        <p class="experience-summary">An open research initiative advancing autonomous AI agents for scientific discovery with geospatial data.</p>
        <p class="experience-organization"><a href="https://autogeoai4sci.github.io/" target="_blank" rel="noopener noreferrer">Autonomous GeoAI4Science</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/gearlab_logo.png" alt="GEAR Lab logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Jan. 2025 – Present</p>
        <p class="experience-role">Graduate Research Assistant</p>
        <p class="experience-summary">Advisor: Prof. Lei Zou, GEAR Lab.</p>
        <p class="experience-organization">Texas A&amp;M University</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/iguide_logo.png" alt="I-GUIDE logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Jul. 2026</p>
        <p class="experience-role">Student Researcher</p>
        <p class="experience-summary">
          Spatial AI &amp; Convergence Science (NSF I-GUIDE). <a href="https://github.com/rayford295/vgi-spatial-bias" target="_blank" rel="noopener noreferrer">Project repository</a>. <a href="/assets/I-GUIDE_Certificate_Yifan_Yang.pdf" target="_blank" rel="noopener noreferrer">Certificate of Achievement</a>.
        </p>
        <p class="experience-organization"><a href="https://i-guide.io/summer-school/summer-school-2026/summer-school-2026-agenda/" target="_blank" rel="noopener noreferrer">I-GUIDE Summer School 2026, University of Illinois Urbana-Champaign</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/idrt_logo.png?v=2" alt="IDRT logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Apr. 2026 – Aug. 2026</p>
        <p class="experience-role">Student Researcher</p>
        <p class="experience-summary">Advisor: <a href="https://scholar.google.com/citations?user=KQAEqFgAAAAJ&amp;hl=zh-CN&amp;oi=ao" target="_blank" rel="noopener noreferrer">Dr. Jooho Kim</a>.</p>
        <p class="experience-organization"><a href="https://idrt.tamu.edu/" target="_blank" rel="noopener noreferrer">Institute for a Disaster Resilient Texas (IDRT), Texas A&amp;M University</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/harvard_logo.webp" alt="Harvard University logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Mar. 2025 – Aug. 2025</p>
        <p class="experience-role">Spatial Data Lab Research Intern</p>
        <p class="experience-summary">Center for Geographic Analysis. Mentor: Dr. Siqin Wang. <a href="images/Harvard sds.png" target="_blank" rel="noopener">Certificate of Completion</a>.</p>
        <p class="experience-organization">Harvard University</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/USC-Logo-cropped.png" alt="University of Southern California logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Sept. 2023 – Apr. 2024</p>
        <p class="experience-role">Master Student Researcher</p>
        <p class="experience-summary"><a href="https://storymaps.arcgis.com/stories/7f5c570fa0ff4d2eb918f933d869a2d6" target="_blank" rel="noopener">Urban Tree Shade Model</a>. Advisors: Prof. John Wilson, Prof. Yi Qi, and Beau MacDonald.</p>
        <p class="experience-organization">Spatial Sciences Institute, University of Southern California</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/vitally.png" alt="Vitally AI logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Feb. 2023 – May 2023</p>
        <p class="experience-role">Data Engineering and AI Model Fine-tuning Intern</p>
        <p class="experience-summary">Industry internship in generative AI.</p>
        <p class="experience-organization"><a href="https://app.vitally-ai.com/" target="_blank" rel="noopener noreferrer">Vitally AI</a></p>
      </div>
    </article>
  </div>
</section>

<section id="teaching">
  <h2>🖥 Teaching</h2>

  <div class="experience-timeline" aria-label="Teaching history">
    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/tamu_logo.webp" alt="Texas A&amp;M University logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">Aug. 2024 – Dec. 2024</p>
        <p class="experience-role">Graduate Teaching Assistant</p>
        <p class="experience-summary">GEOG 232 · Lab sections 501, 502, and 505.</p>
        <p class="experience-organization">Texas A&amp;M University</p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/tamu_logo.webp" alt="Texas A&amp;M University logo">
      </div>
      <div class="experience-content">
        <p class="experience-date">2025 – 2026</p>
        <p class="experience-role">Guest Lecturer</p>
        <ul class="teaching-course-list">
          <li>GEOG 475: Advanced GIS, Spring 2026 — Geographically Weighted Regression (GWR)
            <a href="https://github.com/rayford295/Tutorial_Geographically-Weighted-Regression" target="_blank" rel="noopener" aria-label="Open the GEOG 475 tutorial">💻</a>
          </li>
          <li>GEOG 659: GeoDatabase, Fall 2025 — Spatial Query Lab: Interactive Spatial SQL &amp; PostGIS
            <a href="https://github.com/rayford295/Tutorial_SpatialQueryLab" target="_blank" rel="noopener" aria-label="Open the GEOG 659 tutorial">💻</a>
          </li>
          <li>GEOG 476: GIS Practicum, Spring 2026 — Git, GitHub &amp; Personal Websites for GIS Researchers
            <a href="https://github.com/rayford295/Tutorial_Github4GIS" target="_blank" rel="noopener" aria-label="Open the GEOG 476 tutorial">💻</a>
          </li>
        </ul>
        <p class="experience-organization">Texas A&amp;M University</p>
      </div>
    </article>
  </div>
</section>

<section id="publications">
  <h2>📕 Selected Publications</h2>
  <p style="font-size: 0.95em; color: #6b7280; margin-top: -6px; margin-bottom: 18px;">
    <em>I do not really have a single representative work; I love all of my papers as first or corresponding author equally, because each of them records a part of my growth.</em>
    For a complete list of my publications, please visit my
    <a href="https://scholar.google.com/citations?user=B-fiSHwAAAAJ" target="_blank" rel="noopener">Google Scholar profile</a>.
    <sup>&dagger;</sup> denotes corresponding author.
  </p>

  <div class="publication-filters" role="group" aria-label="Filter selected publications by degree stage">
    <span class="publication-filters__label">Browse by stage</span>
    <button class="publication-filter is-active" type="button" data-stage-filter="all" aria-pressed="true">All</button>
    <button class="publication-filter publication-filter--phd" type="button" data-stage-filter="phd" aria-pressed="false" title="Texas A&amp;M University · Aug. 2024 – Present"><span class="stage-dot"></span>Ph.D. period</button>
    <button class="publication-filter publication-filter--ms" type="button" data-stage-filter="ms" aria-pressed="false" title="University of Southern California · Aug. 2022 – May 2024"><span class="stage-dot"></span>M.S. period</button>
  </div>

  <div class="publication-filters publication-filters--tight" role="group" aria-label="Filter selected publications by year">
    <span class="publication-filters__label">Browse by year</span>
    <button class="publication-filter is-active" type="button" data-publication-filter="all" aria-pressed="true">All</button>
    <button class="publication-filter" type="button" data-publication-filter="2026" aria-pressed="false">2026</button>
    <button class="publication-filter" type="button" data-publication-filter="2025" aria-pressed="false">2025</button>
    <button class="publication-filter" type="button" data-publication-filter="2024" aria-pressed="false">2024</button>
  </div>

  <!-- PrepStreet Paper (preprint) -->
  <div class="paper-box" data-publication-year="2026" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Preprint</div>
      <img src="images/prepstreet_framework.png" alt="PrepStreet framework: multimodal pre-event inputs, A Predict, B Generate, C Integrate" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://arxiv.org/abs/2612.00626"
         target="_blank" rel="noopener">
        Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou, Hao Tian, Wenjing Gong.<br>
      <em>arXiv</em>, 2026. <a class="paper-venue-url" href="https://arxiv.org/abs/2612.00626" target="_blank" rel="noopener">https://arxiv.org/abs/2612.00626</a>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2612.00626"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://rayford295.github.io/PrepStreet/"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Demo</a>

        <a href="https://github.com/rayford295/PrepStreet"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- CrossViewGate GeoSearch Paper -->
  <div class="paper-box" data-publication-year="2026" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Conference Proceedings</div>
      <img src="images/crossviewgate_pipeline.png" alt="CrossViewGate overview: street and overhead models, conflict cases, linear fusion gate, gated prediction and conflict-density map" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://dl.acm.org/doi/10.1145/3849732.3857333"
         target="_blank" rel="noopener">
        When Satellite and Street Views Disagree: Cross-View Complementarity in Disaster Damage Assessment
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou.<br>
      <em>Proceedings of the 5th ACM SIGSPATIAL International Workshop on Searching and Mining Large Collections of Geospatial Data (GeoSearch '26)</em>, November 3–6, 2026, Riverside, CA, USA. ACM, New York, NY, USA, 4 pages, doi: <a class="doi-inline" href="https://doi.org/10.1145/3849732.3857333" target="_blank" rel="noopener">10.1145/3849732.3857333</a>. <span class="paper-honor">Oral</span>

      <div class="paper-links">
        <a href="https://dl.acm.org/doi/10.1145/3849732.3857333"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://geosearch-workshop.github.io/geosearch2026/"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Conference</a>

        <a href="https://doi.org/10.1145/3849732.3857333"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

        <a href="https://github.com/rayford295/CrossViewGate"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- RAPID Paper -->
  <div class="paper-box" data-publication-year="2026" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Conference Proceedings</div>
      <img src="images/rapid_framework.png" alt="RAPID Framework" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://doi.org/10.1145/3841645.3843346"
         target="_blank" rel="noopener">
        RAPID: A Reproducible Multi-Agent Pipeline for Interpretable Disaster Damage Assessment from Satellite and Street-View Imagery
      </a>
      <strong>Yang, Yifan</strong>, Wenjing Gong, Kaili Zhang, Lei Zou, Zhengzhong Tu, Hao Li, Zongrong Li, Xinyue Ye.<br>
      <em>Proceedings of the 34th ACM SIGSPATIAL International Conference on Advances in Geographic Information Systems (SIGSPATIAL '26)</em>, November 3–6, 2026, Riverside, CA, USA. ACM, New York, NY, USA, 12 pages, doi: <a class="doi-inline" href="https://doi.org/10.1145/3841645.3843346" target="_blank" rel="noopener">10.1145/3841645.3843346</a>. <span class="paper-honor">Oral</span>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2606.21819"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://sigspatial2026.sigspatial.org/application-accepted/"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Conference</a>

        <a href="https://doi.org/10.1145/3841645.3843346"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

        <a href="https://github.com/rayford295/RAPID"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- MERIDIAN / Yi Town paper (with Jingyi) -->
  <div class="paper-box" data-publication-year="2026" data-stage="personal">
    <div class="paper-box-image">
      <div class="badge">Preprint</div>
      <img src="images/meridian_yi_town.png" alt="Yi Town: Jingyi and Yifan by the fountain with the guide Rayford and the cats Coffee and Duoduo, houses 6, 7 and 9 below" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://arxiv.org/abs/2610.41776"
         target="_blank" rel="noopener">
        MERIDIAN: Memory-Encoded Rituals for Intimacy across Distance in an Interactive, Asynchronous Neighbourhood
      </a>
      Jingyi Chen, <strong>Yang, Yifan</strong><sup>&dagger;</sup>.<br>
      <em>arXiv</em>, 2026. <a class="paper-venue-url" href="https://arxiv.org/abs/2610.41776" target="_blank" rel="noopener">https://arxiv.org/abs/2610.41776</a>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2610.41776"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://jingyifan.love/"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-gamepad" aria-hidden="true"></i>Play</a>

        <a href="https://github.com/rayford295/yi-town"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- RAPIDMap CaGIS Abstract -->
  <div class="paper-box" data-publication-year="2026" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Conference Proceedings</div>
      <img src="images/rapidmap_cagis.png" alt="RAPIDMap disaster mapping results" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://cartogis.org/docs/conferences/CaGIS_2026/abstracts/research/Yang_and_Zou_research_abstract_CaGIS_2026.pdf"
         target="_blank" rel="noopener">
        RAPIDMap: Rapid Multi-Agent Pipeline for Interpretable Disaster Mapping from Satellite and Street-view Imagery
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou.<br>
      <em>CaGIS Conference 2026</em>, September 8–11, 2026, St. Louis, MO, USA. <span class="paper-honor">Oral</span>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2609.00046"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-align-left" aria-hidden="true"></i>Abstract</a>

        <a href="https://cartogis.org/conferences/cagis2026/"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Conference</a>

        <a href="https://cartogis.org/docs/conferences/CaGIS_2026/abstracts/research/Yang_and_Zou_research_abstract_CaGIS_2026.pdf"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-pdf" aria-hidden="true"></i>PDF</a>

        <a href="https://github.com/rayford295/RAPID"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- Satellite-to-Street Paper -->
<style>
  .paper-box-text a.doi-inline,
  .paper-box-text a.doi-inline:hover { color: inherit; text-decoration: none; }
  .paper-box-text .paper-honor { color: #e0201b; font-weight: 600; }
</style>
<div class="paper-box" data-publication-year="2026" data-stage="phd">
  <div class="paper-box-image">
    <div class="badge">Conference Proceedings</div>
    <img src="images/3rd_RS2SVI.png" alt="Satellite-to-Street Framework" width="75%">
  </div>
  <div class="paper-box-text">
    <a href="https://ieeexplore.ieee.org/document/11730816"
       target="_blank" rel="noopener">
      Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models
    </a>
    <strong>Yang, Yifan</strong>, Lei Zou, Wendy Jepson. <br>
    <em>IGARSS 2026 – 2026 IEEE International Geoscience and Remote Sensing Symposium</em>, Washington, DC, USA, 2026, pp. 1764–1768, doi: <a class="doi-inline" href="https://doi.org/10.1109/IGARSS60577.2026.11730816" target="_blank" rel="noopener">10.1109/IGARSS60577.2026.11730816</a>. <span class="paper-honor">Oral</span> <br>

    <div class="paper-links">
      <a href="https://ieeexplore.ieee.org/document/11730816"
         target="_blank" rel="noopener"
         class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

      <a href="https://2026.ieeeigarss.org/view_paper.php?PaperNum=2585&SessionID=1704"
         target="_blank" rel="noopener"
         class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Conference</a>

      <a href="https://doi.org/10.1109/IGARSS60577.2026.11730816"
         target="_blank" rel="noopener"
         class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

      <a href="https://github.com/rayford295/Sat2Street-DisasterGen"
         target="_blank" rel="noopener"
         class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
    </div>
  </div>
</div>

  <!-- DamageArbiter Paper(preprint)-->
  <div class="paper-box" data-publication-year="2026" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Preprint</div>
      <img src="images/2nd_disasterclip.png" alt="DamageArbiter Framework" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://arxiv.org/abs/2603.14837"
         target="_blank" rel="noopener">
        DamageArbiter: A Multimodal Arbitration Framework for Disaster Damage Assessment from Street-View Imagery
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou, Wenjing Gong, Kani Fu, Zongrong Li, Siqin Wang, Bing Zhou, Heng Cai, Hao Tian.<br>
      <em>arXiv</em>, 2026. <a class="paper-venue-url" href="https://arxiv.org/abs/2603.14837" target="_blank" rel="noopener">https://arxiv.org/abs/2603.14837</a><br>
      <span class="paper-honor">
        🏆 2nd Place — AAG GIS Specialty Group (GISSG) Student Honors Paper Competition, 2026
      </span>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2603.14837"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://github.com/rayford295/DamageArbiter"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- ICC Conference Abstract -->
  <div class="paper-box" data-publication-year="2025" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Conference Proceedings</div>
      <img src="images/disasterVLP.png" alt="DisasterVLP Conference Abstract" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://doi.org/10.5194/ica-abs-10-310-2025"
         target="_blank" rel="noopener">
        Perceiving Multidimensional Disaster Damages from Street-View Images Using Visual-Language Models
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou. <br>
      <em>Abstracts of the International Cartographic Association</em>, Volume 10, 310, 2025, doi: <a class="doi-inline" href="https://doi.org/10.5194/ica-abs-10-310-2025" target="_blank" rel="noopener">10.5194/ica-abs-10-310-2025</a>. <br>
      <span class="paper-honor">
        🏆 Best Student Paper Award — ICC 2025, Vancouver, Canada
      </span>

      <div class="paper-links">
        <a href="https://doi.org/10.5194/ica-abs-10-310-2025"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-align-left" aria-hidden="true"></i>Abstract</a>

        <a href="https://doi.org/10.5194/ica-abs-10-310-2025"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

        <a href="https://github.com/rayford295/DisasterVLP"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- CEUS Journal Paper -->
  <div class="paper-box" data-publication-year="2025" data-stage="phd">
    <div class="paper-box-image">
      <div class="badge">Journal Article</div>
      <img src="images/1st_dual_channel.png" alt="Hyperlocal Disaster" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://www.sciencedirect.com/science/article/pii/S0198971525000882"
         target="_blank" rel="noopener">
        Hyperlocal Disaster Damage Assessment Using Bi-temporal Street-view Imagery and Pre-trained Vision Models
      </a>
      <strong>Yang, Yifan</strong>, Lei Zou, Bing Zhou, Daoyang Li, Binin Lin, Joynal Abedin, Mengyang Yang. <br>
      <em>Computers, Environment and Urban Systems</em>, Volume 121, 102335, 2025, doi: <a class="doi-inline" href="https://doi.org/10.1016/j.compenvurbsys.2025.102335" target="_blank" rel="noopener">10.1016/j.compenvurbsys.2025.102335</a>.
      <span class="paper-honor">
        <br>💐 Honorable Mention — AAG GIS Specialty Group (GISSG) Student Honors Paper Competition, 2025
      </span>

      <div class="paper-links">
        <a href="https://www.sciencedirect.com/science/article/pii/S0198971525000882"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://doi.org/10.1016/j.compenvurbsys.2025.102335"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

        <a href="https://github.com/rayford295/Bi-Temporal-StreetView"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>

        <a href="https://www.mosaic51.com/featured/how-texas-am-is-pioneering-damage-assessment-using-mosaic-imagery-from-hurricane-milton/"
           target="_blank" rel="noopener"
           class="paper-link link-blog"><i class="fas fa-pen-nib" aria-hidden="true"></i>Blog</a>

        <a href="https://mp.weixin.qq.com/s/I_5YYTeRy9UWIrApRzBU2A"
           target="_blank" rel="noopener"
           class="paper-link link-wechat"><i class="fab fa-weixin" aria-hidden="true"></i>WeChat</a>
      </div>
    </div>
  </div>

  <!-- Esri Press Book Chapter -->
  <div class="paper-box" data-publication-year="2025" data-stage="ms">
    <div class="paper-box-image">
      <div class="badge">Book Chapter</div>
      <img src="images/object detection.png" alt="Text SAM Tree Segmentation" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://www.esri.com/en-us/esri-press/browse/security-first-geospatial-workflows-for-a-safe-and-equitable-world"
         target="_blank" rel="noopener">
        Object detection and segmentation of trees using Text SAM in ArcGIS Online
      </a>
      <strong>Yang, Yifan</strong>, Dominic Borrelli. <br>
      In: Darren Martin Ruddell &amp; Diana Ter-Ghazaryan (eds.),
      <em>Security First: Geospatial Workflows for a Safe and Equitable World</em>. <br>
      Esri Press, 2025. (Chapter 7)

      <div class="paper-links">
        <a href="https://www.esri.com/en-us/esri-press/browse/security-first-geospatial-workflows-for-a-safe-and-equitable-world"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-book" aria-hidden="true"></i>Book</a>

        <a href="https://www.esri.com/en-us/esri-press/browse/security-first-geospatial-workflows-for-a-safe-and-equitable-world"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>Link</a>

        <a href="https://github.com/rayford295/ArcGIS-SAM-TreeSegmentation"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

  <!-- Applied Sciences Journal Paper -->
  <div class="paper-box" data-publication-year="2024" data-stage="ms">
    <div class="paper-box-image">
      <div class="badge">Journal Article</div>
      <img src="images/0st_geolocator.png" alt="GeoLocator" width="75%">
    </div>
    <div class="paper-box-text">
      <a href="https://www.mdpi.com/2076-3417/14/16/7091"
         target="_blank" rel="noopener">
        GeoLocator: A Location-Integrated Large Multimodal Model (LMM) for Inferring Geo-Privacy
      </a>
      <strong>Yang, Yifan</strong>, Siqin Wang, Daoyang Li, Shuju Sun, Qingyang Wu. <br>
      <em>Applied Sciences</em>, 14(16), 7091, 2024, doi: <a class="doi-inline" href="https://doi.org/10.3390/app14167091" target="_blank" rel="noopener">10.3390/app14167091</a>.

      <div class="paper-links">
        <a href="https://www.mdpi.com/2076-3417/14/16/7091"
           target="_blank" rel="noopener"
           class="paper-link link-paper"><i class="fas fa-file-alt" aria-hidden="true"></i>Paper</a>

        <a href="https://doi.org/10.3390/app14167091"
           target="_blank" rel="noopener"
           class="paper-link link-doi"><i class="fas fa-link" aria-hidden="true"></i>DOI</a>

        <a href="https://github.com/rayford295/GeoLocator"
           target="_blank" rel="noopener"
           class="paper-link link-code"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
      </div>
    </div>
  </div>

</section>


<section id="presentation">
  <h2>🏘 Presentation</h2>
  <div class="presentation-scroll" tabindex="0" aria-label="Scrollable presentation history">
    <ul class="presentation-timeline">
    <li class="presentation-year">
      <span class="presentation-year-label">2027</span>
      <ul class="presentation-items">
        <li id="aag-2027">
          <strong>American Association of Geographers Annual Meeting</strong>, New York, New York, February 8–12, 2027
          (<a href="https://aag.secure-platform.com/aag2027/gallery/rounds/161/details/108301" target="_blank" rel="noopener">Abstract 108301</a>,
          <a href="https://aag.secure-platform.com/aag2027/gallery/rounds/161/details/107519" target="_blank" rel="noopener">Abstract 107519</a>,
          <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/26496" target="_blank" rel="noopener">Session 26496</a>,
          <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/26121" target="_blank" rel="noopener">Session 26121</a>,
          <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/26340" target="_blank" rel="noopener">Session 26340</a>,
          <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/27166" target="_blank" rel="noopener">Session 27166</a>,
          <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/27164" target="_blank" rel="noopener">Session 27164</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Oral Presentation</em> · Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization (PrepStreet).
              <a href="https://aag.secure-platform.com/aag2027/solicitations/103/sessiongallery/26387" target="_blank" rel="noopener">GeoAI Symposium: GeoAI for Disaster Resilience II</a>.
              Session scheduled for February 8, 3:20–4:40 PM ET, America's Hall I, Room 2, Hilton.
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li class="presentation-year">
      <span class="presentation-year-label">2026</span>
      <ul class="presentation-items">
        <li>
          <strong>American Association of Geographers Annual Meeting</strong>, San Francisco, California, March 17–21, 2026
          (<a href="https://aag-meetings.secure-platform.com/aag2026/gallery/rounds/149/details/90541" target="_blank" rel="noopener">Abstract 90541</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/25333" target="_blank" rel="noopener">Session 25333</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/24774" target="_blank" rel="noopener">Session 24774</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/25413" target="_blank" rel="noopener">Session 25413</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/25683" target="_blank" rel="noopener">Session 25683</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/25257" target="_blank" rel="noopener">Session 25257</a>,
          <a href="https://aag-meetings.secure-platform.com/aag2026/solicitations/93/sessiongallery/25338" target="_blank" rel="noopener">Session 25338</a>).
        </li>
        <li>
          <strong>1st International Conference on Geospatial Artificial Intelligence (GeoAI 2026)</strong>, Ghent, Belgium, June 3–6, 2026
          (<a href="https://geoaiconference.org/" target="_blank" rel="noopener">Conference Website</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Conference Presentation</em> —
              <strong>Lei Zou, Bing Zhou, and Yifan Yang</strong>:
              Responsible GeoAI: Thoughtful Integration of GIScience and AI in the Real World
              (<a href="{{ '/assets/Responsible-GeoAI-Ghent-2026.pdf' | relative_url }}" target="_blank" rel="noopener">📄 PDF</a>).
            </li>
          </ul>
        </li>
        <li>
          <strong>Symposium on Spatiotemporal Data Science</strong>, Alexandria, Virginia, August 7–8, 2026
          (<a href="https://stds.stcenter.net/index.php/resources/" target="_blank" rel="noopener">Program</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Session Organizer</em> — “Spatiotemporal AI for Urban and Environmental Intelligence: Sensing, Inference, and Human-Centered Applications.”
            </li>
            <li>
              <em>Onsite Oral Presentation</em> —
              <strong>Yifan Yang</strong>:
              Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models.
            </li>
          </ul>
        </li>
        <li>
          <strong>IEEE International Geoscience and Remote Sensing Symposium (IGARSS)</strong>,
          Washington, D.C., August 13, 2026.
          <ul class="presentation-subitems">
            <li>
              <em>Leveraging AI, LLMs, and Geospatial Technologies for Rapid and Explainable Post-Disaster Damage Intelligence</em> —
              <strong>Yifan Yang, Lei Zou, and Wendy Jepson</strong>:
              Satellite-to-Street: Synthesizing Post-Disaster Views from Satellite Imagery via Generative Vision Models
              (<a href="https://2026.ieeeigarss.org/view_paper.php?PaperNum=2585&amp;SessionID=1704" target="_blank" rel="noopener">Paper TH3.R6.4</a>).
            </li>
          </ul>
        </li>
        <li>
          <strong>Cartography and Geographic Information Society (CaGIS) Conference</strong>,
          St. Louis, Missouri, September 8–11, 2026
          (<a href="https://cartogis.org/conferences/cagis2026/program/" target="_blank" rel="noopener">Program</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Session 1B: GeoAI, Disaster Mapping, and Hydrography (Research)</em> —
              <strong>Yifan Yang and Lei Zou</strong>:
              RAPIDMap: Rapid multi-Agent Pipeline for Interpretable Disaster Mapping from Satellite and Street-view Imagery.
              Tuesday, September 8, 2026, 2:00 pm, Rooms 352/353.
            </li>
          </ul>
        </li>
        <li>
          <strong>I-GUIDE Virtual Consulting Office (VCO) Webinar</strong>, online, September 23, 2026
          (<a href="https://i-guide.io/i-guide-vco/detecting-and-correcting-spatial-bias-in-vgi-using-remote-sensing/" target="_blank" rel="noopener">Event Page</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Invited Webinar Talk</em> —
              <strong>Yifan Yang, Kristina Fillman, Nowshin Nawar, Ravi Thapaliya, and Fangzheng Lyu</strong>:
              Detecting and Correcting Spatial Bias in VGI Using Remote Sensing
              (<a href="https://github.com/rayford295/vgi-spatial-bias" target="_blank" rel="noopener">GitHub</a>).
              Wednesday, September 23, 2026, 11:00 am CT.
            </li>
          </ul>
        </li>
        <li>
          <strong>10th Annual Texas A&amp;M Conference on Energy</strong>, College Station, Texas, September 24–25, 2026
          (<a href="https://www.tamuers.com" target="_blank" rel="noopener">Program</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Oral Presentation, Data Science and Statistical Learning Session</em> —
              <strong>Yifan Yang, Lei Zou, Ting Chen, Christian Brannstrom, Xiaowei Chen, Randy Harsuko, Nori Nakata, Michael Gross, Jolante van Wijk, and Saeed Montazeri</strong>:
              GATES: A Geothermal Acceptance Tracking and Evaluation System Using Multi-Source Social Sensing
              (<a href="{{ '/assets/GATES-TAMU-Conference-on-Energy-2026.pdf' | relative_url }}" target="_blank" rel="noopener">📄 PDF</a>).
              Friday, September 25, 2026, 10:15 am, MSC 2502.
            </li>
          </ul>
        </li>
        <li>
          <strong>ACM SIGSPATIAL 2026 / GeoSearch '26</strong>, Riverside, California, November 3–6, 2026
          (<a href="https://sigspatial2026.sigspatial.org/detailed-program.html" target="_blank" rel="noopener">Detailed Program</a>,
          <a href="https://geosearch-workshop.github.io/geosearch2026/" target="_blank" rel="noopener">GeoSearch Program</a>).
          <ul class="presentation-subitems">
            <li>
              <em>GeoSearch '26 Lightning Talk</em> —
              <a href="https://dl.acm.org/doi/10.1145/3849732.3857333" target="_blank" rel="noopener">When Satellite and Street Views Disagree: Cross-View Complementarity in Disaster Damage Assessment</a>
              — <strong>Yang, Yifan</strong>, Lei Zou.
              <em>Proceedings of the 5th ACM SIGSPATIAL International Workshop on Searching and Mining Large Collections of Geospatial Data</em>, 4 pages.
              Tuesday, November 3, 2026, 2:15–2:30 pm, Riverside Convention Center.
            </li>
            <li>
              <em>Applications Track, Application 2: Disaster &amp; Flood</em> —
              <strong>Yang, Yifan, Wenjing Gong, Kaili Zhang, Lei Zou, Zhengzhong Tu, Hao Li, Zongrong Li, and Xinyue Ye</strong>:
              <a href="https://doi.org/10.1145/3841645.3843346" target="_blank" rel="noopener">RAPID: A Reproducible Multi-Agent Pipeline for Interpretable Disaster Damage Assessment from Satellite and Street-View Imagery</a>.
              Wednesday, November 4, 2026, 4:00–5:30 pm.
            </li>
          </ul>
        </li>
        <li>
          <strong>SC26: The International Conference for High Performance Computing, Networking, Storage, and Analysis</strong>,
          Chicago, Illinois, November 15–20, 2026
          (<a href="https://sc26.conference-program.com/presentation/?id=rpost101&amp;sess=sess313" target="_blank" rel="noopener">Program</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Research Poster, Posters Display</em> —
              <strong>Jooho Kim, Yifan Yang, Anish Shakya, and Jacob Kelly</strong>:
              Optimizing HPC Performance for CDC-Based Storage and Reconstruction of High-Resolution Imagery
              (<a href="https://rayford295.github.io/drone-compression-hpc/" target="_blank" rel="noopener">Project Page</a>).
              Tuesday, November 17, 2026, 10:00 am–5:00 pm, North Pre-Function, McCormick Place.
            </li>
          </ul>
        </li>
        <li>
          <strong>Texas A&amp;M University GIS Day 2026</strong>, Memorial Student Center, College Station, Texas, November 17, 2026
          (<a href="https://gisday.tamu.edu/sessions/details/816c4a80-f28d-431b-95ad-e6dddca0245d" target="_blank" rel="noopener">Research Session</a>,
          <a href="https://gisday.tamu.edu/sessions/details/7b433068-8171-4f42-8159-07332624c084" target="_blank" rel="noopener">Poster Session</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Graduate Student Research Competition, Oral (Finalist)</em> —
              <strong>Yifan Yang</strong>, Lei Zou:
              RAY (Resilience Assistant for You): An Accountable GeoAI Agent for Place-Based Disaster Intelligence
              (<a href="{{ '/assets/RAY-TAMU-GIS-Day-2026-slides.pdf' | relative_url }}" target="_blank" rel="noopener">📄 PDF</a>).
            </li>
            <li>
              <em>Student Poster Competition (Finalist)</em> —
              <strong>Yifan Yang</strong>, Lei Zou:
              RAY (Resilience Assistant for You): An Accountable GeoAI Agent for Place-Based Disaster Intelligence
              (<a href="{{ '/assets/RAY-TAMU-GIS-Day-2026-poster.pdf' | relative_url }}" target="_blank" rel="noopener">📄 PDF</a>).
            </li>
            <li>
              <em>Student Poster Competition (Finalist)</em> —
              <strong>Yifan Yang</strong> et al.:
              GATES: A Geothermal Acceptance Tracking and Evaluation System Using Multi-Source Social Sensing
              (<a href="{{ '/assets/GATES-TAMU-GIS-Day-2026-poster.pdf' | relative_url }}" target="_blank" rel="noopener">📄 PDF</a>).
            </li>
          </ul>
        </li>
      </ul>
    </li>

    <li class="presentation-year">
      <span class="presentation-year-label">2025</span>
      <ul class="presentation-items">
        <li>
          <strong>American Association of Geographers Annual Meeting</strong>, Detroit, Michigan, March 24–28, 2025
          (<a href="https://aag.secure-platform.com/aag2025/solicitations/82/sessiongallery/23561" target="_blank" rel="noopener">Session 23561</a>,
          <a href="https://aag.secure-platform.com/aag2025/solicitations/82/sessiongallery/23718" target="_blank" rel="noopener">Session 23718</a>,
          <a href="https://aag.secure-platform.com/aag2025/organizations/main/gallery/rounds/131/details/82104" target="_blank" rel="noopener">Session 82104</a>,
          <a href="https://aag.secure-platform.com/aag2025/organizations/main/gallery/rounds/131/details/83465" target="_blank" rel="noopener">Abstract 83465</a>).
        </li>
        <li>
          <strong>Summer School on Cyberinfrastructure and Disaster Resilience</strong>, Texas A&amp;M University, College Station, Texas, August 15, 2025.
          <ul class="presentation-subitems">
            <li>
              <em>Oral Presentation</em> —
              <strong>Yifan Yang, Wenjing Gong, and Kaili Zhang</strong>:
              DisasterVLP: Perceiving Multidimensional Disaster Damages from Street-View Images Using Visual-Language Models.
            </li>
          </ul>
        </li>
        <li>
          <strong>International Cartographic Conference (ICC)</strong>,
          Vancouver, Canada, August 18–22, 2025.
          <ul class="presentation-subitems">
            <li>
              <em>GeoAnalytics for Sustainable and Livable Cities</em>, ICC pre-conference symposium, Vancouver, Canada, August 17, 2025 —
              <strong>Yifan Yang and Lei Zou</strong>: DisasterVLP: A Vision-Language Pretrained Framework for Multidimensional Disaster Damage Assessment Using Street-View Images
              (<a href="https://asiacarto.org/ica2025/" target="_blank" rel="noopener">Symposium Page</a>).
            </li>
            <li>
              <em>Student Paper Session</em> —
              <strong>Yifan Yang</strong>: Perceiving Multidimensional Disaster Damages from Street-View Images Using Visual-Language Models.
            </li>
          </ul>
        </li>
        <li>
          <strong>Texas A&amp;M University GIS Day (TxGIS Day 2025)</strong>, College Station, Texas, November 17–21, 2025
          (<a href="https://txgisday.org/" target="_blank" rel="noopener">TxGIS Day</a>).
          <ul class="presentation-subitems">
            <li>
              <em>Student Paper Competition, Graduate Student Research (Oral)</em> —
              <strong>Yifan Yang</strong>:
              Seeing Disagreements: An Explainable Multimodal Framework for Disaster Assessment and Spatial Mapping.
            </li>
          </ul>
        </li>
      </ul>
    </li>

    <li class="presentation-year">
      <span class="presentation-year-label">2024</span>
      <ul class="presentation-items">
        <li>
          <strong>Los Angeles Geospatial Summit</strong>, Los Angeles, California, February 23, 2024
          (<a href="https://www.esri.com/en-us/industries/blog/articles/showcasing-innovation-in-gis-education-through-student-projects-at-the-la-geospatial-summit/"
              target="_blank" rel="noopener">Event Article</a>).
        </li>
        <li>
          <strong>AGI Leap Summit</strong>, SuperAGI (virtual), February 29, 2024 —
          <em>Multimodality</em>, Paper Presentation
          (<a href="https://superagi.com/agi-leap-summit/" target="_blank" rel="noopener">Summit Website</a>).
        </li>
        <li>
          <strong>American Association of Geographers Annual Meeting</strong>, Honolulu, Hawai'i, April 16–20, 2024
          (<a href="https://aag.secure-platform.com/aag2024/solicitations/57/sessiongallery/7825" target="_blank" rel="noopener">Session 7825</a>,
          <a href="https://aag.secure-platform.com/aag2024/solicitations/57/sessiongallery/7825/application/32545" target="_blank" rel="noopener">Abstract 32545</a>).
        </li>
        <li>
          <strong>Spatiotemporal Data Science Symposium</strong>, Washington, D.C. (online), July 22, 2024 —
          <em>Pre-symposium Training Workshop</em>
          (<a href="https://sdl.gis.harvard.edu/event/symposium-spatiotemporal-data-science-geoai-social-sciences" target="_blank" rel="noopener">Event Page</a>).
        </li>
        <li>
          <strong>Spatial Data Science Symposium</strong>, October 23, 2024 —
          <em>Thematic Session, Geoprivacy Challenges and Solutions in the Digital Society</em>
          (<a href="https://sdss2024.spatial-data-science.net/ts/zhang.html" target="_blank" rel="noopener">Session Details</a>,
          <a href="https://www.youtube.com/watch?v=6pOIemM9y6M&list=PLLPRl7FLqNFScodyhaN0j_y5JMx3H7TRg&index=5" target="_blank" rel="noopener">Watch Video</a>).
        </li>
      </ul>
    </li>
    </ul>
  </div>
  <div class="conference-footprint" aria-label="Conference footprint">
    <h3>Conference Footprint</h3>
    <ul class="conference-logo-wall">
      <li>
        <a class="conference-logo-link" href="https://2026.ieeeigarss.org/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/igarss-2026.png' | relative_url }}" alt="IGARSS 2026 logo"></span>
          <span class="conference-logo-caption">IGARSS<span class="conference-years">2026</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://www.aag.org/events/aag2026/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/aag.svg' | relative_url }}" alt="American Association of Geographers logo"></span>
          <span class="conference-logo-caption">AAG Annual Meeting<span class="conference-years">2024-2027</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://cartogis.org/conferences/cagis2026/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/cagis.png' | relative_url }}" alt="Cartography and Geographic Information Society logo"></span>
          <span class="conference-logo-caption">CaGIS Conference<span class="conference-years">2026</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://icc2025.com/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/icc-2025.jpg' | relative_url }}" alt="ICC 2025 Vancouver logo"></span>
          <span class="conference-logo-caption">International Cartographic Conference<span class="conference-years">2025</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://geoaiconference.org/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/geoai-2026.png' | relative_url }}" alt="GeoAI 2026 logo"></span>
          <span class="conference-logo-caption">GeoAI Conference<span class="conference-years">2026</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://energy.tamu.edu/event/2026-texas-am-conference-on-energy/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/tamu_logo.webp' | relative_url }}" alt="Texas A&amp;M University logo"></span>
          <span class="conference-logo-caption">TAMU Energy Conference<span class="conference-years">2026</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://gisday.tamu.edu/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/conferences/txgis-day.png' | relative_url }}" alt="Texas GIS Day logo"></span>
          <span class="conference-logo-caption">Texas A&amp;M University GIS Day<span class="conference-years">2025-2026</span></span>
        </a>
      </li>
      <li>
        <a class="conference-logo-link" href="https://sigspatial2026.sigspatial.org/" target="_blank" rel="noopener">
          <span class="conference-logo-frame"><img class="conference-logo" src="{{ '/images/societies/acm-sigspatial.png' | relative_url }}" alt="ACM SIGSPATIAL 2026 logo"></span>
          <span class="conference-logo-caption">ACM SIGSPATIAL<span class="conference-years">2026</span></span>
        </a>
      </li>
    </ul>
  </div>
</section>

<style>
#partial-honors .honors-timeline {
  display: grid;
  gap: 1.45rem;
  margin-top: 1.3rem;
}

#partial-honors .honors-scroll {
  max-height: 38rem;
  overflow-y: auto;
  padding-right: 0.9rem;
  scrollbar-width: thin;
  scrollbar-color: #9db2c8 transparent;
}

#partial-honors .honors-scroll::-webkit-scrollbar {
  width: 0.55rem;
}

#partial-honors .honors-scroll::-webkit-scrollbar-thumb {
  border-radius: 999px;
  background: #9db2c8;
}

#partial-honors .honors-scroll::-webkit-scrollbar-track {
  border-radius: 999px;
  background: #edf2f7;
}

#partial-honors .honor-group {
  display: grid;
  grid-template-columns: 4.7rem minmax(0, 1fr);
  gap: 1.2rem;
  align-items: start;
}

#partial-honors .honor-year {
  margin: 0;
  padding-top: 0.1rem;
  color: #236fa5;
  font-size: 1.12em;
  font-weight: 750;
  line-height: 1.3;
}

#partial-honors .honor-list {
  position: relative;
  display: grid;
  gap: 0.1rem;
  margin: 0;
  padding: 0 0 0 1.15rem;
  list-style: none;
  border-left: 2px solid #e4e9ef;
}

#partial-honors .honor-list li {
  position: relative;
  margin: 0;
  padding: 0.06rem 0 0.62rem;
  border-bottom: 1px solid #eef1f4;
  color: inherit;
  line-height: 1.48;
}

#partial-honors .honor-list li::before {
  position: absolute;
  top: 0.62rem;
  left: -1.48rem;
  width: 0.55rem;
  height: 0.55rem;
  border: 2px solid #4e93c4;
  border-radius: 50%;
  background: #fff;
  content: "";
}

#partial-honors .honor-list li:last-child {
  padding-bottom: 0;
  border-bottom: 0;
}

[data-theme="dark"] #partial-honors .honor-year { color: #7eb8f7; }
[data-theme="dark"] #partial-honors .honor-list { border-left-color: #303746; }
[data-theme="dark"] #partial-honors .honor-list li { border-bottom-color: #2a2d3a; }
[data-theme="dark"] #partial-honors .honor-list li::before {
  border-color: #7eb8f7;
  background: #0f1117;
}

@media (max-width: 640px) {
  #partial-honors .honors-scroll {
    max-height: 32rem;
    padding-right: 0.55rem;
  }
  #partial-honors .honors-timeline { gap: 1.2rem; }
  #partial-honors .honor-group {
    grid-template-columns: 3.7rem minmax(0, 1fr);
    gap: 0.8rem;
  }
  #partial-honors .honor-list { padding-left: 0.95rem; }
  #partial-honors .honor-list li::before { left: -1.28rem; }
}
</style>

<section id="partial-honors">
  <h2>👑 Partial Honors</h2>

  <div class="honors-scroll" tabindex="0" aria-label="Scrollable selected honors">
  <div class="honors-timeline" aria-label="Selected honors and awards">
    <section class="honor-group">
      <h3 class="honor-year">2026</h3>
      <ul class="honor-list">
        <li>ACM SIGSPATIAL 2026 — Travel Award, $500.</li>
        <li>GeoSAT Student Fellowship Program — Communications Fellow, 2026–2027, $500.</li>
        <li>Geography Graduate Student Enhancement Scholarship, Department of Geography, Texas A&amp;M University, $1,111.</li>
        <li>Cartography and Geographic Information Society (CaGIS) Doctoral Scholarship Award, $1,000.</li>
        <li>AAG-GISSG Student Honors Paper Competition — 🥈 2nd Place, $350.</li>
        <li>AAG-IGIF Scholarship Award, AAG International Geographic Information Funds (IGIF), $1,200.</li>
        <li>NSF I-GUIDE Summer School: Spatial AI &amp; Convergence Science — Selected Travel Award, over $2,000.</li>
        <li>IEEE GRSS Travel Grant — IGARSS 2026, Washington, D.C., $500.</li>
        <li>GEOG Graduate Travel Funding, Department of Geography, Texas A&amp;M University, 2026–2027, $1,000.</li>
      </ul>
    </section>

    <section class="honor-group">
      <h3 class="honor-year">2025</h3>
      <ul class="honor-list">
        <li>International Cartographic Conference (ICC), Vancouver, Canada — 🏆 Best Student Paper Award.</li>
        <li>Environment and Sustainability Graduate Fellow Award, Texas A&amp;M University, $2,500.</li>
        <li>2025–2026 Texas A&amp;M Institute of Data Science (TAMIDS) Student Ambassador Scholarship, Domain Data Science Track, TAMU, $2,000.</li>
        <li>
          NSF I-GUIDE Spatial AI Challenge (2025–26) · Selected Abstract,
          <a href="https://i-guide.io/spatial-ai-challenge-2025-26-accepted-projects/" target="_blank" rel="noopener">GeoAgent4Disaster</a>.
        </li>
        <li>CaGIS International Travel Grant — 2025 ICC, Vancouver, Canada, $2,100.</li>
        <li>AAG-GISSG Student Honors Paper Competition — Honorable Mention, $200 (Top 5).</li>
        <li>AAG Applied Geography Specialty Group — AGSG Annual Meeting Award, $196.</li>
        <li>Travel Grant, Summer School on Cyberinfrastructure and Disaster Resilience, TAMU (funded by NSF), $200.</li>
        <li>GEOG Graduate Travel Funding, Department of Geography, Texas A&amp;M University, 2025–2026, $1,100.</li>
      </ul>
    </section>

    <section class="honor-group">
      <h3 class="honor-year">2024</h3>
      <ul class="honor-list">
        <li>Los Angeles Geospatial Summit — ArcGIS StoryMaps Competition: 🏆 Most Suitably Applied Analysis Methodology.</li>
        <li>
          NSF I-GUIDE Spatial AI Challenge (2024–25) · Selected Abstract,
          <a href="https://i-guide.io/spatial-ai-challenge-2024/accepted-abstracts/" target="_blank" rel="noopener">Perceiving Multidimensional Disaster Damages from Street-View Images Using Visual-Language Models</a>.
        </li>
        <li>Lifetime Membership — Nu Theta Chapter, Gamma Theta Upsilon (International Geographic Honor Society).</li>
        <li>Travel Grant (Visiting), Department of Geography, University of South Carolina, $400.</li>
        <li>GEOG Graduate Travel Funding, Department of Geography, Texas A&amp;M University, 2024–2025, $1,000.</li>
      </ul>
    </section>

    <section class="honor-group">
      <h3 class="honor-year">2023</h3>
      <ul class="honor-list">
        <li>9th China International "Internet+" College Students Innovation and Entrepreneurship Competition, Higher Education Main Track, International Project Special Competition (Shanghai Division) ("Ushine — AI+ Multilingual Talent Service Platform") — 🏆 Gold Award.</li>
      </ul>
    </section>

    <section class="honor-group">
      <h3 class="honor-year">2020</h3>
      <ul class="honor-list">
        <li>Computer Design Competition for Chinese College Students (Big Data Practice) — 🏆 National First Prize.</li>
        <li>6th China International "Internet+" Student Innovation and Entrepreneurship Competition, Hainan Creative Group — Silver Award.</li>
        <li>3rd China Youth Cup National University Student Mathematical Modeling Competition — Second Prize.</li>
        <li>14th iCAN International Innovation and Entrepreneurship Competition (South China Region) — Second Prize.</li>
        <li>13th "Certification Cup" Mathematics China Mathematical Modeling Network Challenge (Inner Mongolia Region) — Second Prize.</li>
        <li>10th MathorCup College Mathematical Modeling Challenge — Third Prize.</li>
        <li>China University Computer Competition, Innovation Group (Artificial Intelligence Track) — Third Prize.</li>
        <li>China-US Youth Creators Competition (Haikou Region) — Third Prize.</li>
        <li>6th National Mobile Internet Innovation Competition (South China Region) — Third Prize.</li>
        <li>Hainan Selection Competition of the 4th China Creative Wings Innovation Competition — Third Prize / Finalist.</li>
        <li>Challenge Cup Student Entrepreneurship Plan Competition (Hainan Region) — Bronze Prize.</li>
        <li>Hainan Free Trade Port Entrepreneurship Competition — Honorable Mention.</li>
        <li>Hainan University First-Class Comprehensive Scholarship — CNY 2,500.</li>
        <li>Hainan University "College Student with the Most Innovative Spirit and Practical Ability" Recognition.</li>
      </ul>
    </section>
  </div>
  </div>
</section>

<section id="professional-activities-and-service">
  <h2>👔 Professional Activities and Service</h2>
    <ul>
    <li>
      <em>Student Director, <a href="https://www.aag.org/groups/geographic-information-science-and-systems/" target="_blank" rel="noopener">Geographic Information Science and Systems (GISS) Specialty Group</a></em>,
      <a href="https://www.aag.org/" target="_blank" rel="noopener">American Association of Geographers</a>, 2026 – 2027
    </li>
    <li>
      <em>Student Co-Lead</em>,
      <a href="https://gisersym.github.io/2027/" target="_blank" rel="noopener">AAG Symposium on GIScience for Human Experience and Responsibility (GISER 2027)</a>,
      AAG Annual Meeting, New York, NY, February 8–12, 2027
    </li>
    <li>
      <em>Program Committee Member</em>,
      <a href="https://geosearch-workshop.github.io/geosearch2026/" target="_blank" rel="noopener">GeoSearch 2026: 5th ACM SIGSPATIAL International Workshop on Searching and Mining Large Collections of Geospatial Data</a>, 2026
    </li>
    <li>
      <em>Social Media Outreach Representative</em>,
      <a href="https://www.tandfonline.com/journals/tagi20" target="_blank" rel="noopener" style="text-decoration: underline;"><em>Annals of GIS</em></a>, 2025 – now
    </li>
    <li>
      <em>Communications Fellow</em>,
      <a href="/assets/GeoSAT_Certificate_Yifan_Yang.pdf" target="_blank" rel="noopener">GeoSAT Student Fellowship Program</a>, 2026 – 2027
    </li>
    <li>
      <em>Student Co-Director, Remote Sensing Specialty Group</em>,  
      <a href="https://www.aag.org/" target="_blank" rel="noopener">American Association of Geographers</a>, 2025 – 2027
    </li>
    <li>
      <em>Student Co-Director, Hazards, Risks, and Disasters</em>,  
      <a href="https://www.aag.org/" target="_blank" rel="noopener">American Association of Geographers</a>, 2025 – 2027
    </li>
    <li>
      <em>Data Science Student Ambassador</em>,  
      <a href="https://tamids.tamu.edu/story/tamids-announces-2025-2026-cohort-of-student-ambassadors/" target="_blank" rel="noopener">Texas A&M Institute of Data Science (TAMIDS)</a>, 2025 – 2026
    </li>
    <li>
      <em>Executive Committee Member</em>,  
      <a href="https://geography.tamu.edu/aggie-geographers-graduate-society.html" target="_blank" rel="noopener">Aggie Geographers Graduate Society (AGGS)</a>, 2025 – 2026
    </li>
    <li>
      <em>Board Member, 
      <a href="https://gisphere.info/" target="_blank" rel="noopener">GISphere</a>
        (responsible for the 
      <a href="https://space.bilibili.com/1043870260/" target="_blank" rel="noopener">GISalon Roundtable Series</a>)
      </em>, 2024 – 2025
    </li>
    <li>
      <em>Vice President, <a href="https://baike.baidu.com/item/%E6%B5%B7%E5%8D%97%E5%A4%A7%E5%AD%A6%E6%9C%BA%E5%99%A8%E4%BA%BA%E4%B8%8E%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%8D%8F%E4%BC%9A/23612980" target="_blank" rel="noopener">Robotics and Artificial Intelligence Association of Hainan University</a></em>, 2021 – 2022
    </li>
  </ul>
    <ul>

    <li>
  <em>Invited reviewer for leading journals and conferences</em>
  <ul style="margin-left: 1em;">
    <li><strong>Conferences &amp; Workshops</strong>
      <ul>
        <li><em><a href="https://iclr.cc/Conferences/2027" target="_blank" rel="noopener" style="color: inherit; text-decoration: none;">The 15th International Conference on Learning Representations (ICLR 2027)</a></em></li>
        <li><em>The 36th International Joint Conference on Artificial Intelligence (IJCAI 2027) – <a href="https://2027.ijcai.org/ijcai-2027-call-for-papers-ai4science/" target="_blank" rel="noopener" style="color: inherit; text-decoration: none;">AI4Science Special Track</a></em></li>
        <li><em>The 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2027) – AI4Sciences Track</em></li>
        <li><em>The 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2026) – AI4Sciences Track</em></li>
        <li><em>GeoSearch 2026: 5th ACM SIGSPATIAL International Workshop on Searching and Mining Large Collections of Geospatial Data</em></li>
      </ul>
    </li>
    <li><strong>Journals</strong>
      <ul>
        <li><em>ACM Transactions on Autonomous and Adaptive Systems</em></li>
        <li><em>Climatic Change</em></li>
        <li><em>Cities</em></li>
        <li><em>Computational Urban Science</em></li>
        <li><em>Image and Vision Computing</em></li>
        <li><em>International Journal of Applied Earth Observation and Geoinformation</em></li>
        <li><em>International Journal of Digital Earth</em></li>
        <li><em>International Journal of Geographical Information Science</em></li>
        <li><em>International Journal of ITS Research</em></li>
        <li><em>International Journal of Remote Sensing</em></li>
        <li><em>Journal of Transport Geography</em></li>
        <li><em>Natural Hazards</em></li>
        <li><em>npj Natural Hazards</em></li>
        <li><em>Scientific Reports</em></li>
        <li><em>Sustainable Cities and Society: Advances</em></li>
        <li><em>Tourism Geographies</em></li>
        <li><em>Transactions in GIS</em></li>
      </ul>
    </li>
    <li><strong>Paper Competitions</strong>
      <ul>
        <li><em>2027 AAG GISS Specialty Group (GISS-SG) Student Honors Paper Competition</em></li>
      </ul>
    </li>
  </ul>
</li>
  </ul>
</section>

<section id="professional-societies">
  <h2>👥 Professional Societies</h2>
  <ul>
    <li>
      ACM Special Interest Group on Spatial Information (ACM SIGSPATIAL)
    </li>
    <li>
      IEEE Geoscience and Remote Sensing Society (IEEE GRSS)
    </li>
    <li>
      Cartography and Geographic Information Society (CaGIS)
    </li>
    <li>
      American Association of Geographers (AAG)
    </li>
    <li>
      International Association of Chinese Professionals in Geographic Information Sciences (CPGIS)
    </li>
    <li>
      Gamma Theta Upsilon (GTU), International Geographic Honor Society, Nu Theta Chapter
      <span> (Lifetime Member)</span>
    </li>
  </ul>
  <div class="society-footprint" aria-label="Professional society links">
    <h3>Society Footprint</h3>
    <ul class="society-logo-wall">
      <li>
        <a class="society-logo-link" href="https://www.acm.org/special-interest-groups/sigs/sigspatial" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/societies/acm-sigspatial.png' | relative_url }}" alt="ACM SIGSPATIAL logo"></span>
          <span class="society-logo-caption">ACM SIGSPATIAL</span>
        </a>
      </li>
      <li>
        <a class="society-logo-link" href="https://www.grss-ieee.org/" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/societies/ieee-grss.png' | relative_url }}" alt="IEEE Geoscience and Remote Sensing Society logo"></span>
          <span class="society-logo-caption">IEEE GRSS</span>
        </a>
      </li>
      <li>
        <a class="society-logo-link" href="https://cartogis.org/" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/conferences/cagis.png' | relative_url }}" alt="Cartography and Geographic Information Society logo"></span>
          <span class="society-logo-caption">CaGIS</span>
        </a>
      </li>
      <li>
        <a class="society-logo-link" href="https://www.aag.org/" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/conferences/aag.svg' | relative_url }}" alt="American Association of Geographers logo"></span>
          <span class="society-logo-caption">AAG</span>
        </a>
      </li>
      <li>
        <a class="society-logo-link" href="https://cpgis.org/" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/societies/cpgis.png' | relative_url }}" alt="CPGIS logo"></span>
          <span class="society-logo-caption">CPGIS</span>
        </a>
      </li>
      <li>
        <a class="society-logo-link" href="https://www.gammathetaupsilon.org/" target="_blank" rel="noopener">
          <span class="society-logo-frame"><img class="society-logo" src="{{ '/images/societies/gamma-theta-upsilon.png' | relative_url }}" alt="Gamma Theta Upsilon key emblem"></span>
          <span class="society-logo-caption">Gamma Theta Upsilon</span>
        </a>
      </li>
    </ul>
  </div>
</section>

<section id="industry-engagement">
  <h2>🏢 Industry Engagement</h2>

  <div class="experience-timeline" aria-label="Industry engagement">
    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/rayford_ai_mark.png" alt="Rayford AI Lab logo">
      </div>
      <div class="experience-content">
        <p class="experience-role">Lab Lead</p>
        <p class="experience-summary">Rayford AI Lab builds multimodal AI systems for disaster resilience. Our models and agents analyze satellite, street-view, and drone imagery and show the evidence behind their assessments. The lab site collects live demos, papers, and open code. My doctoral committee (Dr. Lei Zou, Dr. Zhengzhong Tu, Dr. Heng Cai, and Dr. Andrew Klein) advises the work.</p>
        <p class="experience-organization"><a href="https://rayford-ai.com/" target="_blank" rel="noopener noreferrer">Rayford AI Lab</a> · <a href="https://github.com/Rayford-AI" target="_blank" rel="noopener noreferrer">GitHub</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/niantic_spatial_logo.png" alt="Niantic Spatial logo">
      </div>
      <div class="experience-content">
        <p class="experience-role">Academic Exchange</p>
        <p class="experience-summary">Niantic Spatial invited me to San Francisco to discuss multimodal AI, spatial reasoning, and disaster analytics, including how this research could inform large-scale spatial systems in industry.</p>
        <p class="experience-summary"><a href="/images/niantic.png" target="_blank" rel="noopener">Invitation Letter</a></p>
        <p class="experience-organization"><a href="https://www.nianticspatial.com/" target="_blank" rel="noopener noreferrer">Niantic Spatial</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/mosaic_logo.png" alt="Mosaic logo">
      </div>
      <div class="experience-content">
        <p class="experience-role">Featured Research</p>
        <p class="experience-summary">My disaster assessment research was featured by Mosaic in a story on how Texas A&amp;M is pioneering hyperlocal damage assessment using street-level imagery from Hurricane Milton.</p>
        <p class="experience-summary"><a href="https://www.mosaic51.com/featured/how-texas-am-is-pioneering-damage-assessment-using-mosaic-imagery-from-hurricane-milton/" target="_blank" rel="noopener">Read Story</a></p>
        <p class="experience-organization"><a href="https://www.mosaic51.com/" target="_blank" rel="noopener noreferrer">Mosaic</a></p>
      </div>
    </article>

    <article class="experience-entry">
      <div class="experience-logo-card">
        <img src="images/vitally.png" alt="Vitally AI logo">
      </div>
      <div class="experience-content">
        <p class="experience-role">Industry Experience</p>
        <p class="experience-summary">Completed an industry internship in data engineering and AI model fine-tuning, gaining hands-on experience in applied generative AI systems and production-oriented workflows.</p>
        <p class="experience-organization"><a href="https://app.vitally-ai.com/" target="_blank" rel="noopener noreferrer">Vitally AI</a></p>
      </div>
    </article>
  </div>
</section>


<section id="media-coverage">
  <h2>📺 Media Coverage</h2>

  <a class="media-hero" href="https://www.mosaic51.com/featured/how-texas-am-is-pioneering-damage-assessment-using-mosaic-imagery-from-hurricane-milton/" target="_blank" rel="noopener">
    <svg class="media-hero__art" viewBox="0 0 320 320" aria-hidden="true">
      <g fill="none" stroke="#9fd3e2">
        <circle cx="160" cy="160" r="150" opacity=".22"/><circle cx="160" cy="160" r="118" stroke-dasharray="3 9" opacity=".55"/><circle cx="160" cy="160" r="86" opacity=".32"/>
        <g class="media-hero__spin" stroke-width="7" stroke-linecap="round"><path d="M160 122c44 0 74 32 66 84" opacity=".9"/><path d="M160 198c-44 0-74-32-66-84" opacity=".9"/></g>
      </g>
      <circle cx="160" cy="160" r="30" fill="none" stroke="#e2b868" stroke-width="7"/>
      <g fill="#e2b868"><circle cx="160" cy="10" r="4"/><circle cx="310" cy="160" r="4"/><circle cx="160" cy="310" r="4"/><circle cx="10" cy="160" r="4"/></g>
    </svg>
    <span class="media-hero__body">
      <span class="media-meta"><b>Mosaic</b><span>April 2026</span><span>Featured story</span></span>
      <span class="media-hero__title">How Texas A&amp;M is Pioneering Damage Assessment Using Mosaic Imagery from Hurricane Milton</span>
      <span class="media-hero__text">Featured by Mosaic for research led with Dr. Lei Zou on hyperlocal disaster damage assessment, showing how bi-temporal street-view imagery can complement satellite observations for post-disaster analysis.</span>
      <span class="media-go">Read the story</span>
    </span>
  </a>

  <div class="media-grid">
    <a class="media-card media-card--climate" href="https://artsci.tamu.edu/research/updates/five-texas-am-researchers-join-national-climate-health-initiative.html" target="_blank" rel="noopener">
      <svg class="media-card__art" viewBox="0 0 400 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g fill="none" stroke="#9fd3e2" stroke-width="1.2" opacity=".75"><circle cx="290" cy="80" r="58"/><ellipse cx="290" cy="80" rx="24" ry="58"/><ellipse cx="290" cy="80" rx="45" ry="58"/><path d="M232 80h116M240 52h100M240 108h100"/></g><path d="M0 84h118l12-24 16 52 16-72 14 56 9-12h215" fill="none" stroke="#e2b868" stroke-width="2.6" stroke-linejoin="round"/></svg>
      <span class="media-card__body">
        <span class="media-meta"><b>TAMU Arts &amp; Sciences</b><span>October 2025</span></span>
        <span class="media-card__title">Five Texas A&amp;M Researchers Join National Climate-Health Initiative</span>
        <span class="media-card__text">One of five Texas A&amp;M researchers in a national effort connecting climate science and public health, using AI to study climate resilience and environmental health.</span>
        <span class="media-go">Read article</span>
      </span>
    </a>
    <a class="media-card media-card--data" href="https://tamids.tamu.edu/story/tamids-announces-2025-2026-cohort-of-student-ambassadors/" target="_blank" rel="noopener">
      <svg class="media-card__art" viewBox="0 0 400 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g stroke="#9fc4d6" stroke-width="1.1" opacity=".6"><path d="M60 110 130 50 210 95 285 40 350 88M130 50 285 40M60 110 210 95 350 88M130 50 170 128 210 95 262 122 350 88M170 128 262 122M285 40 262 122" fill="none"/></g><g fill="#9fd3e2"><circle cx="60" cy="110" r="5"/><circle cx="130" cy="50" r="8"/><circle cx="285" cy="40" r="6"/><circle cx="350" cy="88" r="8"/><circle cx="170" cy="128" r="4"/><circle cx="262" cy="122" r="5"/></g><circle cx="210" cy="95" r="12" fill="#e2b868"/><circle cx="210" cy="95" r="21" fill="none" stroke="#e2b868" opacity=".6"/></svg>
      <span class="media-card__body">
        <span class="media-meta"><b>TAMIDS</b><span>2025</span></span>
        <span class="media-card__title">TAMIDS Announces 2025-2026 Cohort of Student Ambassadors</span>
        <span class="media-card__text">Recognized as a Data Science Student Ambassador in the Texas A&amp;M Institute of Data Science 2025–2026 cohort.</span>
        <span class="media-go">Read article</span>
      </span>
    </a>
    <a class="media-card media-card--heat" href="https://engineering.tamu.edu/news/2024/09/throwing-shade-at-heatwaves.html" target="_blank" rel="noopener">
      <svg class="media-card__art" viewBox="0 0 400 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><circle cx="312" cy="44" r="22" fill="#f1c878"/><g fill="none" stroke="#f1c878" opacity=".5"><circle cx="312" cy="44" r="34"/><circle cx="312" cy="44" r="48"/><circle cx="312" cy="44" r="64"/></g><path d="M0 126h400v24H0z" fill="#0f2b3a" opacity=".55"/><path d="M20 126 112 126 150 126 60 144 -20 144z" fill="#06161f" opacity=".55"/><path d="M128 126V82" stroke="#d9e6ea" stroke-width="5"/><g fill="#5fae9f"><circle cx="128" cy="62" r="28"/><circle cx="105" cy="74" r="19"/><circle cx="151" cy="74" r="19"/></g><path d="M196 126V92" stroke="#d9e6ea" stroke-width="4"/><circle cx="196" cy="80" r="20" fill="#3f8d86"/></svg>
      <span class="media-card__body">
        <span class="media-meta"><b>TAMU Engineering</b><span>October 2024</span></span>
        <span class="media-card__title">Throwing Shade at Heatwaves</span>
        <span class="media-card__text">Featured in a Texas A&amp;M Engineering article highlighting my research on mitigating urban heat through shade and geospatial analysis.</span>
        <span class="media-go">Read article</span>
      </span>
    </a>
    <a class="media-card media-card--map" href="https://www.esri.com/en-us/industries/blog/articles/showcasing-innovation-in-gis-education-through-student-projects-at-the-la-geospatial-summit" target="_blank" rel="noopener">
      <svg class="media-card__art" viewBox="0 0 400 150" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><g fill="none" stroke="#a9d2c6" stroke-width="1.2" opacity=".6"><path d="M-10 120C60 60 110 140 180 92S320 40 420 84"/><path d="M-10 98C60 38 110 118 180 70S320 18 420 62"/><path d="M-10 76C60 16 110 96 180 48S320 -4 420 40"/><path d="M-10 142C60 82 110 162 180 114S320 62 420 106"/></g><path d="M92 112 168 96 246 70 300 62" fill="none" stroke="#e2b868" stroke-width="2.4" stroke-dasharray="6 6"/><circle cx="92" cy="112" r="5" fill="#e2b868"/><path d="M300 62c-15-17-20-24-20-33a20 20 0 0 1 40 0c0 9-5 16-20 33z" fill="#f4f8fa"/><circle cx="300" cy="29" r="7.5" fill="#1b6682"/></svg>
      <span class="media-card__body">
        <span class="media-meta"><b>Esri Blog</b><span>2024</span></span>
        <span class="media-card__title">Showcasing Innovation in GIS Education through Student Projects at the LA Geospatial Summit</span>
        <span class="media-card__text">Esri featured the AI and GIS project I presented at the Los Angeles Geospatial Summit.</span>
        <span class="media-go">Read article</span>
      </span>
    </a>
  </div>

  <style>
    #media-coverage .media-hero,
    #media-coverage .media-card {
      overflow: hidden;
      border-radius: 18px;
      text-decoration: none !important;
      transition: transform 220ms ease, box-shadow 220ms ease;
    }
    #media-coverage .media-hero {
      position: relative;
      display: flex;
      align-items: center;
      min-height: 330px;
      margin: 0 0 1.25rem;
      border: 0;
      background: linear-gradient(90deg, rgba(9, 24, 39, .94) 0%, rgba(9, 24, 39, .72) 55%, rgba(9, 24, 39, .25) 100%), #0c2033 url("/images/media-hero.webp") center / cover;
      box-shadow: 0 18px 44px rgba(20, 40, 61, .26);
      color: #fff !important;
    }
    #media-coverage .media-hero__body {
      position: relative;
      display: block;
      max-width: 66%;
      padding: 2.2rem 2.3rem;
    }
    #media-coverage .media-hero__art {
      position: absolute;
      top: 50%;
      right: 2.2rem;
      width: 27%;
      max-width: 270px;
      transform: translateY(-50%);
    }
    #media-coverage .media-hero__spin { transform-origin: 160px 160px; }
    #media-coverage .media-meta {
      display: flex;
      flex-wrap: wrap;
      gap: .3rem .9rem;
      margin-bottom: .7rem;
      color: #58718a;
      font-size: .78rem;
      line-height: 1.4;
    }
    #media-coverage .media-meta b { color: #1b6682; }
    #media-coverage .media-hero .media-meta { color: #b9cbd9; }
    #media-coverage .media-hero .media-meta b { color: #e2b868; }
    #media-coverage .media-hero__title {
      display: block;
      color: #fff;
      font-size: clamp(1.35rem, 2.3vw, 1.85rem);
      font-weight: 700;
      line-height: 1.25;
      text-wrap: balance;
    }
    #media-coverage .media-hero__text {
      display: block;
      margin-top: .9rem;
      color: #d3dfe8;
      font-size: .95rem;
      line-height: 1.65;
    }
    #media-coverage .media-go {
      display: inline-block;
      margin-top: 1rem;
      color: #1b6682;
      font-size: .86rem;
      font-weight: 700;
    }
    #media-coverage .media-go::after {
      display: inline-block;
      margin-left: .4rem;
      content: "\2192";
      transition: transform 220ms ease;
    }
    #media-coverage .media-hero .media-go {
      margin-top: 1.3rem;
      padding: .5rem 1.1rem;
      border-radius: 999px;
      background: #e2b868;
      color: #14283d;
    }
    #media-coverage .media-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1.25rem;
    }
    #media-coverage .media-card {
      display: flex;
      flex-direction: column;
      border: 1px solid rgba(38, 69, 99, .14);
      background: #fff;
      box-shadow: 0 8px 22px rgba(20, 40, 61, .07);
      color: #2a3d50 !important;
    }
    #media-coverage .media-card__art { display: block; width: 100%; height: 168px; }
    #media-coverage .media-card--climate .media-card__art { background: linear-gradient(120deg, #14283d, #1b6682); }
    #media-coverage .media-card--data .media-card__art { background: linear-gradient(120deg, #1d2f55, #2f5f86); }
    #media-coverage .media-card--heat .media-card__art { background: linear-gradient(120deg, #1b4a5c, #b0713c); }
    #media-coverage .media-card--map .media-card__art { background: linear-gradient(120deg, #16443f, #2b7a78); }
    #media-coverage .media-card__body {
      display: flex;
      flex: 1;
      flex-direction: column;
      padding: 1.15rem 1.3rem 1.25rem;
    }
    #media-coverage .media-card__title {
      color: #14283d;
      font-size: 1.05rem;
      font-weight: 700;
      line-height: 1.35;
    }
    #media-coverage .media-card__text {
      margin-top: .55rem;
      font-size: .9rem;
      line-height: 1.6;
    }
    #media-coverage .media-card .media-go { margin-top: auto; padding-top: 1rem; }
    #media-coverage .media-hero:hover,
    #media-coverage .media-card:hover { transform: translateY(-4px); box-shadow: 0 20px 44px rgba(20, 40, 61, .2); }
    #media-coverage a:hover .media-go::after { transform: translateX(4px); }
    #media-coverage .media-hero:focus-visible,
    #media-coverage .media-card:focus-visible { outline: 3px solid #c99f53; outline-offset: 3px; }
    @media (prefers-reduced-motion: no-preference) {
      #media-coverage .media-hero__spin { animation: media-spin 24s linear infinite; }
    }
    @media (prefers-reduced-motion: reduce) {
      #media-coverage .media-hero,
      #media-coverage .media-card,
      #media-coverage .media-go::after { transition: none; }
    }
    @keyframes media-spin { to { transform: rotate(-360deg); } }
    @media (max-width: 760px) {
      #media-coverage .media-grid { grid-template-columns: 1fr; }
      #media-coverage .media-hero__body { max-width: none; padding: 1.6rem 1.4rem; }
      #media-coverage .media-hero__art { display: none; }
    }
    html[data-theme="dark"] #media-coverage .media-card { border-color: #2a2d3a; background: #1e2130; color: #b8c2cc !important; }
    html[data-theme="dark"] #media-coverage .media-card__title { color: #eef3f7; }
    html[data-theme="dark"] #media-coverage .media-card .media-meta { color: #93a4b3; }
    html[data-theme="dark"] #media-coverage .media-card .media-meta b,
    html[data-theme="dark"] #media-coverage .media-card .media-go { color: #78b8cd; }
  </style>
</section>

<section id="writing-and-reflections">
  <h2>✍️ Writing & Reflections</h2>
  <p>
    This section gathers my reading reflections, research notes, public essays,
    and thoughts from my Ph.D. journey. Compared with formal publications, these
    pieces stay closer to the process of research itself: how I read, ask
    questions, think through GeoAI, disaster resilience, and autonomous science,
    and slowly grow into a researcher through everyday practice.
  </p>

  <ul>
    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/hdapQiYII-huy9pmjt59wg" target="_blank" rel="noopener">
          Moving Toward Greater Failures!
        </a>
      </strong>
      — <em>Featured Essay, October 2026</em>
      <p style="margin-left: 1em;">
        A reflection on failure through Cao Cao after the Battle of Red Cliffs:
        reflection rarely fixes the past, but it lifts morale and gives one the
        courage to fight again and aim for greater failures.
        <a href="https://mp.weixin.qq.com/s/hdapQiYII-huy9pmjt59wg" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/usJs3j2HPjrPcmDVKcf6cg" target="_blank" rel="noopener">
          A Fantasy Novel: The Protagonist Has a Cheat Code, So What About Me?
        </a>
      </strong>
      — <em>Featured Essay, September 2026</em>
      <p style="margin-left: 1em;">
        A personal reflection on comparison, self-doubt, and finding a path of
        one’s own when other people seem to have an easier script.
        <a href="https://mp.weixin.qq.com/s/usJs3j2HPjrPcmDVKcf6cg" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/GomBzrRoo_UrxAbkbw2Ddg" target="_blank" rel="noopener">
          The 2026 World Cup: Japan, the Light of East Asia
        </a>
      </strong>
      — <em>Featured Essay, June 2026</em>
      <p style="margin-left: 1em;">
        A reflection on Japan’s football, East Asian pride, and the road through
        the 2026 FIFA World Cup in Canada, Mexico, and the United States.
        <a href="https://mp.weixin.qq.com/s/GomBzrRoo_UrxAbkbw2Ddg" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/VLMZR-tcICg2Qkl_MSJHcQ" target="_blank" rel="noopener">
          To My Father: You Taught Me Courage and Responsibility
        </a>
      </strong>
      — <em>Featured Essay, June 2026</em>
      <p style="margin-left: 1em;">
        A personal reflection on fatherhood, gratitude, courage, and the
        responsibility passed from one generation to the next.
        <a href="https://mp.weixin.qq.com/s/VLMZR-tcICg2Qkl_MSJHcQ" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/vMM1a9wQ_ry1chNy58x0pA" target="_blank" rel="noopener">
          A Touch of Pampa Blue | A Football Life
        </a>
      </strong>
      — <em>Featured Essay, July 2026</em>
      <p style="margin-left: 1em;">
        A personal reflection on football, Messi, Argentina, resilience, and
        growing through victory and defeat.
        <a href="https://mp.weixin.qq.com/s/vMM1a9wQ_ry1chNy58x0pA" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/deemE3X03aam_LTA2dljxg" target="_blank" rel="noopener">
          In the Autonomous Era, What Should a PhD Student Hold Onto?
        </a>
      </strong>
      — <em>Featured Essay, May 2026</em>
      <p style="margin-left: 1em;">
        A reading reflection on automated science, AI-assisted research,
        doctoral training, reading, courage, and creativity. As more research
        work becomes automated, I ask what a Ph.D. student should still hold
        onto.
        <a href="https://mp.weixin.qq.com/s/deemE3X03aam_LTA2dljxg" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://mp.weixin.qq.com/s/d96wzMorwGsIGaO5N3mh9A" target="_blank" rel="noopener">
          Ph.D. Year Two: Self-Mastery Makes One Strong
        </a>
      </strong>
      — <em>Ph.D. Year-Two Reflection, May 2026</em>
      <p style="margin-left: 1em;">
        A Chinese personal reflection on the second year of Ph.D. life, building
        a reading and review system, training inner strength, and learning to
        become steadier, braver, and more responsible through writing.
        <a href="https://mp.weixin.qq.com/s/d96wzMorwGsIGaO5N3mh9A" target="_blank" rel="noopener">Read Essay</a>.
      </p>
    </li>

    <li>
      <strong>
        <a href="https://github.com/AutoGeoAI4Sci/awesome-autonomous-geoai/blob/main/RESEARCH_PHILOSOPHY.md" target="_blank" rel="noopener">
          Research Philosophy: GeoAI, Disaster Resilience, and Autonomous Science
        </a>
      </strong>
      — <em>Research Philosophy</em>
      <p style="margin-left: 1em;">
        A living research philosophy document that organizes my thinking and
        judgment on GeoAI, disaster resilience, responsible AI, autonomous
        science, and long-term research questions.
        <a href="https://github.com/AutoGeoAI4Sci/awesome-autonomous-geoai/blob/main/RESEARCH_PHILOSOPHY.md" target="_blank" rel="noopener">Read Document</a>;
        <a href="https://github.com/AutoGeoAI4Sci/awesome-autonomous-geoai/blob/main/RESEARCH_PHILOSOPHY_SUMMARY_ZH.md" target="_blank" rel="noopener">中文摘要</a>.
      </p>
    </li>
  </ul>

  <div style="text-align:center; margin:30px auto 6px;">
    <img src="/images/wechat-mp-qr.png" alt="WeChat Official Account QR code" loading="lazy" decoding="async" style="width:160px; height:auto; border-radius:8px; box-shadow:0 2px 8px rgba(0,0,0,0.15);">
    <p style="margin:8px 0 0; color:#555; font-size:0.9em;">📩 扫码关注我的微信公众号 · Follow my WeChat Official Account</p>
  </div>
</section>

<section id="videos">
  <h2>🎬 Personal Moments — A glimpse into my journey beyond research</h2>
  <ul class="video-list">
    <li>
      <strong>🎓 USC Graduation Ceremony</strong>
      <p>
        A short highlight from my 2024 USC Commencement Ceremony, where I received my Master’s degree in Spatial Data Science at the University of Southern California.
      </p>
      <div class="video-wrapper">
        <iframe
          src="https://www.youtube.com/embed/30hsLMBgjcU?si=QZRSTSTG0jn2OVzQ"
          title="USC Graduation Ceremony"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen></iframe>
      </div>
    </li>

    <li>
      <strong>🪂 Skydiving Adventure — GoJump America</strong>
      <p>
        A thrilling moment from my skydiving experience in California, capturing the excitement and beauty of freefall above the Pacific Ocean.
      </p>
      <div class="video-wrapper">
        <iframe
          src="https://www.youtube.com/embed/w7AncQ7OeH4?si=0Z61Q_GexChCJzZb"
          title="Skydiving Adventure — GoJump America"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen></iframe>
      </div>
    </li>

    <li>
      <strong>🏀 NECBL Cup 2026–27 — Southwest Region with TAMU</strong>
      <p>
        Two days of highlights with Texas A&amp;M. 🥈 Southwest Region runner-up, advancing to nationals.
      </p>
      <div class="video-wrapper">
        <iframe
          src="https://www.youtube.com/embed/LgQWGfaumKg"
          title="NECBL Cup 2026–27 — Southwest Region with TAMU"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen></iframe>
      </div>
    </li>

    <li>
      <strong>🏌️ MotionMirror — See Your Form, Phase by Phase</strong>
      <p>
        A side project: golf, basketball and badminton technique analysis from one phone video (<a href="https://github.com/rayford295/motionmirror" target="_blank" rel="noopener">GitHub</a>).
      </p>
      <div class="video-wrapper">
        <iframe
          src="https://www.youtube.com/embed/Kd4xoJ1RMb0"
          title="MotionMirror — See Your Form, Phase by Phase"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen></iframe>
      </div>
    </li>

  </ul>

  <div style="text-align:center; margin:30px auto 6px;">
    <img src="/images/wechat-channels-qr.png" alt="WeChat Channels (视频号) QR code" loading="lazy" decoding="async" style="width:200px; height:auto; border-radius:10px; box-shadow:0 2px 8px rgba(0,0,0,0.15);">
    <p style="margin:8px 0 0; color:#555; font-size:0.9em;">📺 扫码关注我的微信视频号 · Follow my WeChat Channels</p>
  </div>
</section>

<style>
#videos {
  margin-top: 40px;
}

#videos h2 {
  font-size: 1.5em;
  margin-bottom: 20px;
  color: #222;
}

.video-list {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 28px 32px;
  align-items: start;
}

/* Odd count: center the last card under the row above (3 → triangle) */
.video-list li:last-child:nth-child(odd) {
  grid-column: 1 / -1;
  justify-self: center;
  width: calc(50% - 16px);
}

@media (max-width: 640px) {
  .video-list {
    grid-template-columns: 1fr;
  }
  .video-list li:last-child:nth-child(odd) {
    width: 100%;
  }
}

.video-list li {
  margin-bottom: 0;
}

.video-list p {
  margin-left: 1em;
  color: #444;
  font-size: 0.95em;
}

/* 缩小视频比例，使页面更协调 */
.video-wrapper {
  position: relative;
  padding-bottom: 52%; /* 控制视频高宽比例 */
  height: 0;
  overflow: hidden;
  max-width: 100%; /* 填满所在网格列(每行两个) */
  margin: 0 auto;
  border-radius: 10px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.15);
}

.video-wrapper iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: 0;
  border-radius: 10px;
}

.video-cover {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  padding: 0;
  border: 0;
  cursor: pointer;
  overflow: hidden;
  background: #000;
  border-radius: 10px;
}

.video-cover img {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
}

.video-cover-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.18);
  transition: background 160ms ease;
}

.video-cover:hover .video-cover-overlay,
.video-cover:focus-visible .video-cover-overlay {
  background: rgba(0, 0, 0, 0.28);
}

.video-play-icon {
  width: 68px;
  height: 68px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.25);
  position: relative;
}

.video-play-icon::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 52%;
  transform: translate(-42%, -50%);
  border-top: 16px solid transparent;
  border-bottom: 16px solid transparent;
  border-left: 24px solid #111;
}
</style>

<script>
document.querySelectorAll(".video-cover[data-video-src]").forEach(function (cover) {
  cover.addEventListener("click", function () {
    var iframe = document.createElement("iframe");
    iframe.src = cover.dataset.videoSrc;
    iframe.title = cover.dataset.videoTitle || cover.getAttribute("aria-label") || "Video player";
    iframe.setAttribute("scrolling", "no");
    iframe.setAttribute("frameborder", "0");
    iframe.setAttribute("allow", "autoplay; fullscreen; picture-in-picture");
    iframe.setAttribute("allowfullscreen", "");
    cover.replaceWith(iframe);
  });
});
</script>

<section id="personal-gallery" class="personal-gallery">
  <h2>📸 Personal Gallery — Moments That Inspire Me</h2>

  <div class="personal-gallery-grid">
    <figure>
      <img src="/images/empty-gun-dialogue.png" alt="Four consecutive dialogue frames from the film Empty Gun, with Chinese and English subtitles" loading="lazy" decoding="async">
      <figcaption>
        <br><span lang="en">“Jobs are a dead end. I don't have the patience. Either make it to the top or sink to the bottom.”</span>
      </figcaption>
    </figure>
    <figure>
      <img src="/images/godfather.png" alt="The Godfather film poster" loading="lazy" decoding="async">
      <figcaption><em>The Godfather</em> — those who see the essence of things in a second are destined for a different fate.</figcaption>
    </figure>
    <figure>
      <img src="/images/camus.jpg" alt="Albert Camus portrait" loading="lazy" decoding="async">
      <figcaption>Albert Camus — "Just walk beside me and be my friend."</figcaption>
    </figure>
    <figure>
      <img src="/images/jackie.JPG" alt="Jackie Chan portrait" loading="lazy" decoding="async">
      <figcaption>Jackie Chan — be the only one, not just the first.</figcaption>
    </figure>
    <figure>
      <img src="/images/我的团长我的团.jpg" alt="My Chief and My Regiment poster" loading="lazy" decoding="async">
      <figcaption><em>My Chief and My Regiment</em> — my favorite Chinese war drama.</figcaption>
    </figure>
    <figure>
      <img src="/images/road-not-taken-zh.png" alt="The Road Not Taken Chinese translation page" loading="lazy" decoding="async">
      <figcaption>Robert Frost — <em>The Road Not Taken</em>.</figcaption>
    </figure>
    <figure>
      <img src="/images/talk-stage-good-arrangement.png" alt="Stage performance with the phrase Everything is the best arrangement in Chinese" loading="lazy" decoding="async">
      <figcaption>On stage — "Everything is the best arrangement."</figcaption>
    </figure>
    <figure>
      <img src="/images/great-power-great-responsibility.jpg" alt="Handwritten note reading Great Power Great Responsibility pinned above a city map" loading="lazy" decoding="async">
      <figcaption><em>Spider-Man</em> — with great power comes great responsibility.</figcaption>
    </figure>
    <figure>
      <img src="/images/goro-first-class.png?v=20260923" alt="Portrait with a white giant tower and the quote A first-rate person does everything first-rate" loading="lazy" decoding="async">
      <figcaption>White Giant Tower — “A first-rate person does everything first-rate.”</figcaption>
    </figure>
    <figure>
      <img src="/images/man-of-science.png" alt="A man of science in a green shirt with the caption I am a man of science" loading="lazy" decoding="async">
      <figcaption><em>The Big Bang Theory</em> — “I am a man of science.”</figcaption>
    </figure>
    <figure>
      <a href="/images/chinese-paladin-devotion-enhanced.png?v=clean-corner" target="_blank" rel="noopener" aria-label="View the enhanced Chinese Paladin still at full size">
        <img src="/images/chinese-paladin-devotion-enhanced.png?v=clean-corner" alt="Chinese Paladin TV still with the Chinese subtitle 感情贵在专致 始终如一" width="1254" height="1254" loading="lazy" decoding="async">
      </a>
      <figcaption><em>Chinese Paladin</em> — “Love calls for devotion, steadfast from beginning to end.”</figcaption>
    </figure>
  </div>
</section>

<section id="miscellaneous" class="misc-section">
  <h2>🌎 Miscellaneous</h2>

  <p class="misc-text">
    Outside of research, I play basketball 🏀, football ⚽, golf 🏌️, and <strong>eFootball</strong>,
    enjoy poker 🎴 and talk shows 🎆, and collect <strong>trading cards</strong>, especially limited and signed cards from athletes I admire.
  </p>

  <div class="hobby-gallery">
    <figure class="hobby-card hobby-card--portrait">
      <img src="/hobby/philadelphia-76ers-autograph-card.png" alt="Signed Ladaron Philon Jr. Philadelphia 76ers rookie card" loading="lazy" decoding="async">
      <figcaption>
        <strong>Philadelphia 76ers</strong>
        <span>A signed basketball card.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card hobby-card--portrait">
      <img src="/hobby/atlanta-hawks-franchise-fabrics-card.png" alt="Topps Franchise Fabrics Atlanta Hawks card featuring a red number 4 jersey" loading="lazy" decoding="async">
      <figcaption>
        <strong>Atlanta Hawks — Franchise Fabrics</strong>
        <span>Topps player-worn memorabilia card.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card">
      <img src="/hobby/leah-macy-autograph-card.jpg" alt="Leah Macy autographed Notre Dame trading card" loading="lazy" decoding="async">
      <figcaption>
        <strong>Autographed Card</strong>
        <span>Leah Macy, Notre Dame, 48/99.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card">
      <img src="/hobby/football1.jpg" alt="Yifan's eFootball all-time XI, featuring the final dance of Lionel Messi and Cristiano Ronaldo" loading="lazy" decoding="async">
      <figcaption>
        <strong>My All-Time XI</strong>
        <span>My dream team, with Messi and Ronaldo's final dance marking the end of an era.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card">
      <img src="/hobby/cristiano-ronaldo-final-dance.png" alt="Cristiano Ronaldo's final-dance eFootball card reveal in the Portugal kit" loading="lazy" decoding="async">
      <figcaption>
        <strong>Cristiano Ronaldo: Final Dance</strong>
        <span>Cristiano Ronaldo's final-dance card reveal in the Portugal kit.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card">
      <img src="/hobby/hansen.jpg" alt="Yang Hansen trading card" loading="lazy" decoding="async">
      <figcaption>
        <strong>Yang Hansen</strong>
        <span>Jersey Relic</span>
        <span>Gifted to Love.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card hobby-card--portrait">
      <img src="/hobby/kylian-mbappe-177-299.jpg" alt="Kylian Mbappé Real Madrid trading card, serial numbered 177/299" loading="lazy" decoding="async">
      <figcaption>
        <strong>Kylian Mbappé</strong>
        <span>Real Madrid, 177/299.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card">
      <img src="/hobby/marcus-smart-relic.jpg" alt="Marcus Smart Memphis Grizzlies game-used relic trading card" loading="lazy" decoding="async">
      <figcaption>
        <strong>Game-Used Relic</strong>
        <span>Marcus Smart, Memphis Grizzlies.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card hobby-card--portrait">
      <img src="/hobby/lionel-messi-071-825.jpg" alt="Lionel Messi Road to FIFA World Cup 2026 trading card, serial numbered 071/825" loading="lazy" decoding="async">
      <figcaption>
        <strong>Lionel Messi</strong>
        <span>Road to FIFA World Cup 2026, 071/825.</span>
      </figcaption>
    </figure>
    <figure class="hobby-card hobby-card--portrait">
      <img src="/hobby/tomas-hubschman-autograph.jpg" alt="Tomas Hübschman Czechia signed Road to FIFA World Cup 2026 trading card" loading="lazy" decoding="async">
      <figcaption>
        <strong>Autographed Card</strong>
        <span>Tomas Hübschman, Czechia.</span>
      </figcaption>
    </figure>
  </div>

  <div class="visitor-map-wrap" data-visitor-map>
    <div class="visitor-map-fallback" role="status" hidden>
      <svg class="visitor-map-fallback__map" viewBox="0 0 320 160" aria-hidden="true" focusable="false">
        <path d="M48 65c10-17 32-29 55-28 15 1 27 6 38 15 7 6 16 8 27 6 15-3 29 1 41 10 13 9 27 11 43 6 13-4 26-2 36 6 9 8 14 19 14 31 0 14-7 26-19 34-13 9-30 10-45 3-13-6-27-6-40 0-18 8-39 7-56-3-11-6-24-7-36-3-16 6-34 4-47-7-20-16-24-45-11-70Z" />
        <circle cx="86" cy="69" r="5" />
        <circle cx="143" cy="91" r="4" />
        <circle cx="206" cy="75" r="5" />
        <circle cx="252" cy="104" r="4" />
      </svg>
      <div>
        <strong>Visitor Map</strong>
        <span>Live visitor map is temporarily unavailable.</span>
      </div>
    </div>
    <div class="visitor-map-widgets">
      <div class="visitor-map-flat" data-visitor-widget>
        <script type="text/javascript" id="mapmyvisitors" src="//mapmyvisitors.com/map.js?d=Qrv5eIcxwcPpgsi2Ge8d293SVIT9aODPJGzL0ZRIB-c&cl=ffffff&w=a"></script>
        <div class="visitor-map-total" data-visitor-total hidden>
          <span data-visitor-total-value></span> total pageviews
        </div>
      </div>
    </div>
  </div>

  <script>
  (function () {
    var container = document.querySelector("[data-visitor-map]");
    if (!container) {
      return;
    }

    var fallback = container.querySelector(".visitor-map-fallback");
    var widgets = Array.prototype.slice.call(container.querySelectorAll("[data-visitor-widget]"));
    var total = container.querySelector("[data-visitor-total]");
    var totalValue = container.querySelector("[data-visitor-total-value]");

    // A widget is "live" once MapMyVisitors injects a non-script element
    // (the map or globe image/anchor) beside its script tag.
    function hasLiveMap() {
      return widgets.some(function (widget) {
        return Array.prototype.some.call(widget.children, function (child) {
          return child.tagName !== "SCRIPT" && !child.hasAttribute("data-visitor-total");
        });
      });
    }

    function refreshFallback() {
      var live = hasLiveMap();
      if (fallback) {
        fallback.hidden = live;
      }
      if (total) {
        total.hidden = !(live && totalValue.textContent);
      }
    }

    window.addEventListener("load", function () {
      window.setTimeout(refreshFallback, 1200);
    });
    window.setTimeout(refreshFallback, 4000);

    if (totalValue) {
      fetch("/data/visitor-stats.json", { cache: "no-store" })
        .then(function (response) {
          if (!response.ok) {
            throw new Error("Visitor statistics are unavailable.");
          }
          return response.json();
        })
        .then(function (stats) {
          var count = Number(stats.total_pageviews);
          if (!Number.isFinite(count)) {
            throw new Error("Visitor statistics contain no total.");
          }
          totalValue.textContent = count.toLocaleString();
          refreshFallback();
        })
        .catch(function () {
          totalValue.textContent = "";
          refreshFallback();
        });
    }
  }());
  </script>

</section>
