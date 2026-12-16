# Image Quality Assessment & Authenticity Suite

## Category 07 QUALITY | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.27-STABLE` · **Last Reviewed**:
2026-10-17 · **Target Hardware**: NVIDIA GeForce GTX 1650 (4GB) / Apple Silicon
(MPS) / Intel ARC (XPU)

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [2. Four-Quadrant Quality Taxonomy](#2-four-quadrant-quality-taxonomy)
* [3. Resonance Loss & Rank Optimization](#3-resonance-loss--rank-optimization)
* [4. Model Family Architecture](#4-model-family-architecture)
* [5. SOTA Architectural Performance Matrix](#5-sota-architectural-performance-matrix)
* [6. Conclusion](#6-conclusion)

---

## 1. Abstract

The **LemGendary NIMA Suite (Category 07)** provides a multi-dimensional
perceptual assessment system spanning three fundamental axes of vision
evaluation: **Aesthetic Appeal**, **Technical Quality**, and **Generative Media
Authenticity (Real vs. AI)**. Leveraging Earth Mover's Distance (EMD) and
Soft-Spearman rank correlation loss, the suite maps continuous visual manifolds
to human perceptual ratings without score saturation.

---

## 1.1 What Image Quality Assessment Does (In Plain English)

**Image Quality Assessment** is a core component of the LemGendary AI Ecosystem
engineered for deterministic, production-grade execution within its target
domain. It takes structured inputs (such as images, text, telemetry, or
workspace configurations), processes them through a specialized architecture or
pipeline, and produces validated, reproducible outputs ready for downstream
studio workflows, evaluation gates, and local or cloud deployment.

## 2. Four-Quadrant Quality Taxonomy

Quality assessment decouples visual aesthetics from technical integrity across a
2x2 four-quadrant matrix, with Generative Media Authenticity evaluated as an
orthogonal classification axis:

1. Quadrant 1: High Aesthetic / High Technical
2. Quadrant 2: High Aesthetic / Low Technical
3. Quadrant 3: Low Aesthetic / Low Technical
4. Quadrant 4: Low Aesthetic / High Technical

---

## 3. Resonance Loss & Rank Optimization

$$
\mathcal{L}_{\text{EMD}}(p, \hat{p}) = \left( \frac{1}{N} \sum_{k=1}^N
|\text{CDF}_p(k) - \text{CDF}_{\hat{p}}(k)|^r \right)^{1/r}
$$

$$
\mathcal{L}_{\text{Resonance}} = \mathcal{L}_{\text{EMD}} +
\lambda_{\text{rank}} \mathcal{L}_{\text{SoftSpearman}}
$$

---

## 4. Model Family Architecture

* **`nima_aesthetic_mobile`**: Focus Domain: Edge & Mobile Scoring;
  Architectural Backbone: MobileNetV3-Small; Input Resolution: 224x224; Target
  Performance: SRCC &ge; 0.650
* **`nima_aesthetic_efficientnet`**: Focus Domain: Global Composition Scorer;
  Architectural Backbone: EfficientNetV2-S; Input Resolution: 384x384; Target
  Performance: SRCC &ge; 0.700
* **`nima_aesthetic_pro`**: Focus Domain: Professional Artistic Scorer;
  Architectural Backbone: Swin-v2-T Transformer; Input Resolution: 384x384;
  Target Performance: SRCC &ge; 0.720
* **`nima_technical`**: Focus Domain: Optical Artifact Detection; Architectural
  Backbone: EfficientNetV2-S; Input Resolution: 384x384; Target Performance:
  SRCC &ge; 0.750
* **`nima_authenticity`**: Focus Domain: AI vs. Real Classification;
  Architectural Backbone: EfficientNetV2-S; Input Resolution: 384x384; Target
  Performance: Accuracy &ge; 0.940

For full mathematical proofs, refer to
[PAPER_LEMGENDARY_NIMA.md](./PAPER_LEMGENDARY_NIMA.md).

---

## 5. SOTA Architectural Performance Matrix

Comprehensive training curves, ablation studies, and architectural deep-dives
are documented in the [Unified NIMA Technical
Whitepaper](./PAPER_LEMGENDARY_NIMA.md).

---

## 6. Conclusion

Category 07 provides complete visual quality perception, delivering quantitative
scoring for automated quality gates and dataset synthesis pipelines.

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of Image Quality Assessment?

Image Quality Assessment is designed to deliver reliable, reproducible results
for its specialized task within the LemGendary AI Ecosystem, with strict
adherence to workspace invariants and validation gates.

### Q2: What inputs and outputs does Image Quality Assessment use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is Image Quality Assessment evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can Image Quality Assessment run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does Image Quality Assessment integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.
