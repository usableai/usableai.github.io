---
layout: page
title: Multimodal Situation Awareness and Reasoning toward World Modeling
subtitle: '<span class="aix-subtitle">From fundamental research to <em>real-world impact</em></span>'
---

<section class="aix-hero">
  <span class="aix-hero__eyebrow">Research lab · Chalmers University of Technology · Since 2023</span>
  <p class="aix-hero__lede">
    The ability to reason about the world, predict how it may change, and anticipate the consequences of different actions requires an understanding of how the world works. In AI, this understanding can be represented through a world model that captures the relationships, interactions, and underlying principles governing how the world evolves.
  </p>
  <p class="aix-hero__lede">
    Multimodal perception provides a foundation for developing this understanding by integrating different forms of information, such as images, text, audio, and sensor measurements. Comprehending what these observations mean and projecting how a situation may evolve also require the integration of knowledge and rules, including physical laws, domain-specific principles, and relationships between entities and events.
  </p>
  <p class="aix-hero__lede">
    At AIXLab, we develop methods for multimodal perception, including representation learning, multimodal fusion, and spatial and temporal understanding. We also investigate how knowledge and rules can be represented, learned, and integrated into AI systems to enable reasoning, prediction, and decision-making in complex and dynamic environments, particularly when observations are incomplete, uncertain, or contradictory.
  </p>
  <p class="aix-hero__lede">
    Through close collaboration with partners in healthcare, transportation, manufacturing, and emergency response, we evaluate our methods in real-world settings, investigate their generalizability across domains, and translate fundamental research into practical applications with societal and industrial impact. Our goal is to enable AI systems to continually refine their understanding of the world by discovering new knowledge, testing their assumptions, and learning from their interactions with the environment.
  </p>
</section>

<div class="aix-section-label">What we work on</div>
<h2 class="aix-section-title">Research domains</h2>

<div class="aix-grid">
  {% assign domains = site.data.projects | map: "domain" | uniq %}
  {% for domain in domains %}
    {% assign domain_projects = site.data.projects | where: "domain", domain %}
    {% assign active_count = domain_projects | where: "status", "active" | size %}
    <div class="aix-card">
      <h3 style="margin-top:0">{{ domain }}</h3>
      <p class="aix-project-card__meta">
        <strong>{{ active_count }}</strong> active project{% if active_count != 1 %}s{% endif %}
        · {{ domain_projects | size }} total
      </p>
      <p class="aix-project-card__desc" style="font-size:.95rem">
        {% case domain %}
          {% when "Emergency Management" %}Digital twins and decision support for emergency response and situational awareness.
          {% when "Healthcare & Medicine" %}LLM-based clinical decision support and AI-driven telemonitoring for heart failure care.
          {% when "Automotive" %}Foundation models for vehicle behavior, LLMs for automotive software engineering.
          {% when "Transport & Infrastructure" %}Inclusive mobility, digital twins of transport systems, pavement maintenance.
          {% when "Building" %}AI for circular construction, sustainable renovation, and urban planning.
          {% when "Sustainability" %}Data-driven methods for climate and sustainability analysis.
        {% endcase %}
      </p>
      <p style="margin-bottom:0"><a href="/projects#{{ domain | slugify }}">See projects →</a></p>
    </div>
  {% endfor %}
</div>

<div class="aix-section-label">Selected research</div>

<section class="aix-figure">
  <h2 class="aix-section-title">Agentic AI across the automotive software lifecycle</h2>
  <p class="aix-figure__sub">LLM agents mapped to the phases they target, from code generation to Go/No-Go release decisions, closed by a re-engineering and optimization loop. Developed and evaluated with Volvo.</p>
  {% include fig-automotive-lifecycle.svg %}
</section>

<section class="aix-figure">
  <h2 class="aix-section-title">Multimodal knowledge-intensive systems</h2>
  <p class="aix-figure__sub">Vision, language, sensor, and geospatial inputs flow through perception and knowledge-grounded reasoning to safety-critical decisions.</p>
  {% include fig-knowledge-system.svg %}
</section>
