---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 1
# Each project file in _projects/ sets `category:` to one of the keys below;
# sections are shown in this order, and cards inside a section by `importance`.
# A card shows the file's video (or img), title, organization, location, period,
# description (one sentence), keywords, and a "Details" link followed by its `links:`.
# A card video plays muted and on loop while it is on screen: keep it a short clip.
project_sections:
  - key: research
    heading: research projects
  - key: course
    heading: course projects
  - key: work
    heading: work experience
---

<!-- pages/projects.md -->
<div class="projects project-cards">
{% for section in page.project_sections %}
  {% assign section_projects = site.projects | where: "category", section.key | sort: "importance" %}
  {% if section_projects.size > 0 %}
  <a id="{{ section.key }}" href=".#{{ section.key }}">
    <h2 class="category">{{ section.heading }}</h2>
  </a>
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in section_projects %}
      {% assign project_url = project.url | relative_url %}
      <div class="col">
        <div class="card h-100 hoverable">
          {% if project.video %}
            <video class="card-img-top card-video" src="{{ project.video | relative_url }}" muted loop playsinline preload="metadata" aria-label="{{ project.title | escape }} video"></video>
          {% elsif project.img %}
            {% assign alt_text = project.title | escape %}
            {%
              include figure.liquid
              loading="eager"
              path=project.img
              sizes="400px"
              alt=alt_text
              class="card-img-top"
            %}
          {% endif %}
          <div class="card-body">
            <h2 class="card-title"><a class="card-main-link" href="{{ project_url }}">{{ project.title }}</a></h2>
            <p class="card-meta">
              {% if project.organization %}<strong>{{ project.organization }}</strong><br>{% endif %}
              {% if project.location %}<i class="fa-solid fa-location-dot"></i> {{ project.location }}{% endif %}
              {% if project.location and project.period %}&nbsp;·&nbsp;{% endif %}
              {% if project.period %}{{ project.period }}{% endif %}
            </p>
            <p class="card-text">{{ project.description }}</p>
            <div class="card-bottom">
              {% if project.keywords %}
                <ul class="project-keywords">
                  {% for keyword in project.keywords %}<li>{{ keyword }}</li>{% endfor %}
                </ul>
              {% endif %}
              <p class="project-links">
                <a href="{{ project_url }}">Details</a>
                {%- for link in project.links -%}
                  <span class="sep">|</span><a href="{{ link.url }}" target="_blank" rel="noopener">{{ link.name }}</a>
                {%- endfor -%}
              </p>
            </div>
          </div>
        </div>
      </div>
    {% endfor %}
  </div>
  {% endif %}
{% endfor %}
</div>

<script>
  // Card videos play only while on screen, and not at all for people who ask for reduced motion.
  (function () {
    var videos = document.querySelectorAll(".project-cards video.card-video");
    if (!videos.length || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
    if (!("IntersectionObserver" in window)) {
      videos.forEach(function (v) { v.autoplay = true; v.play().catch(function () {}); });
      return;
    }
    var observer = new IntersectionObserver(function (entries) {
      entries.forEach(function (entry) {
        if (entry.isIntersecting) entry.target.play().catch(function () {});
        else entry.target.pause();
      });
    }, { threshold: 0.25 });
    videos.forEach(function (v) { observer.observe(v); });
  })();
</script>

<style>
  /* Section headings: bold and on the left (the theme puts them on the right, in light grey) */
  .project-cards h2.category {
    text-align: left;
    font-weight: 700;
    font-size: 1.5rem;
    color: var(--global-text-color);
    padding-bottom: 0.4rem;
  }
  .project-cards a:has(> h2.category):hover {
    text-decoration: none;
  }
  /* Same card frame as the volunteering page */
  .project-cards .card {
    position: relative; /* anchor for the title link that covers the card */
    overflow: hidden;
  }
  .project-cards .card figure {
    margin: 0;
  }
  .project-cards .card img.card-img-top,
  .project-cards .card video.card-img-top {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
  .project-cards .card-body {
    display: flex;
    flex-direction: column;
  }
  .project-cards .card-title {
    font-size: 1.15rem;
  }
  .project-cards .card-title a {
    color: inherit;
  }
  /* The whole card opens the project page; the links at the bottom sit above this layer */
  .project-cards .card-title a::after {
    content: "";
    position: absolute;
    inset: 0;
    z-index: 1;
  }
  .project-cards .card:hover .card-title {
    color: var(--global-theme-color);
  }
  .project-cards .card-meta {
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }
  .project-cards .card-meta i {
    color: var(--global-theme-color);
  }
  /* Keywords and links stay at the bottom, lined up across a row */
  .project-cards .card-bottom {
    margin-top: auto;
  }
  .project-cards .project-keywords {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    list-style: none;
    padding: 0;
    margin: 0 0 0.75rem;
  }
  .project-cards .project-keywords li {
    font-size: 0.78rem;
    line-height: 1.2;
    padding: 0.3rem 0.65rem;
    border-radius: 999px;
    border: 1px solid var(--global-divider-color);
    background-color: color-mix(in srgb, var(--global-theme-color) 7%, transparent);
    color: var(--global-text-color);
  }
  .project-cards .project-links {
    position: relative;
    z-index: 2;
    margin: 0;
    font-weight: 600;
  }
  .project-cards .project-links a {
    color: var(--global-theme-color);
  }
  .project-cards .project-links a:hover {
    text-decoration: underline;
  }
  .project-cards .project-links .sep {
    margin: 0 0.5rem;
    font-weight: 400;
    color: var(--global-text-color-light);
  }
</style>
