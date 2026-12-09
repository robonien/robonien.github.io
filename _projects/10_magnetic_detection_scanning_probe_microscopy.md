---
layout: page
title: Magnetic Detection for 3D Scanning Probe Microscopy
description: Research assistant work on magnetic detection for 3D scanning probe microscopy of live cells, covering ADC/DAC integration and FPGA-based control debugging.
img: assets/img/project/magnetic-detection-overview.png # picture at the top of the card (or use video: for a clip)
importance: 4
category: research
organization: National Tsing Hua University
location: Hsinchu, Taiwan
period: Feb – Jun 2025
keywords: [Scanning Probe Microscopy, Magnetic Detection, FPGA, ADC/DAC, Hardware Integration]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

**National Tsing Hua University** · Research Assistant · Advisor: Prof. Chia-Hsiang Menq · Feb – Jun 2025

## Overview

<!-- TODO: 2–3 sentences on the problem: why magnetic detection, and what it adds to scanning probe microscopy of live cells. -->

Research assistant in Prof. Chia-Hsiang Menq's lab at NTHU, working on the magnetic detection hardware of a 3D scanning probe microscope for live cells.

## What I did

- Assisted in developing magnetic detection for 3D scanning probe microscopy of live cells.
- Hardware implementation, including ADC/DAC integration and FPGA-based control algorithm debugging.

## System overview

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/project/magnetic-detection-overview.png" title="System overview" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Signal chain: Hall sensor → low-pass filter → amplifier → ADC → FPGA (DE2-115 / Arria V GT) → DAC → linear power amplifier → hexapole electromagnetic actuator. A CMOS camera on the inverted microscope also feeds the FPGA, which connects to the PC over USB.
</div>
