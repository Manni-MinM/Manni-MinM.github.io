---
layout: archive
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}

<div class="alf-content alf-cv" markdown="1">

[Download CV (PDF, updated December 2026)](/files/Manni_Moghimi_CV.pdf){: .alf-btn .alf-btn-primary}

## Education

<ul class="alf-edu">
  <li>
    <span><strong>Ph.D. in Computer Science</strong>, University of California, Santa Barbara<br><em>Advised by Prof. Arpit Gupta · GPA: 4.0/4.0</em></span>
    <span class="alf-edu-date">Sep 2025 – Jun 2030 (expected)</span>
  </li>
  <li>
    <span><strong>B.S. in Computer Engineering</strong>, Amirkabir University of Technology</span>
    <span class="alf-edu-date">2020 – 2025</span>
  </li>
</ul>

## Research

<ul class="alf-edu">
  <li>
    <span><strong>Pramana</strong>, Project lead · UC Santa Barbara<br>A platform that builds real-world network datasets by running actual applications under controlled and diverse network conditions. I currently lead the project; I co-authored the HotNets 2026 paper and presented it at the poster session.</span>
    <span class="alf-edu-date">2026 – present</span>
  </li>
  <li>
    <span><strong>NetVibe</strong>, Project lead · UC Santa Barbara<br>A platform that continuously measures network quality, with lightweight probes that turn measurement into user-readable insights, such as a network quality score, call and gaming readiness, and congestion events, on about 0.68 GB per sensor per month. The project spans multiple research tracks and a real product; I lead it and manage a team of up to five students.</span>
    <span class="alf-edu-date">2025 – present</span>
  </li>
  <li>
    <span><strong>KubeDSM</strong>, Undergraduate researcher · Amirkabir University of Technology<br>Kubernetes scheduling and live migration for cloud-assisted edge clusters (<em>Cluster Computing</em>, 2026). I designed the experiments and ran the evaluation. Advised by Prof. Mahmoud Momtazpour.</span>
    <span class="alf-edu-date">2025 – 2026</span>
  </li>
</ul>

## Industry Experience

<ul class="alf-edu">
  <li>
    <span><strong>Sotoon</strong>, Software Engineer, AI Team · Tehran, Iran<br>Built the Airflow-on-Kubernetes infrastructure for an AI pipeline that inferred customer experience from support calls.</span>
    <span class="alf-edu-date">2022 – 2023</span>
  </li>
</ul>

## Publications

<ol class="alf-pubs">
{% for post in site.publications reversed %}
  {% include archive-single-paper-custom.html %}
{% endfor %}
</ol>

## Skills

<ul class="alf-skills">
  <li><strong>Languages:</strong> Go, Python, TypeScript, Rust, Java, SQL, Bash</li>
  <li><strong>Backend:</strong> FastAPI, Flask, SQLAlchemy, Pydantic, WebSockets, Protobuf, OAuth/JWT</li>
  <li><strong>Frontend and Desktop:</strong> React, Next.js, Tailwind CSS, Vite, Tauri, shadcn/ui</li>
  <li><strong>Infrastructure:</strong> Google Cloud, AWS, Pulumi, Docker, Kubernetes, Helm, GitHub Actions, Prometheus, Grafana</li>
  <li><strong>Data:</strong> PostgreSQL, ClickHouse, InfluxDB, Redis</li>
  <li><strong>AI and Automation:</strong> LangChain, LangGraph, Agentic Pipelines, MCP, Playwright</li>
</ul>

</div>
