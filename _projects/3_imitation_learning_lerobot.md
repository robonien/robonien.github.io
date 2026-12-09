---
layout: page
title: Imitation Learning on Low-Cost Robot Arms
description: Training and benchmarking ACT and Diffusion policies on Koch arms with LeRobot, with open-sourced demonstration data.
video: assets/video/lerobot-shape-sorting-act.mp4 # card video: short, muted loop (or use img: for a picture)
importance: 3
category: research
organization: CSL @ Taipei Tech
location: Taipei, Taiwan
period: Jul – Aug 2025
keywords: [LeRobot, ACT, Diffusion Policy, Imitation Learning, Hugging Face]
# links: # shown on the card after "Details"; one entry per link
#   - name: Dataset
#     url: https://huggingface.co/datasets/...
#   - name: Code
#     url: https://...
related_publications: false
---

**[CSL @ Taipei Tech](https://www.csltaipeitech.com/)** · Advisor: Morris Chen · Jul – Aug 2025

## Overview

<!-- TODO: 2–3 sentences: what task did you design, and what did the comparison show? -->

I trained and deployed ACT and Diffusion policies on Koch robot arms using the [LeRobot](https://github.com/huggingface/lerobot) framework, and benchmarked them on a task designed for the comparison.

## What I did

- Trained and deployed ACT and Diffusion policies on Koch robot arms through LeRobot, benchmarking their performance on a carefully designed task.
- Open-sourced the collected demonstration data on Hugging Face. <!-- TODO: add the dataset link -->
- Rebuilt parts of the hardware to reduce the arm's shaking and improve the quality of human demonstrations.

## Results

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/lerobot-shape-sorting-act.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/lerobot-utensil-sorting-act.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>
<div class="caption">
  ACT policy on a Koch arm. Left: shape-sorting game. Right: utensil-sorting task.
</div>

{% comment %}
TODO: fill in and move out of the comment tags:

## Links

- [Dataset on Hugging Face](https://huggingface.co/datasets/...) · [Code](https://...)
{% endcomment %}
