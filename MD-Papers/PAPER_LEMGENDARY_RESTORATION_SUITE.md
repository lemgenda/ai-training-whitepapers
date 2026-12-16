# Advanced Film Restoration & Super-Resolution Master Suite

## Category 04 RESTORATION | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.27-STABLE` · **Paper Revision**:
1.0.0 - Pre-Training & Deployment Specification (2026 Specialization) · **Target
Hardware**: NVIDIA GeForce GTX 1650 (4GB) / Apple Silicon (MPS) / Dual T4 Cloud
Nodes

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [2. Visual Taxonomy: Restoration Manifolds](#2-visual-taxonomy-restoration-manifolds)
* [3. Shared Foundations & Universal Acceleration](#3-shared-foundations--universal-acceleration)
* [4. Model Deep-Dives](#4-model-deep-dives)
  * [4.1 LemGendary Universal Film Restorer](#41-lemgendary-universal-film-restorer)
  * [4.2 LemGendary UltraZoom Master Model](#42-lemgendary-ultrazoom-master-model)
  * [4.3 LemGendary UPN v2 Parameter Predictor](#43-lemgendary-upn-v2-parameter-predictor)
  * [4.4 LemGendary Professional Multi-Task Restoration MoE](#44-lemgendary-professional-multi-task-restoration-moe)
* [5. Challenges & Resilience Architecture](#5-challenges--resilience-architecture)
* [6. Deployment Strategy](#6-deployment-strategy)
* [7. SOTA Architectural Performance Matrix](#7-sota-architectural-performance-matrix)
* [8. Conclusion](#8-conclusion)

---

## 1. Abstract

This specification establishes the architectural, mathematical, and algorithmic
documentation for the LemGendary Advanced Restoration and Super-Resolution
Master Suite (Category 14). Designed to address complex, non-linear physical
degradations, this suite unites four complementary restoration architectures:

1. **Universal Film Restorer**: A residual dense autoencoder engineered to
   eliminate archival film damage, chemical dye fading, dust, and continuous
   scratches.
2. **UltraZoom Master Model**: A sub-pixel efficient super-resolution network
   (ESPCN backbone) restoring high-frequency edge gradients and micro-textures.
3. **UPN v2 Parameter Predictor**: A mobile-optimized parameter regressor
   predicting optimal physical degradation restoration parameters directly from
   degraded imagery.
4. **Professional Multi-Task Restoration MoE**: A shared-encoder
   mixture-of-experts (MoE) network executing joint deblurring, denoising, and
   color correction dynamically.

This document serves as the pre-training and operational framework across
manifolds `LemGendizedFilmRestorerLarge`, `LemGendizedUltraZoomLarge`,
`LemGendizedUpnV2Large`, and `LemGendizedProfessionalMultitaskRestorationLarge`.

---

## 1.1 What Advanced Film Restoration Does (In Plain English)

**Advanced Film Restoration** is a core component of the LemGendary AI Ecosystem
engineered for deterministic, production-grade execution within its target
domain. It takes structured inputs (such as images, text, telemetry, or
workspace configurations), processes them through a specialized architecture or
pipeline, and produces validated, reproducible outputs ready for downstream
studio workflows, evaluation gates, and local or cloud deployment.

## 2. Visual Taxonomy: Restoration Manifolds

Restoration tasks process specialized degradation domains:

* **Film Archive Degradation (`LemGendizedFilmRestorerLarge`)**: Synthetic and
  archival grain, dye fading, longitudinal scratches, and mold artifacts.
* **Super-Resolution Manifold (`LemGendizedUltraZoomLarge`)**: Low-resolution
  downsampled pairs ($4\times$ zoom) requiring sub-pixel frequency
  reconstruction.
* **Parameter Prediction Manifold (`LemGendizedUpnV2Large`)**: Multi-label
  continuous parameter targets
  $[\sigma_{\text{noise}}, \theta_{\text{blur}}, \gamma_{\text{color}}]$.
* **Unified Multi-Task Manifold
  (`LemGendizedProfessionalMultitaskRestorationLarge`)**: Compound degradations
  requiring selective expert routing.

---

## 3. Shared Foundations & Universal Acceleration

### 3.1 Mathematical Loss Supervision

Restoration fidelity optimizes a combined Charbonnier reconstruction and deep
perceptual loss:

$$
\mathcal{L}_{\text{total}} = \sqrt{\|I_{\text{restored}} - I_{\text{gt}}\|^2 +
\epsilon^2} + \lambda_{\text{perceptual}} \|\phi(I_{\text{restored}}) -
\phi(I_{\text{gt}})\|_2^2
$$

### 3.2 Empirical Restoration Quality Score Formulation (Project-Specific Heuristic)

> [!NOTE]
> **Heuristic Classification**: The scalar Restoration Quality Score defined
> below is an internal, project-specific empirical heuristic utilized by the
> `SmartTrainingGovernor` for automated checkpoint ladder progression. It is not
> an established academic standard or universal perceptual metric. Academic
> comparisons must report decoupled individual metrics ($\text{PSNR}$,
> $\text{SSIM}$, $\text{LPIPS}$, and $\text{FID}$).

$$
\text{Quality Score}_{\text{heuristic}} = \text{PSNR} + (\text{SSIM} \times 20)
- (\text{LPIPS} \times 20)
$$

#### Empirical Weighting & Normalization Rationale

* **$\text{PSNR}$ (Scale factor $1.0$)**: Provides global pixel-level intensity
  fidelity in decibels ($\text{dB}$), typically ranging from $20.0$ to $50.0$.

* **$\text{SSIM} \times 20$ (Scale factor $20.0$)**: Maps structural similarity
  (bounded $[0, 1]$) into a $[0, 20]$ interval, making a $\Delta 0.05$
  structural difference equivalent to $\Delta 1.0\text{ dB}$ PSNR.
* **$-\text{LPIPS} \times 20$ (Scale factor $-20.0$)**: Maps deep perceptual
  patch distance (bounded $[0, 1]$, lower is better) into a $[-20, 0]$ penalty,
  penalizing perceptual artifacts proportionally to structural gains.
* **Convergence Target**: Convergence ladders treat scores $\ge 50.0$ as
  entry-level fidelity, $\ge 60.0$ as production-grade, and $\ge 65.0$ as
  benchmark state-of-the-art.

---

## 4. Model Deep-Dives

### 4.1 LemGendary Universal Film Restorer

#### 4.1.1 Model Description & Usage

Deep Residual Dense Autoencoder designed for digital preservation of historical
film stock, removing physical emulsion scratches and chemical decay.

#### 4.1.2 Model Info

* **Model Key**: `film_restorer`
* **Architecture**: UniversalFilmRestorer (Residual Dense Autoencoder)
* **Status**: Checkpoint Trained (`LemGendaryUniversalFilmRestorer.pt`)
* **Resolution Ladder**: `[256, 384, 512]`
* **Loss Function**: `l1_lpips`
* **Target PSNR**: $\ge 24.0\text{ dB}$, **SSIM**: $\ge 0.800$, **LPIPS**: $\le
  0.250$

---

### 4.2 LemGendary UltraZoom Master Model

#### 4.2.1 Model Description & Usage

Sub-pixel convolutional super-resolution network restoring fine optical details
across high-zoom crops.

#### 4.2.2 Model Info

* **Model Key**: `ultrazoom`
* **Architecture**: UltraZoomMaster (Sub-Pixel ESPCN Super-Resolution)
* **Status**: Checkpoint Trained (`LemGendaryUltraZoom(Master).pt`)
* **Resolution Ladder**: `[256, 384, 512]`
* **Target PSNR**: $\ge 34.0\text{ dB}$, **SSIM**: $\ge 0.950$, **LPIPS**: $\le
  0.040$

---

### 4.3 LemGendary UPN v2 Parameter Predictor

#### 4.3.1 Model Description & Usage

Mobile-lite continuous parameter regressor inferring noise variance, blur angle,
and exposure correction factors to guide adaptive filtering pipelines.

#### 4.3.2 Model Info

* **Model Key**: `upn_v2`
* **Architecture**: UPN_v2 (MobileNetV3-Small Parameter Regressor)
* **Status**: Pre-Training Architectural Specification
* **Resolution Ladder**: `[128, 192, 256]`
* **Loss Function**: `smooth_l1`
* **Target MAE**: $\le 0.050$

---

### 4.4 LemGendary Professional Multi-Task Restoration MoE

#### 4.4.1 Model Description & Usage

Shared-encoder multi-task model routing features to task-specific expert
sub-networks (denoising, deblurring, dehazing, enhancement) based on input
degradation signatures.

#### 4.4.2 Model Info

* **Model Key**: `professional_multitask_restoration`
* **Architecture**: MultiTaskRestorer (Shared Encoder Multi-Task MoE)
* **Status**: Training In-Progress / Pre-Training Architectural Specification
* **Target Manifold**: `LemGendizedProfessionalMultitaskRestorationLarge`
* **Resolution Ladder**: `[256, 384, 512]`
* **Loss Function**: `hybrid_restoration`
* **Target PSNR**: $\ge 32.0\text{ dB}$, **SSIM**: $\ge 0.930$, **LPIPS**: $\le
  0.070$

#### 4.4.3 Spatial Ladder & Training Progression

The multi-task model progresses through dynamic spatial ladders:

$$
\text{Phase 1: } 256\text{px} \longrightarrow \text{Phase 2: } 384\text{px}
\longrightarrow \text{Phase 3: } 512\text{px}
$$

As active training runs conclude on dual T4 nodes, checkpoint metrics will
record into `metrics.csv`.

---

## 5. Challenges & Resilience Architecture

* **Multi-Task Task Interference**: Balanced gradient normalization prevents
  gradients from one degradation mode from dominating shared encoder parameters.
* **Sub-Pixel Artifact Prevention**: Periodic shuffle layers utilize blurred
  kernel initializations to eliminate checkerboard artifacts.

### 5.3 Modernized Storage & Streaming Ingestion (v16.8.0)

Under the v16.8.0 storage format standardization, restoration datasets are
transitioned to specialized streaming container formats:

* **WebDataset Paired Restoration Sharding**: Contiguous $\sim 500\text{ MB}$
  tar shards packaging degraded inputs and corresponding ground truth targets
  (`sample.webp` + `sample.target.webp`) for single-task networks (FFANet,
  MIRNet, MPRNet, NAFNet, FilmRestorer, CodeFormer, UltraZoom).
* **MosaicML Streaming (MDS)**: Multi-task restoration
  (`LemGendizedProfessionalMultitaskRestoration`) utilizes Zstandard-compressed
  MDS shards supporting elastic multi-head task mixing and zero-latency
  checkpoint resumption.
* **LitData Binary Tensor Streaming**: Parameter prediction (`LemGendizedUpnV2`)
  ingests 1.42M samples directly from binary `.bin` tensor chunks with zero IPC
  overhead.

---

## 6. Deployment Strategy

Compiled via ONNX Runtime and TensorRT with dynamic batching. Export scripts
target FP16 precision with verified numerical stability against gradient
overflow.

---

## 7. SOTA Architectural Performance Matrix

* **`film_restorer`**: Architecture: Residual Dense Autoencoder; Target
  Manifold: `LemGendizedFilmRestorerLarge`; Resolution Ladder: [256, 384, 512];
  Target Metric: PSNR 24.0 dB, SSIM 0.80; Status: Checkpoint Trained
* **`ultrazoom`**: Architecture: Sub-Pixel ESPCN; Target Manifold:
  `LemGendizedUltraZoomLarge`; Resolution Ladder: [256, 384, 512]; Target
  Metric: PSNR 34.0 dB, SSIM 0.95; Status: Checkpoint Trained
* **`upn_v2`**: Architecture: MobileNetV3-Small Regressor; Target Manifold:
  `LemGendizedUpnV2Large`; Resolution Ladder: [128, 192, 256]; Target Metric:
  MAE 0.050; Status: Pre-Training Spec
* **`professional_multitask_restoration`**: Architecture: Shared Encoder MoE;
  Target Manifold: `LemGendizedProfessionalMultitaskRestorationLarge`;
  Resolution Ladder: [256, 384, 512]; Target Metric: PSNR 32.0 dB, SSIM 0.93;
  Status: In-Progress / Pre-Training

---

## 8. Conclusion

The Advanced Restoration Suite delivers an industrial-grade framework for
multi-modal image reconstruction. By pre-specifying architectural interfaces and
target manifolds, ongoing training jobs integrate seamlessly into the production
registry.

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of Advanced Film Restoration?

Advanced Film Restoration is designed to deliver reliable, reproducible results
for its specialized task within the LemGendary AI Ecosystem, with strict
adherence to workspace invariants and validation gates.

### Q2: What inputs and outputs does Advanced Film Restoration use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is Advanced Film Restoration evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can Advanced Film Restoration run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does Advanced Film Restoration integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.
