---
layout: project
title: World Model for Aerial Manipulation
description: JEPA world models that plan from wrist-camera images, with a learned latent subgoal generator for long-horizon pick-and-place.
video: assets/video/aerial-manipulation-card.mp4 # card video: short, muted loop (or use img: for a picture)
importance: 1
category: research
organization: AMR Lab, TU Delft
location: Delft, Netherlands
period: Oct 2026 – present
advisor: "[Dr. Sihao Sun](https://sihaosun.github.io/) ([AMR Lab](https://autonomousrobots.nl/), TU Delft)"
keywords: [JEPA, World Models, Isaac Lab, Aerial Manipulation]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

## Overview

<!-- TODO: 2–3 sentences on the problem and why it matters, in your own words. -->

A hierarchical framework for aerial manipulation: a JEPA world model uses wrist-camera images to plan end-effector trajectories toward a goal image, and a low-level whole-body controller tracks them.

## What I did

- Benchmarked three JEPA-based world models (LeWM, hierarchical JEPA, LeWAM) on an under-actuated aerial manipulator in AM-Bench (Isaac Lab).
- Showed that training on data collected with the controller in the loop raises grasp success from **23% to 83%**.
- Found that latent distance to the final goal is unreliable over long horizons (ranking accuracy 0.78, vs. 0.98 for nearby goals).
- Added a learned latent subgoal generator so ~10 s pick-and-place runs from only the final goal image, reaching **90–93% success** (36–37/40 held-out episodes).

## Results

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/osprey-closed-loop-can-pick.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>
<div class="caption">
  Osprey, an under-actuated quadrotor with a 2-DoF arm, picks a can and places it in a bowl in MuJoCo. A residual MPC tracks replayed UMI end-effector demonstrations in closed loop, here with side, oblique (45°) and top-down grasps. Inset: wrist camera.
</div>

{% comment %}
TODO: fill in and move out of the comment tags:

## Links

- [Paper](https://...) · [Code](https://...) · [Video](https://...)
{% endcomment %}
