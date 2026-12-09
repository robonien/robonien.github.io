---
layout: page
permalink: /volunteering/
title: volunteering
nav: true
nav_order: 3
---

<!-- Each card is one file in _volunteering/; clicking it opens that file as its own page.
     Cards are ordered by `importance` (1 = first). -->

{% assign entries = site.volunteering | sort: "importance" %}

<div class="projects volunteering">
  <div class="row row-cols-1 row-cols-md-2">
    {% for entry in entries %}
      <div class="col">
        <a href="{{ entry.url | relative_url }}">
          <div class="card h-100 hoverable">
            {% if entry.img %}
              {% assign alt_text = entry.title | escape %}
              {%
                include figure.liquid
                loading="eager"
                path=entry.img
                sizes="400px"
                alt=alt_text
                class="card-img-top"
              %}
            {% else %}
              <div class="card-img-placeholder" aria-hidden="true">
                <i class="{{ entry.icon | default: 'fa-solid fa-hand-holding-heart' }}"></i>
              </div>
            {% endif %}
            <div class="card-body">
              <h2 class="card-title">{{ entry.title }}</h2>
              <p class="card-meta">
                {% if entry.organization %}<strong>{{ entry.organization }}</strong><br>{% endif %}
                {% if entry.location %}<i class="fa-solid fa-location-dot"></i> {{ entry.location }}{% endif %}
                {% if entry.location and entry.period %}&nbsp;·&nbsp;{% endif %}
                {% if entry.period %}{{ entry.period }}{% endif %}
              </p>
              {% if entry.description %}<p class="card-text">{{ entry.description }}</p>{% endif %}
            </div>
          </div>
        </a>
      </div>
    {% endfor %}
  </div>
</div>

<style>
  /* Card picture: same 16:9 frame on every card, cropped from the middle of the photo */
  .volunteering .card {
    overflow: hidden; /* round the picture's top corners with the card */
  }
  .volunteering .card figure {
    margin: 0;
  }
  .volunteering .card img.card-img-top {
    display: block;
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
  /* Card without a picture: same 16:9 frame with an icon (front matter `icon`), so rows stay aligned */
  .volunteering .card-img-placeholder {
    display: flex;
    align-items: center;
    justify-content: center;
    aspect-ratio: 16 / 9;
    background: color-mix(in srgb, var(--global-theme-color) 10%, transparent);
    color: var(--global-theme-color);
    font-size: 3rem;
  }
  .volunteering .card-title {
    font-size: 1.15rem;
  }
  .volunteering .card-meta {
    font-size: 0.85rem;
    color: var(--global-text-color-light);
  }
  .volunteering .card-meta i {
    color: var(--global-theme-color);
  }
</style>
