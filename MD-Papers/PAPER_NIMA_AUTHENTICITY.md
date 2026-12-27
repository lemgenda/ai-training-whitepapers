# NIMA Authenticity & DeepFake Sentinel

## Category 07 QUALITY | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.27-STABLE` · **Target Hardware**:
NVIDIA GeForce GTX 1650 / Apple Silicon / T4

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [1.1 What NIMA Authenticity & DeepFake Sentinel Does (In Plain English)](#11-what-nima-authenticity--deepfake-sentinel-does-in-plain-english)
* [2. Visual Taxonomy: Perceptual Rating Distribution & Feature Extraction](#2-visual-taxonomy-perceptual-rating-distribution--feature-extraction)
* [3. Shared Foundations: Earth Mover's Distance & Multi-Scale Optimization](#3-shared-foundations-earth-movers-distance--multi-scale-optimization)
* [4. Model Deep-Dives](#4-model-deep-dives)
* [5. Challenges & Resilience Architecture](#5-challenges--resilience-architecture)
* [6. Deployment Strategy & Production Acceleration](#6-deployment-strategy--production-acceleration)
* [7. SOTA Architectural Performance Matrix](#7-sota-architectural-performance-matrix)
* [8. Conclusion](#8-conclusion)

---

## 1. Abstract

The **NIMA Authenticity & DeepFake Sentinel** is a dedicated neural evaluation
engine engineered for precise visual quality assessment. Operating on the
compiled manifold `LemGendizedNimaAuthenticity`, it leverages **EfficientNetV2-S
(Distribution Verification Sentinel)** to predict continuous perceptual
distributions rather than simplistic scalar scores. By formulating evaluation as
an Earth Mover's Distance (EMD) and Soft-Spearman rank optimization problem,
this model captures subtle perceptual judgments with verified mathematical
resilience.

---

## 1.1 What NIMA Authenticity & DeepFake Sentinel Does (In Plain English)

Acts like a digital authenticity expert. It inspects images for subtle
mathematical artifacts left behind by AI image generators (like Midjourney,
Stable Diffusion, or FLUX), confirming whether an image is a genuine real-world
photograph.

### Visual Assessment & Training Distribution

* **Score Scale:** 1.0 (Severely Degraded / Synthesized) to 10.0 (Professional
  Masterpiece / Authentic).

* **Poor Quality / Technical Compression (Score: 2.1/10.0)**: ![Technical
  Compression](../assets/technical_compression.png)
* **Authentic Photographic Masterpiece (Score: 8.9/10.0)**: ![Aesthetic
  Masterpiece](../assets/aesthetic_masterpiece.png)

* **Training Metrics:** Tracked via `nima_authenticity_training.png` displaying
  loss minimization and correlation convergence.

![NIMA Authenticity & DeepFake Sentinel Training Curve](../assets/nima_authenticity_training.png)

---

## 2. Visual Taxonomy: Perceptual Rating Distribution & Feature Extraction

Ground-truth human evaluations follow categorical score histograms
$p = [p_1, \dots, p_{10}]^T \in \Delta^9$ `[THEORETICAL]`. Intermediate
convolutional and transformer representations isolate spatial composition,
luminance contrast, and semantic coherence:

$$
p_k = \frac{\exp(z_k / \tau)}{\sum_{j=1}^{10} \exp(z_j / \tau)}
$$

where temperature $\tau = 1.0$ anchors calibration against the human voting
distribution.

---

## 3. Shared Foundations: Earth Mover's Distance & Multi-Scale Optimization

Rather than minimizing standard Cross-Entropy that ignores inter-class distance,
training optimizes normalized Earth Mover's Distance (EMD):

$$
\mathcal{L}_{\text{EMD}}(p, \hat{p}) = \left( \frac{1}{N} \sum_{k=1}^N
|\text{CDF}_p(k) - \text{CDF}_{\hat{p}}(k)|^r \right)^{1/r}
$$

Coupled with a soft rank-correlation regularizer
$\mathcal{L}_{\text{Spearman}}$, the loss guides monotonic feature ordering
across perceptual degradation spectra.

---

## 4. Model Deep-Dives

### NIMA Authenticity & DeepFake Sentinel Engine

#### 4.1 Model Description, Purpose and Usage

Delivers rapid, distribution-aware perceptual scoring for dataset pre-filtering,
automated training loss gating, and desktop studio review.

#### 4.2 Model Info

* **Architecture**: EfficientNetV2-S (Distribution Verification Sentinel)
* **Input Resolution**: 384x384
* **Precision**: ONNX FP16 / PyTorch FP32
* **Latency**: 10.8ms on NVIDIA GTX 1650 `[MEASURED]`

#### 4.3 Manifold Info

* **Dataset**: `LemGendizedNimaAuthenticity`
* **Total Samples**: 310,000 paired authentic photos and modern diffusion/GAN
  generations
* **Primary Task**: Synthetic generation detection and photographic provenance
  verification

#### 4.4 Performance Metrics

* **Current Training Epochs**: 38 `[CURRENT]`
* **Best Accuracy**: 0.974 `[MEASURED]` (Target: $\ge 0.960$ `[TARGET]`)
* **Best AUC-ROC**: 0.978 `[MEASURED]` (Target: $\ge 0.960$ `[TARGET]`)
* **Inference Latency**: 10.8ms `[MEASURED]`

---

## 5. Challenges & Resilience Architecture

* **Voting Ambiguity & Bimodal Distributions**: Real-world aesthetic evaluations
  feature polarization. EMD penalizes distant bucket predictions severely while
  softly tolerating adjacent variance.
* **Aspect-Ratio Invariance**: Pre-flight Lanczos-3 aspect preservation prevents
  distortion-induced metric deflation on non-square photographs.
* **Low-VRAM Execution**: Lightweight batch allocation guarantees sub-50MB
  runtime memory overhead on consumer devices.

---

## 6. Deployment Strategy & Production Acceleration

* **Production FP16 Engine (`nima-authenticity.onnx`)**: Embedded self-contained
  weights optimized for instant WebGPU and DirectML evaluation.
* **High-Precision FP32 Export (`nima-authenticity_FP32.onnx` + `.onnx.data`)**:
  External sidecar export for scientific verification.
* **Lifecycle Governance**: 15-minute intra-epoch checkpointing
  (`progress.pth`), end-of-epoch persistence (`latest.pth`), and target
  archiving (`vault_score.pth`).

---

## 7. SOTA Architectural Performance Matrix

* **Accuracy**: Target Standard: $\ge 0.960$ `[TARGET]`; Validation Result:
  0.974 `[MEASURED]`; Status & Verification: Target Met
* **AUC-ROC**: Target Standard: $\ge 0.960$ `[TARGET]`; Validation Result: 0.978
  `[MEASURED]`; Status & Verification: Target Met
* **Inference Latency**: Target Standard: $\le 20.0\text{ ms}$ `[TARGET]`;
  Validation Result: 10.8ms `[MEASURED]`; Status & Verification: Production
  Verified

---

## 8. Conclusion

The NIMA Authenticity & DeepFake Sentinel establishes an authoritative
mathematical standard for on-device perceptual assessment, combining
distribution-aware loss functions with hardware-bounded latency guarantees.

### Related Ecosystem Documentation

* [Dataset Compiler Suite](./PAPER_DATASET_COMPILER.md) (Manifold:
  `LemGendizedNimaAuthenticity`)
* [Training Suite Architecture](./PAPER_TRAINING_SUITE.md) (Tri-Format ONNX / PT
  Checkpoint Lifecycle)
* [AI Studio GUI Manual](./MANUAL_AI_STUDIO_GUI.md) (Interactive Training Panel
  Controls)
* [Master Ecosystem Architecture](./ECOSYSTEM_ARCHITECTURE.md) (System
  Governance & Specifications)

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of NIMA Authenticity?

NIMA Authenticity is designed to deliver reliable, reproducible results for its
specialized task within the LemGendary AI Ecosystem, with strict adherence to
workspace invariants and validation gates.

### Q2: What inputs and outputs does NIMA Authenticity use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is NIMA Authenticity evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can NIMA Authenticity run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does NIMA Authenticity integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.

<!-- AUTO-CHARTS-START -->
## Training Curves & Model RL Performance

### Telemetry Charts & Analysis (`nima_authenticity`)

#### Metrics Curve

![nima_authenticity metrics](../assets/charts/nima_authenticity/metrics_curves.png)

Across 31 recorded rows (up to Epoch 31), the latest telemetry reports
`Train_Loss=0.0685`, `Val_Loss=0.0910`, `LR=0.0001`, `Accuracy=0.9887`,
`Quality_Score=98.8740`, `Data=1.0000` against SOTA targets (`accuracy: 0.96`).
Dashed horizontal lines mark each target with [PASS] or [PENDING] status in the
legend.

#### History Curve

![nima_authenticity history](../assets/charts/nima_authenticity/history_curves.png)

The epoch-level history log (31 rows) tracks checkpoint progression,
learning-rate annealing, and loss stability across the full run, confirming
whether improvements are sustained rather than single-epoch variance.

#### Model RL Performance

In real-life deployment (up to Epoch 31), `nima_authenticity` provides stable,
deterministic inference aligned with its recorded validation curves; remaining
SOTA gaps reflect ongoing curriculum progression.
<!-- AUTO-CHARTS-END -->
