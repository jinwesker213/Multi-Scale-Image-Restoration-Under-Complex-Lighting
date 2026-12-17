# Multi-Scale Image Restoration Under Complex Lighting

## Overview

This project studies how image-processing methods can recover useful visual structure from images affected by glare, uneven illumination, and sensor noise.

My background is in harmonic analysis, sampling theory, and signal reconstruction. I approach an image as a signal containing information at several scales. Broad, slowly changing components often represent illumination. Fine components often contain edges, texture, and noise. The central question of this project is:

> Can we reduce local visual degradation while preserving the edges and structures needed for machine perception?

## Why Harmonic Analysis?

Harmonic analysis provides a way to separate a signal into components at different scales and frequencies.

In this project, that perspective guided several design choices:

- Wavelet decomposition separates coarse image structure from finer image details and noise.
- Local discrepancy-inspired maps estimate where brightness differs unusually from nearby regions.
- Frame-stability maps estimate whether local image structure is numerically reliable.
- Graph-based patch smoothing uses relationships among similar image regions.
- Gegenbauer reprojection refines local reconstruction after denoising.
- Conservative edge recovery restores useful boundaries without applying the same correction everywhere.

Together, these components form a pipeline that first identifies unreliable regions, then applies localized reconstruction.

## Experiment

I used a street image and created a controlled degradation setting with simulated Gaussian noise and glare. I evaluated 54 parameter configurations.

The best configuration processed the degraded image through:

1. Adaptive wavelet denoising
2. Patch-based smoothing
3. Gegenbauer reprojection
4. Conservative edge recovery

## Results

| Stage | Relative Error | PSNR |
|---|---:|---:|
| Degraded input | 0.3058 | 14.27 dB |
| Wavelet reconstruction | 0.2918 | 14.68 dB |
| Patch smoothing | 0.2874 | 14.81 dB |
| Gegenbauer reprojection | 0.2842 | 14.91 dB |
| Final reconstruction | 0.2828 | 14.95 dB |

The final pipeline reduced relative reconstruction error by approximately 7.55%.

One useful result was that standalone illumination correction reduced PSNR from 14.27 dB to 12.99 dB. This suggests that image enhancement must be applied selectively. A visually plausible correction can still damage information that matters for later perception.

## Relevance to Robotics and Camera Systems

A robot or mobile camera may encounter glare from glass, reflections from metal, uneven exposure, sensor noise, or motion blur. This project explores a mathematical front-end that could provide:

- Restored images for perception models
- Local maps of visual reliability
- Edge-preserving preprocessing for object detection or pose estimation
- A basis for testing whether image restoration improves downstream robotic tasks

## Current Limitations

This is a controlled experiment using one image with synthetic degradation. The clean image was used to select the best configuration and compute metrics. The object-detection component is a planned extension rather than a reported result.

Future work will evaluate performance on multiple real-world datasets and measure effects on object detection, localization, and pose estimation.

## Data and Attribution

The street image is loaded from the Xenova `transformers.js-docs` dataset on Hugging Face. The project was inspired by public demonstrations and research directions associated with Google DeepMind. It does not claim that the full implementation or experimental results were produced by Google.
