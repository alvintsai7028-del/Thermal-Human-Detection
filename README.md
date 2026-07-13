# Robust Thermal Human Detection
### Data-Centric Optimization for Edge AI Systems

## Overview
This project focuses on improving the robustness of a thermal human detection system deployed on edge AI devices.

Instead of modifying the detector architecture, I adopted a **data-centric optimization strategy**, including hard example mining, synthetic data generation, augmentation policy optimization, and automated two-stage training.

The resulting system significantly reduced false detections and improved robustness under challenging thermal imaging conditions without changing the underlying YOLO architecture.

## Problem Statement
During deployment, the detector frequently encountered several challenging failure cases:

- **False positives:** Hot objects (e.g., water dispensers, fluorescent lamps, and computer monitors) were often detected as humans.
- **Multiple bounding boxes:** A single person was occasionally detected as multiple objects due to blurred thermal boundaries.
- **False negatives:** Severe occlusion, uncommon body poses, and overlap with hot background objects frequently resulted in missed detections.
- **Domain shift:** Variations introduced by Automatic Gain Control (AGC) and environmental temperature significantly affected image appearance and model stability.

These observations highlighted that conventional validation metrics alone were insufficient for evaluating real-world deployment performance.

## My Contributions
- Developed an automated hard example mining (HEM) pipeline for continuous dataset refinement
- Built an OpenCV-based offline augmentation framework for synthetic thermal occlusion generation
- Optimized Albumentations and YOLO augmentation strategies for AGC robustness
- Designed an automated two-stage training workflow for stable feature convergence
- Investigated domain shifts using PCA, t-SNE, and histogram analysis
- Constructed dedicated edge-case stress-testing datasets

## Engineering Approach
The optimization pipeline consisted of four complementary components:

- Hard Example Mining
- Offline Data Augmentation
- Online Data Augmentation
- Automated Two-Stage Training

### Hard Example Mining
Developed an automated pipeline to continuously collect hard negative samples from real deployment scenarios.

Thermal images containing only hot objects (e.g., monitors, water dispensers, fluorescent lamps) were incorporated into the training dataset, enabling the detector to distinguish human thermal patterns from high-temperature background objects.

### Offline Data Augmentation
Developed an OpenCV-based offline augmentation pipeline to synthesize challenging occlusion scenarios.

Segmented human instances were composited onto thermal hotspots, generating realistic overlap between people and high-temperature objects observed during camera testing.

### Online Data Augmentation
Optimized Albumentations and YOLO augmentation policies, including Mosaic, MixUp, Copy-Paste, RandomBrightnessContrast, and RandomGamma.

Special attention was paid to AGC-induced intensity variation, encouraging the model to learn structural thermal features instead of absolute pixel intensity.

### Distribution Analysis
PCA, t-SNE, and histogram analysis revealed substantial distribution shifts across different acquisition sessions.

These observations guided subsequent data collection and augmentation strategies to improve model robustness under varying environmental conditions.

### Automated Two-Stage Training Strategy
The final training pipeline adopted an automated two-stage optimization strategy.

During the first stage, Mosaic and MixUp augmentation remained active to maximize feature diversity and force the model to learn robust semantic representations.

During the final training stage, spatially destructive augmentations were automatically disabled, allowing the detector to refine localization accuracy using images that more closely resembled real deployment scenarios.

This strategy reduced unstable bounding boxes while maintaining the robustness gained during early training.

### Stress Testing
Instead of relying solely on randomly sampled validation data, I constructed a dedicated stress-testing dataset consisting exclusively of challenging edge cases.

These included:

- **Hot-object interference**
- **Severe occlusion**
- **Partial human visibility**
- **Uncommon body poses**
- **Strong thermal background overlap**

This evaluation methodology better reflected real deployment conditions than conventional validation benchmarks.

## Results
Through iterative data-centric optimization, the detector achieved substantial improvements without modifying the network architecture.

| Metric | Baseline | Optimized |
|---------|-------------|------|
| False Positive | 17.3% | **0.09%** |
| False Negative | 11.6% | **0.88%** |

The model also eliminated most multiple-bounding-box failures and demonstrated significantly improved robustness during continuous camera testing.
Performance was evaluated on a dedicated stress-testing dataset containing difficult real-world edge cases.

## Technologies
- Python
- YOLO
- OpenCV
- Albumentations
- Computer Vision
- Data-Centric AI
- Hard Example Mining
- Thermal Imaging
- Edge AI
- Image Processing



## Key Learnings
This project fundamentally changed my perspective on computer vision development.

Rather than repeatedly modifying model architectures, I learned that carefully designed datasets, systematic failure analysis, and robust data pipelines often produce greater improvements in real-world performance.

## Limitations
The project focused on improving robustness for thermal human detection under indoor deployment scenarios.

Although the proposed optimization strategy substantially improved stability, additional data collection from outdoor environments and seasonal temperature variations would further enhance model generalization.
