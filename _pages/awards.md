---
layout: page
permalink: /awards/
title: awards
description: Honors and awards. Edit the list in _data/awards.yml.
nav: true
nav_order: 4
---

<!-- Content comes from _data/awards.yml. You normally don't need to edit this file. -->

<div class="cv awards">
  {% for group in site.data.awards %}
    <div class="card mt-3 p-3">
      <h3 class="card-title font-weight-medium">{{ group.category }}</h3>
      <ul class="card-text font-weight-light list-group list-group-flush">
        {% for award in group.items %}
          <li class="list-group-item">
            <div class="row">
              <div class="col-xs-2 col-sm-2 col-md-2 text-center date-column">
                {% if award.date %}
                  <span class="badge font-weight-bold text-uppercase align-middle" style="min-width: 75px">{{ award.date }}</span>
                {% endif %}
              </div>
              <div class="col-xs-10 col-sm-10 col-md-10 mt-2 mt-md-0">
                <h6 class="title font-weight-bold ml-1 ml-md-4">
                  {% if award.url %}
                    <a href="{{ award.url }}">{{ award.title }}</a>
                  {% else %}
                    {{ award.title }}
                  {% endif %}
                </h6>
                {% if award.awarder %}
                  <h6 class="ml-1 ml-md-4" style="font-size: 0.95rem">{{ award.awarder }}</h6>
                {% endif %}
                {% if award.summary %}
                  <p class="ml-1 ml-md-4">{{ award.summary | markdownify | remove: '<p>' | remove: '</p>' }}</p>
                {% endif %}
                {% if award.image %}
                  <div class="ml-1 ml-md-4 award-image">
                    {% include figure.liquid path=award.image class="img-fluid rounded z-depth-1" alt=award.title zoomable=true %}
                  </div>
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
  /* Same list styling as the CV page (al-folio-cv.css is only loaded on /cv/) */
  .cv ul.list-group {
    margin: 0;
    padding: 0;
    list-style: none;
  }
  .cv ul.list-group > li.list-group-item {
    padding: 0.5rem 0.75rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .cv ul.list-group-flush > li.list-group-item:last-child {
    border-bottom: 0;
  }
  .awards .award-image {
    max-width: 320px;
  }
</style>
