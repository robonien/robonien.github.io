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
keywords: [JEPA, World Models, MuJoCo, Aerial Manipulation]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

## Overview

<!-- TODO: 2–3 sentences on the problem and why it matters, in your own words. -->

A hierarchical framework for aerial manipulation: a JEPA world action model uses wrist-camera images to plan end-effector trajectories toward a goal image, and a low-level whole-body controller tracks them. The planner does not depend on the robot's body, so I first developed it on Pineapple, a wheeled bipedal robot that already has a robust RL whole-body controller. This let me learn where current JEPA world models stand, and how each one behaves, before moving to the aerial robot. All results so far are from Pineapple in MuJoCo simulation.

## What I did

- Designed a pick-and-place task for Pineapple in MuJoCo and used it to benchmark three JEPA-based world models (LeWM, hierarchical JEPA, LeWAM).
- Showed that training on data collected with the controller in the loop raises grasp success from **23% to 83%**.
- Found that latent distance to the final goal is unreliable over long horizons (ranking accuracy 0.78, vs. 0.98 for nearby goals).
- Added a learned latent subgoal generator so ~10 s pick-and-place runs from only the final goal image, reaching **90–93% success** (36–37/40 held-out episodes).

## Next steps

- Move the world model to Osprey, an under-actuated quadrotor with a 2-DoF arm, once its residual MPC whole-body controller is ready, and evaluate it on aerial manipulation benchmarks (AM-Bench, UMI-on-Air). This will also test whether the method transfers to a different robot.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/osprey-closed-loop-can-pick.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>
<div class="caption">
  Work in progress: Osprey's residual MPC picks a can and places it in a bowl in MuJoCo by tracking replayed UMI end-effector demonstrations in closed loop, here with side, oblique (45°) and top-down grasps. The world model is not in the loop yet. Inset: wrist camera.
</div>
