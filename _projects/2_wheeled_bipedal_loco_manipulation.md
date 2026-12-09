---
layout: page
title: Wheeled Bipedal Loco-Manipulation
description: A diffusion-policy planner on top of an RL whole-body controller for a wheeled bipedal robot with a 6-DoF arm, plus iPhUMI, an iPhone-based handheld data-collection gripper.
video: assets/video/wheeled-bipedal-card.mp4 # card video: short, muted loop (or use img: for a picture)
importance: 2
category: research
organization: CSL @ Taipei Tech & REx Lab @ MIT
location: Remote
period: Jun 2026 – present
keywords: [Diffusion Policy, Reinforcement Learning, Isaac Lab, MuJoCo, UMI]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

**[CSL @ Taipei Tech](https://www.csltaipeitech.com/) & [REx Lab @ MIT](https://roboticexplorationlab.org/) (remote)** · Advisors: Morris Chen, [Juan Alvarez-Padilla](https://juanalvarezpadilla.com/) · Jun 2026 – present

## Overview

<!-- TODO: 2–3 sentences on the goal of the project, in your own words. -->

A hierarchical planner–controller stack for loco-manipulation: a high-level diffusion policy generates end-effector trajectories, and an RL whole-body controller tracks them on a wheeled bipedal robot with a 6-DoF arm.

## What I did

- Trained an RL whole-body controller in Isaac Lab enabling dynamic loco-manipulation; validated robustness via sim2sim in MuJoCo. Sim2real deployment is in progress.
- Built **iPhUMI**, an iPhone-based UMI handheld gripper for in-the-wild human demonstration collection, producing the training data for manipulation policies.
- Trained a high-level diffusion policy that generates end-effector trajectories for the RL whole-body controller to track.

{% comment %}
TODO: add sim/real videos or photos of iPhUMI. If assets/video/pineapple-v3-pick-up.mp4 belongs
to this project, move this block out of the comment tags:

## Media

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/pineapple-v3-pick-up.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>
<div class="caption">Caption here.</div>

## Links

- [Code](https://...) · [Video](https://...)
{% endcomment %}
