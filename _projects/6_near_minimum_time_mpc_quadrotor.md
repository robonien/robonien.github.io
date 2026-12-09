---
layout: project
title: Near-Minimum-Time MPC-based Quadrotor Navigation
description: A hierarchical planner–controller for fast, obstacle-avoiding quadrotor flight in gym-pybullet-drones, from near-minimum-time trajectory optimization to nonlinear MPC and SE(3) control.
video: assets/video/near-minimum-time-mpc-card.mp4 # card video: short, muted loop (or use img: for a picture)
importance: 6
category: course
organization: Planning & Decision Making (RO47005), TU Delft
location: Delft, Netherlands
period: Q2 2026
advisor: "Prof. Javier Alonso-Mora"
keywords: [Nonlinear MPC, Trajectory Optimization, Quadrotor, SE(3) Control, gym-pybullet-drones]
links: # shown on the card after "Details"; one entry per link
  - name: Code
    url: https://github.com/robonien/pdm-final-project-g6
related_publications: false
---

## Overview

<!-- TODO: 2–3 sentences on the problem and why it matters, in your own words. -->

A hierarchical planner–controller for fast, obstacle-avoiding indoor flight in gym-pybullet-drones: a near-minimum-time global trajectory is optimized on a known map, and a nonlinear MPC tracks it while avoiding obstacles that were not on the map.

## What I did

- Designing near-minimum-time global trajectory optimization on a known map, tracked by a nonlinear MPC that avoids unforeseen obstacles.
- The stack ends in a geometric SE(3) tracking controller (cascaded position/attitude loops and motor mixing) that consumes the full MPC prediction as time-indexed feedforward references.

{% comment %}
TODO: add a figure or video (put the file in assets/img/project/ or assets/video/), then move this
block out of the comment tags:

## Media

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/project/quadrotor.jpg" title="..." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Caption here.</div>
{% endcomment %}
