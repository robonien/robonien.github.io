---
layout: page
title: World Model for Aerial Manipulation
description: JEPA world models that plan from wrist-camera images, with a learned latent subgoal generator for long-horizon pick-and-place.
# img: assets/img/projects/aerial-manipulation.jpg  # TODO: card thumbnail
importance: 1
category: research
organization: AMR Lab, TU Delft
location: Delft, Netherlands
period: Oct 2026 – present
keywords: [JEPA, World Models, Isaac Lab, Aerial Manipulation]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

**[AMR Lab](https://autonomousrobots.nl/), TU Delft** · Advisor: [Dr. Sihao Sun](https://sihaosun.github.io/) · Oct 2026 – present

## Overview

<!-- TODO: 2–3 sentences on the problem and why it matters, in your own words. -->

A hierarchical framework for aerial manipulation: a JEPA world model uses wrist-camera images to plan end-effector trajectories toward a goal image, and a low-level whole-body controller tracks them.

## What I did

- Benchmarked three JEPA-based world models (LeWM, hierarchical JEPA, LeWAM) on an under-actuated aerial manipulator in AM-Bench (Isaac Lab).
- Showed that training on data collected with the controller in the loop raises grasp success from **23% to 83%**.
- Found that latent distance to the final goal is unreliable over long horizons (ranking accuracy 0.78, vs. 0.98 for nearby goals).
- Added a learned latent subgoal generator so ~10 s pick-and-place runs from only the final goal image, reaching **90–93% success** (36–37/40 held-out episodes).

{% comment %}
TODO: add a figure or video. Put the file in assets/img/ (or assets/video/), then move this block
out of the comment tags:

## Media

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/aerial-1.jpg" title="..." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Caption here.</div>

## Links

- [Paper](https://...) · [Code](https://...) · [Video](https://...)
{% endcomment %}
