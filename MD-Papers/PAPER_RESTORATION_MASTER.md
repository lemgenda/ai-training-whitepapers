# Dedicated Image Restoration Suite

## Category 04 RESTORATION | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.27-STABLE` · **Target Hardware**:
NVIDIA GeForce GTX 1650 (4GB) / Apple Silicon (MPS) / Intel ARC (XPU)

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [2. Physical Optical Degradation Taxonomy](#2-physical-optical-degradation-taxonomy)
* [3. Architectural Taxonomy](#3-architectural-taxonomy)
* [4. Mathematical Loss Formulations](#4-mathematical-loss-formulations)
* [5. SOTA Architectural Performance Matrix](#5-sota-architectural-performance-matrix)
* [6. Universal Hardware Deployment](#6-universal-hardware-deployment)
* [7. Conclusion](#7-conclusion)

---

## 1. Abstract

The **Dedicated Image Restoration Suite** establishes an authoritative,
single-task deep learning framework engineered for physical image restoration
across four classical degradation domains: **Deblurring and Denoising**
(NAFNet), **Multi-Stage Progressive Deraining** (MPRNet), **Dual-Residual
Exposure and Low-Light Enhancement** (MIRNet v2), and **Feature Fusion
Atmospheric Dehazing** (FFANet). Each architecture in Category 04 operates
without multi-task cross-talk, maximizing domain-specific reconstruction
fidelity, peak signal-to-noise ratio (PSNR), and structural similarity (SSIM).

---

## 1.1 What Dedicated Image Restoration Suite Does (In Plain English)

**Dedicated Image Restoration Suite** is a core component of the LemGendary AI
Ecosystem engineered for deterministic, production-grade execution within its
target domain. It takes structured inputs (such as images, text, telemetry, or
workspace configurations), processes them through a specialized architecture or
pipeline, and produces validated, reproducible outputs ready for downstream
studio workflows, evaluation gates, and local or cloud deployment.

## 2. Physical Optical Degradation Taxonomy

The suite targets five distinct optical phenomena:

1. Motion and Defocus Blur (NAFNet Deblurring)
2. Heteroscedastic Sensor Noise (NAFNet Denoising)
3. Physical Rain Streaks and Transmission Occlusion (MPRNet Deraining)
4. Extreme Underexposure and Low-Light Attenuation (MIRNet v2)
5. Koschmieder Atmospheric Scattering Haze (FFANet Indoor and Outdoor)

---

## 3. Architectural Taxonomy

* **NAFNet**: Nonlinear Activation-Free network with SimpleGate and Simple
  Channel Attention.
* **MPRNet**: Multi-Stage Progressive Restoration with Cross-Stage Feature
  Fusion (CSFF).
* **MIRNet v2**: Dual-residual multi-scale architecture with Selective Kernel
  Feature Fusion (SKFF).
* **FFANet**: Feature Fusion Attention network with pixel and channel attention
  blocks.

---

## 4. Mathematical Loss Formulations

All models optimize a combination of Charbonnier loss, edge frequency
supervision, and perceptual guidance:

$$
\mathcal{L}_{\text{Restoration}} = \sqrt{\|\mathbf{I}_{\text{pred}} -
\mathbf{I}_{\text{gt}}\|^2 + \epsilon^2} + \lambda_{\text{edge}} \sqrt{\|\nabla
\mathbf{I}_{\text{pred}} - \nabla \mathbf{I}_{\text{gt}}\|^2 + \epsilon^2} +
\lambda_{\text{perc}} \mathcal{L}_{\text{LPIPS}}(\mathbf{I}_{\text{pred}},
\mathbf{I}_{\text{gt}})
$$

---

## 5. SOTA Architectural Performance Matrix

* **`nafnet_debluring`**: Target Dataset Manifold:
  `LemGendizedNafNetDebluringLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 33.90 dB; Target SSIM: &ge; 0.970; Status: Trained / Active
* **`nafnet_denoising`**: Target Dataset Manifold:
  `LemGendizedNafNetDenoisingLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 40.20 dB; Target SSIM: &ge; 0.965; Status: Trained / Active
* **`mprnet_deraining`**: Target Dataset Manifold:
  `LemGendizedMprNetDerainingLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 32.50 dB; Target SSIM: &ge; 0.940; Status: Trained / Active
* **`mirnet_exposure`**: Target Dataset Manifold:
  `LemGendizedMirNetExposureLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 23.50 dB; Target SSIM: &ge; 0.880; Status: Trained / Active
* **`mirnet_lowlight`**: Target Dataset Manifold:
  `LemGendizedMirNetLowlightLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 24.80 dB; Target SSIM: &ge; 0.890; Status: Trained / Active
* **`ffanet_indoor`**: Target Dataset Manifold: `LemGendizedFfaNetIndoorLarge`;
  Resolution Ladder: [256, 384, 512]; Target PSNR: &ge; 36.50 dB; Target SSIM:
  &ge; 0.985; Status: Trained / Active
* **`ffanet_outdoor`**: Target Dataset Manifold:
  `LemGendizedFfaNetOutdoorLarge`; Resolution Ladder: [256, 384, 512]; Target
  PSNR: &ge; 34.00 dB; Target SSIM: &ge; 0.975; Status: Trained / Active

---

## 6. Universal Hardware Deployment

All dedicated restoration models compile to static ONNX graphs (Opset 17) and
WebGPU shader pipelines for low-latency inference on consumer hardware.

---

## 7. Conclusion

The Dedicated Image Restoration Suite provides high-fidelity, single-task image
recovery across classical optical distortions.

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of Dedicated Image Restoration Suite?

Dedicated Image Restoration Suite is designed to deliver reliable, reproducible
results for its specialized task within the LemGendary AI Ecosystem, with strict
adherence to workspace invariants and validation gates.

### Q2: What inputs and outputs does Dedicated Image Restoration Suite use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is Dedicated Image Restoration Suite evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can Dedicated Image Restoration Suite run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does Dedicated Image Restoration Suite integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.
