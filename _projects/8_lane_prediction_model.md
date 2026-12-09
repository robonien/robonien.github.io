---
layout: page
title: Lane Prediction Model Training
description: A lightweight CNN–RNN network for path, lane, and lead-vehicle prediction from driving video, aiming to match a pre-trained supercombo model with far less data and compute.
img: assets/img/project/lane-prediction-results.jpg # picture at the top of the card (or use video: for a clip)
importance: 9
category: course
organization: Introduction to Artificial Intelligence (PME 543900), NTHU
location: Hsinchu, Taiwan
period: Sep – Dec 2024
keywords: [Machine Learning, Lane Prediction, CNNs, Cosine Learning Rate Decay]
# links: # shown on the card after "Details"; one entry per link
#   - name: Code
#     url: https://...
related_publications: false
---

**National Tsing Hua University** · Term project, Introduction to Artificial Intelligence (PME 543900) · Advisor: Dr. Jinn-Liang Liu · Sep – Dec 2024

## Overview

This project aims to reduce data and computational requirements while achieving performance comparable to that of a pre-trained supercombo model for autonomous driving perception. A custom neural network architecture, ModelB6, is developed with convolutional and recurrent layers to extract spatial and temporal features from sequential driving video frames. To support multi-task learning—including path prediction, lane detection, and lead vehicle tracking—a composite loss function is formulated using multiple weighted mean squared errors (MSEs). Training is optimized with a cosine decay learning rate schedule with warm-up to enhance convergence stability.

## Training and results

The model is trained on a dataset of YUV-processed video sequences and evaluated through both quantitative loss metrics and visual overlay comparisons. A simulation framework is used to verify the predictions by rendering output trajectories and lane markers on input frames. Results demonstrate stable convergence and satisfactory accuracy across several outputs, though some targets show signs of underfitting or over-regularization. The proposed framework offers a lightweight yet effective solution for vision-based behavior prediction in autonomous driving systems.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/project/lane-prediction-results.jpg" title="Training results" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Predicted lanes and path drawn on the input frame (camera and top-down views), training and validation curves with the learning-rate schedule, and true vs. predicted outputs. <!-- TODO: say what the top and bottom rows compare -->
</div>
