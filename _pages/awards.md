---
layout: page
permalink: /awards/
title: awards
nav: true
nav_order: 4
images:
  lightbox2: true # clicking a square picture opens the whole photo
---

<!-- Content comes from _data/awards.yml. You normally don't need to edit this file. -->

<div class="cv awards">
  {% for group in site.data.awards %}
    <div class="card mt-3 p-3">
      <h3 class="card-title font-weight-medium">{{ group.category }}</h3>
      <ul class="card-text font-weight-light list-group list-group-flush">
        {% for award in group.items %}
          <li class="list-group-item">
            <div class="award-row">
              <div class="award-thumb">
                {% if award.image %}
                  {% assign thumb = award.thumbnail | default: award.image %}
                  {% assign alt_text = award.title | escape %}
                  <a href="{{ award.image | relative_url }}" data-lightbox="awards" data-title="{{ alt_text }}">
                    {% include figure.liquid path=thumb sizes="100px" class="rounded z-depth-1" alt=alt_text %}
                  </a>
                {% else %}
                  <div class="award-thumb-placeholder rounded"><i class="fa-solid fa-award"></i></div>
                {% endif %}
              </div>
              <div class="award-body">
                <h6 class="title font-weight-bold">
                  {% if award.url %}
                    <a href="{{ award.url }}">{{ award.title }}</a>
                  {% else %}
                    {{ award.title }}
                  {% endif %}
                </h6>
                {% if award.date %}
                  <p class="award-date">{{ award.date }}</p>
                {% endif %}
                {% if award.awarder %}
                  <h6 class="award-awarder">{{ award.awarder }}</h6>
                {% endif %}
                {% if award.summary %}
                  <p class="award-summary">{{ award.summary | markdownify | remove: '<p>' | remove: '</p>' }}</p>
                {% endif %}
              </div>
            </div>
          </li>
        {% endfor %}
      </ul>
    </div>
  {% endfor %}
</div>

<style>
  /* Same list styling as al-folio's CV layout (its al-folio-cv.css isn't loaded on this page) */
  .cv ul.list-group {
    margin: 0;
    padding: 0;
    list-style: none;
  }
  .cv ul.list-group > li.list-group-item {
    padding: 0.75rem 0.75rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .cv ul.list-group-flush > li.list-group-item:last-child {
    border-bottom: 0;
  }

  /* Each award: a square picture on the left, the text on the right */
  .awards .award-row {
    display: flex;
    align-items: flex-start;
    gap: 1.25rem;
  }
  .awards .award-thumb {
    flex: 0 0 90px;
    width: 90px;
  }
  .awards .award-thumb figure {
    margin: 0;
  }
  .awards .award-thumb img,
  .awards .award-thumb-placeholder {
    display: block;
    width: 90px;
    height: 90px;
    aspect-ratio: 1 / 1;
    object-fit: cover;
  }
  .awards .award-thumb-placeholder {
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: var(--global-bg-color);
    border: 1px solid var(--global-divider-color);
    color: var(--global-theme-color);
    font-size: 2rem;
  }
  .awards .award-body {
    flex: 1 1 auto;
    min-width: 0;
  }
  .awards .award-body .title {
    margin-bottom: 0.15rem;
  }
  .awards .award-date {
    margin-bottom: 0.35rem;
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--global-theme-color);
  }
  .awards .award-awarder {
    font-size: 0.95rem;
  }
  .awards .award-summary {
    margin-bottom: 0;
  }
  @media (max-width: 575px) {
    .awards .award-row {
      gap: 0.9rem;
    }
    .awards .award-thumb,
    .awards .award-thumb img,
    .awards .award-thumb-placeholder {
      flex-basis: 64px;
      width: 64px;
      height: 64px;
    }
    .awards .award-thumb-placeholder {
      font-size: 1.5rem;
    }
  }
</style>
