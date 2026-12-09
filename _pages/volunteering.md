---
layout: page
permalink: /volunteering/
title: volunteering
description: International volunteer service. Edit the entries in _data/volunteering.yml.
nav: true
nav_order: 3
---

<!-- TODO: Write a short intro in your own words. Entries below come from _data/volunteering.yml. -->

In 2024 I was selected as one of National Tsing Hua University's **International Public Service Leaders** and represented the university in volunteer service in Kenya and Eswatini.

<div class="cv volunteering">
  <div class="card mt-3 p-3">
    <ul class="card-text font-weight-light list-group list-group-flush">
      {% for entry in site.data.volunteering %}
        <li class="list-group-item">
          <div class="row">
            <div class="col-xs-2 col-sm-2 col-md-2 text-center date-column">
              {% if entry.date %}
                <span class="badge font-weight-bold text-uppercase align-middle" style="min-width: 75px">{{ entry.date }}</span>
              {% endif %}
              {% if entry.location and entry.location != '' %}
                <p class="location">
                  <i class="fa-solid fa-location-dot iconlocation"></i>
                  {{ entry.location }}
                </p>
              {% endif %}
            </div>
            <div class="col-xs-10 col-sm-10 col-md-10 mt-2 mt-md-0">
              <h6 class="title font-weight-bold ml-1 ml-md-4">{{ entry.role }}</h6>
              {% if entry.organization %}
                <h6 class="ml-1 ml-md-4" style="font-size: 0.95rem">{{ entry.organization }}</h6>
              {% endif %}
              {% if entry.summary %}
                <p class="ml-1 ml-md-4">{{ entry.summary | markdownify | remove: '<p>' | remove: '</p>' }}</p>
              {% endif %}
              {% if entry.highlights %}
                <ul class="items">
                  {% for item in entry.highlights %}
                    <li>{{ item | markdownify | remove: '<p>' | remove: '</p>' }}</li>
                  {% endfor %}
                </ul>
              {% endif %}
              {% if entry.recognition %}
                <div class="ml-1 ml-md-4 recognition">
                  {% for item in entry.recognition %}
                    <p><i class="fa-solid fa-award iconlocation"></i> {{ item | markdownify | remove: '<p>' | remove: '</p>' }}</p>
                  {% endfor %}
                </div>
              {% endif %}
              {% if entry.photos %}
                <div class="row mt-3 ml-1 ml-md-4">
                  {% for photo in entry.photos %}
                    <div class="col-sm mt-3 mt-md-0">
                      {%
                        include figure.liquid path=photo.path class="img-fluid rounded z-depth-1" alt=photo.caption caption=photo.caption
                        zoomable=true
                      %}
                    </div>
                  {% endfor %}
                </div>
              {% endif %}
            </div>
          </div>
        </li>
      {% endfor %}
    </ul>
  </div>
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
  .volunteering p.location {
    font-size: 0.7rem;
    white-space: nowrap;
  }
  .volunteering i.iconlocation {
    color: var(--global-theme-color);
    font-size: 0.8rem;
  }
  .volunteering .recognition p {
    margin-bottom: 0.25rem;
    font-size: 0.9rem;
  }
</style>
