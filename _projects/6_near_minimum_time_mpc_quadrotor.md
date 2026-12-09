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

A four-person course project: fly a quadrotor from a start to a goal as fast as possible while avoiding obstacles, in gym-pybullet-drones. The stack is hierarchical. A global planner optimizes a near-minimum-time trajectory on a known map, a nonlinear MPC tracks it while avoiding obstacles that were not on the map, and a low-level controller turns the plan into rotor speeds. I own the quadrotor model and the low-level controller.

## What I did

- Built the quadrotor model that the whole team's code builds on: 13-state rigid-body dynamics with unit quaternions in CasADi, used by both the trajectory optimizer and the MPC, together with the rotor allocation and mixer. I checked it against the simulator's own dynamics.
- Implemented a geometric SE(3) tracking controller (position loop, attitude loop and motor mixing, after Lee et al.) that uses the planned thrust, attitude, angular velocity and angular acceleration as feedforward. It reads the plan as time-indexed references, so they keep advancing between MPC updates. On a figure-8 in PyBullet it tracks with **4.85 mm** position RMSE, versus about 6 cm for gym-pybullet-drones' built-in PID controller.
- Wrote the report's sections on the robot model, the low-level controller and the quaternion parametrization.

## Media

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include video.liquid path="assets/video/near-minimum-time-mpc-clutter-flight.mp4" class="img-fluid rounded z-depth-1" controls=true muted=true %}
  </div>
</div>
<div class="caption">
  My geometric controller flies the global plan through 20 spheres in PyBullet (green: planned near-minimum-time path, 3.44 s; red: flown path), at half speed with a chase-camera inset, then one orbit around the scene. Tracking RMSE 2.5 cm, minimum clearance 8.1 cm, no contacts. The MPC is not in the loop yet.
</div>
