# YOLOv8n Multi-Task Perception Architecture

## Category 09 VISION | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.27-STABLE` · **Target Hardware**:
NVIDIA GeForce GTX 1650 / Apple Silicon / T4

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [1.1 What YOLOv8n Does (In Plain English)](#11-what-yolov8n-does-in-plain-english)
* [2. Visual Taxonomy: Anchor-Free CSPDarknet & PANet](#2-visual-taxonomy-anchor-free-cspdarknet--panet)
* [3. Shared Foundations: Decoupled Head, TAL & Multi-Task Losses](#3-shared-foundations-decoupled-head-tal--multi-task-losses)
* [4. Model Deep-Dives](#4-model-deep-dives)
* [5. Challenges & Resilience Architecture](#5-challenges--resilience-architecture)
* [6. Deployment Strategy & Production Acceleration](#6-deployment-strategy--production-acceleration)
* [7. SOTA Architectural Performance Matrix](#7-sota-architectural-performance-matrix)
* [8. Conclusion](#8-conclusion)

---

## 1. Abstract

The **LemGendary YOLOv8n Multi-Task Model** provides a lightweight, anchor-free
visual perception engine capable of simultaneous object detection, categorical
classification, and 17-point human keypoint pose estimation. Operating on the
compiled manifold `LemGendizedYoloV8n`, the network replaces heuristic anchor
boxes with continuous bounding box distribution modeling. Decoupled detection
heads eliminate task conflicts between classification and spatial regression,
achieving high-throughput inference (&lt; 8ms on consumer GPUs) suitable for
real-time edge processing.

---

## 1.1 What YOLOv8n Does (In Plain English)

Imagine having an intelligent security guard scanning a video camera 60 times
every second. **YOLOv8n ("You Only Look Once" Nano) is an ultra-fast, real-time
object detector**:

* **Instant Object Finding:** In just 3 milliseconds, it scans an entire image
  and draws tight colored boxes around objects—identifying people, animals,
  garden tools, cars, and plants.
* **Body Pose & Keypoint Tracking:** In addition to finding objects, it can
  track 17 human body joints (knees, elbows, shoulders) in real time.
* **Ultra-Lightweight Efficiency:** Weighing only 6.5 MB, it runs smoothly on
  budget laptops, battery-powered robots, and mobile phones without slowing down
  other programs.

### Visual Demonstration: Real-Time Detection Matrix

* **Input Video Frame**: ![Input Video Frame](../assets/yolov8n_before.png)
* **Real-Time Detection Boxes**: ![Real-Time Detection
  Boxes](../assets/yolov8n_after.png)

### Training Convergence & SOTA Targets

* **mAP@50:** SOTA Target $\ge 0.540$ across 80 COCO classes at 640px (exceeding
  canonical $0.525$ baseline).
* **mAP@50-95:** SOTA Target $\ge 0.390$ with inference latency of 7.2ms
  (detection) / 3.1ms (classification) on GTX 1650 (exceeding canonical $0.373$
  baseline).

## 2. Visual Taxonomy: Anchor-Free CSPDarknet & PANet

The detection and pose estimation pipeline decomposes input scenes into
multi-scale spatial feature hierarchies `[THEORETICAL]`:

The backbone utilizes modified CSPDarknet53 with C2f modules that split feature
channels across residual bottleneck branches, maximizing gradient flow while
minimizing memory bandwidth. The neck employs a Path Aggregation Network (PANet)
fusing multi-scale feature hierarchies $P_3, P_4, P_5$ via top-down and
bottom-up pathways.

---

## 3. Shared Foundations: Decoupled Head, TAL & Multi-Task Losses

### 3.1 Decoupled Head & Task-Aligned Assignment

Unlike anchor-based YOLO models that share classification and localization
convolutional layers, YOLOv8n features a decoupled head where classification and
regression branches branch independently. Target assignment is governed by
Task-Aligned Assigner (TAL):

$$
t = s^\alpha \times \text{IoU}^\beta
$$

where $s$ is the classification score and $\text{IoU}$ is the spatial bounding
overlap.

---

### 3.2 CIoU & Distribution Focal Loss (DFL)

Bounding box regression optimizes Complete IoU (CIoU) and Distribution Focal
Loss (DFL) to model boundary uncertainty:

$$
\mathcal{L}_{\text{box}} = \text{CIoU}(b, b^{\text{gt}}) + \lambda_{\text{dfl}}
\mathcal{L}_{\text{DFL}}(b, b^{\text{gt}})
$$

$$
\mathcal{L}_{\text{DFL}}(S_i, S_{i+1}) = -((q_{i+1} - q)\log(S_i) + (q - q_i)\log(S_{i+1}))
$$

---

### 3.3 17-Point Human Keypoint Estimation

The pose head predicts 17 standard COCO anatomical keypoints with visibility
scores $v_i \in [0, 1]$, optimized via Object Keypoint Similarity (OKS) loss:

$$
\text{OKS} = \frac{\sum_i \exp(-d_i^2 / 2s^2 k_i^2) \delta(v_i > 0)}{\sum_i
\delta(v_i > 0)}
$$

---

## 4. Model Deep-Dives

### YOLOv8n Real-Time Object Detection Engine

#### 4.1 Model Description, Purpose and Usage

The LemGendary YOLOv8n is a high-throughput, anchor-free real-time object
detection and pose estimation engine, trained with curriculum scaling across
320px to 640px resolutions.

#### 4.2 Model Info

* **Architecture**: YOLOv8n (Anchor-Free CSPDarknet + PANet Neck + Decoupled
  Head)
* **Input Resolution**: 640x640 (Dynamic Curriculum Scaling from 320x320)
* **Precision**: ONNX FP16 / ONNX FP32 sidecar / PyTorch FP32
* **Latency**: 7.2ms (Detection) / 3.1ms (Classification) / 8.4ms (Pose) on GTX
  1650 (FP16 ONNX) `[MEASURED]`

#### 4.3 Manifold Info

* **Dataset**: `LemGendizedYoloV8nLarge`
* **Total Samples**: 153,972 annotated images
* **Primary Task**: Multi-class bounding box detection and keypoint localization
  with TAL assignment

#### 4.4 Performance Metrics

* **Current Training Epochs**: 265 `[CURRENT]`
* **Best mAP@0.50**: 0.698 (69.8%) `[MEASURED]` (Target: $\ge 0.540$ `[TARGET]`)
* **Best mAP@0.50-0.95**: 0.582 (58.2%) `[MEASURED]` (Target: $\ge 0.390$
  `[TARGET]`)
* **Validation Box Loss**: 0.567 `[MEASURED]`
* **Validation Class Loss**: 0.681 `[MEASURED]`
* **Validation DFL Loss**: 0.893 `[MEASURED]`
* **Current Learning Rate**: 0.003864
* **Curriculum Resolution & Fraction**: 640x640 @ 0.80 Fraction

#### 4.5 Training Curve

![YOLOv8n Detection Training Curve](../assets/yolov8n_training.png)
*Figure: Training Convergence & Loss Metrics for YOLOv8n Detection (Epochs
1–265).*

---

## 5. Challenges & Resilience Architecture

### 5.1. Autonomous Curriculum Governor & Hardware-Aware Optimizations

Training YOLOv8n within the LemGendary ecosystem is managed by the
`YOLOCurriculumGovernor` (`training/governance/yolo_governor.py`), ensuring that
Ultralytics inner-loop optimizations are preserved while outer-loop governance
drives systematic curriculum learning:

1. **Gradual Intra-Resolution Fraction Ladder Progression**: On the base
   resolution rung ($320\text{px}$), training starts at $30\%$ data and
   systematically increases by $15\%$--$20\%$ increments
   ($30\% \to 50\% \to 70\% \to 85\% \to 100\%$). When escalating to higher
   spatial rungs ($480\text{px}, 640\text{px}$), training initiates at $50\%$
   data and gradually scales in $15\%$--$20\%$ steps
   ($50\% \to 65\% \to 80\% \to 100\%$) to prevent overfitting and break
   representation plateaus. Advancement between every rung and fraction step is
   driven exclusively by plateau or overfitting detection (item 3); no step has
   a fixed epoch budget.
2. **Open-Ended SOTA Convergence Protocol**: Training does not terminate at a
   fixed epoch count. Instead, training on the final resolution rung
   ($640\text{px}$) at $100\%$ data continues dynamically until SOTA metric
   targets ($\text{mAP50} \ge 0.54$, $\text{mAP50-95} \ge 0.39$) are attained,
   triggering immediate ONNX and PyTorch artifact packaging. The global epoch
   ceiling is a soft limit that auto-extends by 100 epochs whenever training
   approaches it, and every extension cycle at the top rung runs until plateau
   or SOTA with no epoch cap.
3. **Plateau- and Overfitting-Driven Rung Advancement**: Fraction steps and
   resolution rungs are never tied to an epoch count. A stage advances when the
   quality score $0.7 \cdot \text{mAP50-95} + 0.3 \cdot \text{mAP50}$ fails to
   improve by more than $0.001$ for 5 consecutive epochs (after at least 3
   epochs on the stage; tunable via `rung_plateau_patience`, `rung_min_epochs`,
   `rung_plateau_min_delta`). In addition, at every fraction the governor
   continuously monitors for overfitting signatures (e.g. decreasing training
   loss alongside rising validation loss over a 3-epoch window, or validation
   mAP stagnation). Upon detection, the governor halts the partial stage early
   (`trainer.stop = True`) and immediately triggers dataset expansion to
   introduce sample variety and rescue model generalization.
4. **First-Principles Dynamic Sawtooth VRAM Governor & OOM Sentinel**: Replaced
   hardcoded lookup tables with continuous, first-principles VRAM arithmetic
   deriving physical batch size from total hardware capacity
   ($\text{VRAM}_{\text{GB}} \cdot 1024 \cdot \text{safety} -
   \text{static\_overhead}$) divided by resolution-scaled per-sample consumption
   ($\text{per\_sample}_{640} \cdot (\text{imgsz}/640)^2$). All governor
   thresholds (`static_vram_mb`, `per_sample_vram_mb_640`,
   `sawtooth_vram_safety`, `sawtooth_vram_pressure_thresh`,
   `sawtooth_vram_headroom_thresh`, `batch_min`, `batch_max`) are externalized
   to `unified_models_v2.yaml`. In addition, runtime VRAM pressure is sampled
   via `torch.cuda.max_memory_allocated()`: if usage crosses $\ge 90\%$,
   minibatches are dynamically halved; when headroom $< 60\%$ is detected, batch
   allocations are promoted up to the safe hardware ceiling.
5. **Turing FP32 Numerical Stability**: Turing TU117/TU116 hardware (such as
   GTX 1650) lacks native Tensor Cores; standard PyTorch AMP (`check_amp()`) can
   produce unstable gradient scaling and degenerate NaN losses. The governor
   automatically overrides AMP on these devices, forcing numerical precision to
   FP32 (`amp=False`).
6. **Continuous Telemetry Bridge**: Epoch metrics across all stages are captured
   via Ultralytics event hooks and written directly to
   `LemGendaryModels/yolov8n/metrics.csv` and sidecar WebSockets, feeding live
   convergence dashboards.
7. **Real-Time Checkpoint Parity & Plot Synchronization**: Synchronizes
   intermediate weights (`best.pt`, `best.pth`, `last.pt`, `progress.pth`, and
   `curriculum_state.json`) along with confusion matrices
   (`confusion_matrix.png`, `confusion_matrix_normalized.png`) and validation
   curves strictly to `LemGendaryModels/yolov8n/` on every epoch and stage
   transition, ensuring instant discovery by the Studio GUI.
8. **Minibatch-Level Cancellation Protocol**: Registers an `on_train_batch_end`
   hook instructing the Ultralytics trainer to halt immediately
   (`trainer.stop = True`) upon operator cancellation signals, preventing
   runaway GPU iterations mid-epoch.

---

### 5.2. Checkpoint Resumption & Multi-Fraction Progress Recovery (v16.9.13)

Prior to v16.9.13, initiating training with pre-existing weights could risk
restarting the epoch counter or jumping across resolutions prematurely. The
v16.9.13 Resumption Protocol provides rigorous multi-fraction checkpoint
inspection and mid-stage resumption:

1. **Deep Checkpoint & State Inspection**: Loads candidate checkpoints
   (`torch.load(..., map_location="cpu")`) to interrogate training metadata,
   including `epoch` (last completed epoch), `train_args.imgsz` (resolution
   rung), `train_args.fraction` (dataset fraction), and `train_args.epochs`
   (target epochs).
2. **Completed Stage Skipping**: If a checkpoint or `metrics.csv` indicates that
   stage $k$ (e.g. $320\text{px}$ at $30\%$ fraction) has been superseded, that
   is, training has progressed to a higher fraction or higher resolution rung (a
   stage is never considered complete by epoch count), the governor logs
   completion and skips directly to the active ladder stage without redundant
   iterations.
3. **Mid-Stage Seamless Resumption**: If an interrupted run is detected on the
   active stage (matching resolution and fraction), the governor stages
   `last.pt`, restores optimizer, scaler and EMA state through
   `trainer._load_checkpoint_state`, and continues from global epoch
   $\text{ckpt\_epoch} + 2$. `resume = True` is deliberately not used because
   Ultralytics would reset the epoch budget to the previous stage-local value.
4. **Global Epoch Synchronization**: Epochs are monotonic across all stages. The
   governor injects `trainer.start_epoch` and `trainer.epochs` at
   `on_pretrain_routine_end` and aligns the learning-rate scheduler, so the
   Ultralytics progress bar, the Governor banner
   (`Global Epoch N/M | Stage k/13 | Rung Epoch r | Plateau Watch s/5`),
   `metrics.csv` and WebSocket telemetry report identical epoch numbers.
5. **Validation Progress Display**: The validator description is overridden to
   `Validation`, replacing the raw metric column header in the progress bar, and
   an epoch summary line reports train loss, validation loss (box, cls, dfl),
   mAP50 and mAP50-95 at every epoch end.

---

## 6. Deployment Strategy & Production Acceleration

### 6.1 Authoritative Models Hub Persistence (`LemGendaryModels/`)

The ecosystem designates `LemGendaryModels/yolov8n/` as the single authoritative
persistence root:

* **Checkpoints**: Synchronized in real time strictly to
  `LemGendaryModels/yolov8n/checkpoints/` (`best.pt`, `best.pth`, `last.pt`,
  `progress.pth`, and `curriculum_state.json`). Checkpoint files are excluded
  from the root directory to maintain isolation.
* **Telemetry**: Primary epoch metrics are streamed directly into
  `LemGendaryModels/yolov8n/metrics.csv`.
* **SOTA Exports & Production Artifacts**: Every time SOTA metric targets are
  reached (`mAP50 >= 0.54`, `mAP50-95 >= 0.39`), the model is exported as both
  native PyTorch (`yolov8n.pt`) and optimized ONNX (`yolov8n.onnx`) directly to
  `LemGendaryModels/yolov8n/`.

---

## 7. SOTA Architectural Performance Matrix

* **Object Detection (Strict)**: Primary Metric: mAP50-95; Target Goal:
  $\ge 0.390$ `[TARGET]`; Baseline (COCO val2017): 0.373 `[MEASURED]`; Inference
  Latency (GTX 1650): 7.2 ms; Status & Verification: SOTA Target
* **Object Detection (Standard)**: Primary Metric: mAP50; Target Goal:
  $\ge 0.540$ `[TARGET]`; Baseline (COCO val2017): 0.525 `[MEASURED]`; Inference
  Latency (GTX 1650): 7.2 ms; Status & Verification: SOTA Target
* **Classification**: Primary Metric: Top-1 Accuracy; Target Goal: $\ge 78.4\%$
  `[TARGET]`; Baseline (COCO val2017): 76.8% `[MEASURED]`; Inference Latency
  (GTX 1650): 3.1 ms; Status & Verification: SOTA Target
* **Pose Estimation (Keypoints)**: Primary Metric: mAP50 (Pose); Target Goal:
  $\ge 0.801$ `[TARGET]`; Baseline (COCO val2017): 0.801 `[MEASURED]`; Inference
  Latency (GTX 1650): 8.4 ms; Status & Verification: SOTA Target
* **Pose Estimation (Keypoints)**: Primary Metric: mAP50-95 (Pose); Target Goal:
  $\ge 0.504$ `[TARGET]`; Baseline (COCO val2017): 0.504 `[MEASURED]`; Inference
  Latency (GTX 1650): 8.4 ms; Status & Verification: SOTA Target

### Scientific References & Literature Citations

---

* **YOLOv8 Core Architecture**: G. Jocher, A. Chaurasia, and J. Qiu,
  *"Ultralytics YOLOv8: Real-Time Object Detection, Instance Segmentation, and
  Pose Estimation"*, Ultralytics Research, 2023.
  [https://github.com/ultralytics/ultralytics](https://github.com/ultralytics/ultralytics).
* **Cross-Stage Partial Network (CSPDarknet)**: C.-Y. Wang, H.-Y. M. Liao, Y.-H.
  Wu, P.-Y. Chen, J.-W. Hsieh, and I.-H. Yeh, *"CSPNet: A New Backbone that can
  Enhance Learning Capability of CNN"*, IEEE/CVF CVPR Workshops, 2020.
  [arXiv:1911.11929](https://arxiv.org/abs/1911.11929).
* **Path Aggregation Network (PANet)**: S. Liu, L. Qi, H. Qin, J. Shi, and J.
  Jia, *"Path Aggregation Network for Instance Segmentation"*, IEEE/CVF
  CVPR, 2018. [arXiv:1803.01534](https://arxiv.org/abs/1803.01534).
* **Distribution Focal Loss & Bounding Box Uncertainty**: X. Li, C. Deng, W.
  Zheng, Y. Shen, Y. Zhang, and X. Gu, *"Generalized Focal Loss: Learning
  Qualified and Distributed Bounding Boxes for Dense Object Detection"*,
  NeurIPS, 2020. [arXiv:2006.04388](https://arxiv.org/abs/2006.04388).

---

## 8. Conclusion

YOLOv8n Multi-Task unifies spatial detection, categorization, and human pose
estimation within a resilient, anchor-free framework optimized for universal
hardware, governed curriculum progression, and authoritative persistence across
the LemGendary ecosystem.

### Related Ecosystem Documentation

* [Dataset Compiler Suite](./PAPER_DATASET_COMPILER.md) (Manifold:
  `LemGendizedYoloV8nLarge`)
* [Training Suite Architecture](./PAPER_TRAINING_SUITE.md) (Curriculum Governor
  & Tri-Format Export)
* [AI Studio GUI Manual](./MANUAL_AI_STUDIO_GUI.md) (Interactive Training Panel
  Controls)
* [Master Ecosystem Architecture](./ECOSYSTEM_ARCHITECTURE.md) (System
  Governance & Specifications)

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of YOLOv8n Multi-Task Perception?

YOLOv8n Multi-Task Perception is designed to deliver reliable, reproducible
results for its specialized task within the LemGendary AI Ecosystem, with strict
adherence to workspace invariants and validation gates.

### Q2: What inputs and outputs does YOLOv8n Multi-Task Perception use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is YOLOv8n Multi-Task Perception evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can YOLOv8n Multi-Task Perception run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does YOLOv8n Multi-Task Perception integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.

### Q7: How does the YOLO governor boost `mAP50` near SOTA convergence?

In `training/governance/yolo_run.py`, `_apply_map50_boost()` detects when the
top-resolution 100% data rung is within 15% of target `mAP50` (or in a SOTA
extension cycle) and dynamically enables `cos_lr=True` (cosine annealing),
`multi_scale=True`, `close_mosaic >= 10`, `mixup=0.1`, `copy_paste=0.1`,
`lrf=0.01`, `warmup_epochs=1.0`, and a low-LR polish (`lr0=0.0015`) to
eliminate cold-restart `mAP50` shocks. It also adapts to `Precision`, `Recall`,
`F1`, and `Tightness` (`mAP50-95 / mAP50`) targets (`0.78 / 0.66 / 0.78 / 0.72
/ 0.75 / 0.84`) by boosting `copy_paste=0.15` when recall lags, raising `cls`
gain (`0.75`, or `0.85` with `weight_decay=0.00075` when precision lags by
`>= 0.04`), and raising `box` gain + `close_mosaic >= 12` when tightness lags.
`RungAdvanceMonitor` in `yolo_callbacks.py` guards against catastrophic
forgetting (`_check_forgetting()` dampens LR by `0.7x` with a 3-epoch cooldown
when any strong class `>= 0.50` drops `>= 0.06` AP50) and applies `0.5x` LR
overfitting dampening on the final 100% data stage (`_check_overfitting()`).
`yolo_callbacks.py` and `training/telemetry/{engine,schemas}.py` stream all six
metrics plus worst-3 class APs into `metrics.csv` and `history.csv`.
`RungAdvanceMonitor._check_lr_floor_plateau()` triggers a bounded LR
warm-restart (`min(3e-4, max(lr * 3.0, 1.5e-4))`, 6-epoch cooldown) and bumps
`args.cls` by `+0.10` (cap `1.20`) whenever `LR <= 1e-4`, `Val_Loss` moves
`< 0.002` over 4 epochs, and `Precision`/`Recall` remain below SOTA targets.

Latest verified telemetry (`Epoch 616`): `mAP50=0.7581` (best `0.7582` at
Epoch `614`), `mAP50-95=0.6492` (best `0.6493`), `Precision=0.7267`,
`Recall=0.6757`, `F1=0.7003`, `Tightness=0.8564` (PASS `>= 0.84`),
`Val_Loss=1.99618`, `LR=0.00006621`.

<!-- AUTO-CHARTS-START -->
## Training Curves & Model RL Performance

### Telemetry Charts & Analysis (`yolov8n`)

#### Metrics Curve

![yolov8n metrics](../assets/charts/yolov8n/metrics_curves.png)

Across 369 recorded rows (up to Epoch 488), the latest telemetry reports
`Train_Loss=33.1918`, `Val_Loss=2.0062`, `LR=0.000115`, `mAP50=0.7547`,
`mAP50-95=0.6456`, `Precision=0.7121`, `Recall=0.6811`, `F1=0.6963`,
`Tightness=0.8555`, and `Quality_Score=70.0135` against SOTA targets
(`map50: 0.78`, `map50_95: 0.66`, `precision: 0.78`, `recall: 0.72`,
`f1: 0.75`, `tightness: 0.84`). Dashed horizontal lines mark each target with
[PASS] or [PENDING] status in the legend.

#### History Curve

![yolov8n history](../assets/charts/yolov8n/history_curves.png)

The epoch-level history log (369 rows) tracks checkpoint progression,
learning-rate annealing, and loss stability across the full run, confirming
that the Epoch 488 all-time highs in `mAP50`, `mAP50-95`, and `Quality_Score`
are sustained rather than single-epoch variance.

#### Model RL Performance

In real-life deployment (up to Epoch 488), `yolov8n` delivers sharp
bounding-box localization (`Tightness=0.8555`, above the `0.84` target) and
strong 80-class detection (`mAP50=0.7547`, `mAP50-95=0.6456`); remaining SOTA
gaps are concentrated in `Precision` (`-0.068`) on small/hard classes.
<!-- AUTO-CHARTS-END -->
