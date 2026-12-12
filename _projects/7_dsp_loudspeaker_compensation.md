---
layout: project
title: "DSP Challenge: Loudspeaker Compensation Filter Design"
description: A digital compensation filter that corrects a loudspeaker–air–microphone system toward a desired model, extending the low end with a linear phase response.
img: assets/img/project/dsp-loudspeaker-card.png # picture at the top of the card (or use video: for a clip)
importance: 7
category: course
organization: Digital Signal Processing (PME526800), NTHU
location: Hsinchu, Taiwan
period: Fall 2025
advisor: "[Prof. Mingsian R. Bai](https://pme.site.nthu.edu.tw/p/406-1308-73986,r4027.php?Lang=en)"
keywords: [Python, System Identification, Inverse Filtering, Linear Phase, SciPy]
links: # shown on the card after "Details"; one entry per link
  - name: Code
    url: https://github.com/robonien/DSP-Challenge
related_publications: false
---

## Overview

A digital compensation filter that improves loudspeaker audio quality. The compensator corrects the original system (loudspeaker + air + microphone) so that the overall response matches a desired model: a **linear phase** response, better magnitude response with extended low frequencies, and a filter that stays **stable** and **causal**.

## Method

1. **System identification.** Cross-correlating the white-noise input and output recordings revealed a **128-sample bulk delay**. Aligning the signals first lets the transfer function be estimated without that delay, so the inverse filter does not become non-causal.
2. **Compensator design.** Inverse compensation, $$H_{comp}(f) = H_{des}(f) / H_{est}(f)$$, checked for stability (minimum phase) and for noise amplification at high frequencies.
3. **Verification.** A residual-spectrum analysis confirmed low error in the audible range (1 kHz and up), and a pre-ringing check confirmed that the impulse response peaks exactly at 128 samples with no non-causal oscillation.

## Results

| Design method        | Mean squared error (MSE) | PEAQ        |
| :------------------- | :----------------------- | :---------- |
| Inverse compensation | **1.66 × 10⁻⁶**          | **−2.2778** |

PEAQ: Perceptual Evaluation of Audio Quality.

## Links

- [Code on GitHub](https://github.com/robonien/DSP-Challenge)
