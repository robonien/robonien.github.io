---
layout: page
title: Voice-Commanded Robot Arm Solving the Tower of Hanoi
description: A 4-DoF ROS robot arm with OpenCV perception, GPT-4o voice-command parsing, a geometric IK solver, and microcontroller PID control.
video: assets/video/tower-of-hanoi-card.mp4 # card video: short, muted loop (or use img: for a picture)
importance: 8
category: course
organization: Robotics (PME 526000), NTHU
location: Hsinchu, Taiwan
period: Feb – Jun 2025
keywords: [ROS, OpenCV, GPT-4o, Inverse Kinematics, PID Control]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
#   - name: Report
#     url: https://...
related_publications: false
---

**National Tsing Hua University** · Course project, Robotics (PME 526000) · Team of 3 · Advisor: Prof. Ting-Jen Yeh · Feb – Jun 2025

## Overview

<!-- TODO: 2–3 sentences on the system and what makes it interesting. -->

A 4-DoF robot arm built on ROS that autonomously solves the Tower of Hanoi, both in simulation (RViz) and on physical hardware, integrating task planning, motion planning, and hardware control.

## What I did

- Built a multi-modal perception system: OpenCV for real-time visual detection and GPT-4o to parse natural-language voice commands into executable coordinates.
- Wrote a geometric IK solver to compute joint-space goals.
- Implemented the hardware interface between ROS and an ST microcontroller that drives low-level PID motor control.

## Demo

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/tower-of-hanoi-demo.mp4" class="img-fluid rounded z-depth-1" controls=true %}
  </div>
</div>
<div class="caption">
  Full demo. <!-- TODO: describe what happens in the video -->
</div>

{% comment %}
TODO: fill in and move out of the comment tags:

## Links

- [Code](https://...) · [Report](https://...)
{% endcomment %}
