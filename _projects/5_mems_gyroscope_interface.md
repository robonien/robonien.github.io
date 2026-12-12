---
layout: project
title: Interface Circuit for a Piezoelectric MEMS Gyroscope
description: A single-PCB driving and sensing module for a mode-matched MEMS gyroscope, with ~75% lower power and ~2.6% angular-velocity error.
img: assets/img/project/mems-gyroscope-card.jpg # picture at the top of the card (or use video: for a clip)
importance: 5
category: research
organization: National Tsing Hua University
program: Bachelor Thesis
location: "[RF MicroSystems Lab @ NTHU](https://nems.site.nthu.edu.tw/var/file/302/1302/img/4013/index.htm)"
period: Sep 2023 – Jan 2025
advisor: "[Prof. Sheng-Shian Li](https://pme.site.nthu.edu.tw/p/406-1308-74023,r4027.php?Lang=en)"
keywords: [MEMS Gyroscope, PCB Design, Analog Circuits, Oscillator, Demodulation]
# links: # shown on the card after "Details"; one entry per link
#   - name: Report
#     url: https://...
related_publications: false
---

## Overview

<!-- TODO: 2–3 sentences on the problem: why does a MEMS gyroscope need a dedicated interface circuit? -->

I designed the driving and sensing electronics for a piezoelectric mode-matched MEMS gyroscope and integrated them with the RF MEMS chip on a single PCB module, so the gyroscope no longer depends on bulky lab instruments.

## What I did

- Integrated the driving circuit, sensing circuit, and RF MEMS gyroscope chip onto a single PCB module, improving portability.
- Designed a noise-driven self-sustained oscillator circuit that removes the need for a lock-in amplifier and cuts system power consumption by **~75%**.
- Implemented a demodulation-based sensing circuit that removes quadrature error and high-frequency noise, lowering angular-velocity measurement error from an unquantifiable level to **~2.6%**.

{% comment %}
TODO: add photos of the PCB, a block diagram, or measurement plots (put files in assets/img/projects/),
then move this block out of the comment tags:

## Media

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/mems-pcb.jpg" title="PCB module" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">Caption here.</div>
{% endcomment %}
