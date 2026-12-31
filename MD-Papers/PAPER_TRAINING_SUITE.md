# LemGendary Model Training Suite: Technical Whitepaper

## Category 01.3 | Subpage of Master Ecosystem Architecture

**Parent Hub**: [Master Ecosystem Architecture](./ECOSYSTEM_ARCHITECTURE.md)

**Version**: `v16.9.254-STABLE` (LemGendary Model Training Suite) · **Last
audited**: 2026-11-26

**Companion Paper**: [Nuclear Stability: AI Training Pathology Master
Guide](./PAPER_TRAINING_PATHOLOGY.md)

---

## Table of Contents

- [1. Abstract](#1-abstract)
- [2. High-Fidelity "Nuclear" Hardening](#2-high-fidelity-nuclear-hardening)
  - [2.1. Dynamic Memory-Sentinel (Batch
    Decoupling)](#21-dynamic-memory-sentinel-batch-decoupling)
  - [2.2. Intelligent Curriculum & Sawtooth
    Governance](#22-intelligent-curriculum--sawtooth-governance)
  - [2.3. Hardened Resolution Ladders & SOTA
    Guards](#23-hardened-resolution-ladders--sota-guards)
    - [2.3.1. Authoritative 4-Pillar Fully-Trained Verification
      Invariant](#231-authoritative-4-pillar-fully-trained-verification-invariant)
  - [2.4. Checkpoint Resumption & Singularity
    Hardening](#24-checkpoint-resumption--singularity-hardening)
  - [2.5. Mixture-of-Experts (MoE) 11-Manifold
    Architecture](#25-mixture-of-experts-moe-11-manifold-architecture)
  - [2.6. Multi-Scale Forex Trading Architecture
    (`ForexPredictor`)](#26-multi-scale-forex-trading-architecture-forexpredictor)
  - [2.7. Omni-Metric Autonomous SOTA
    Adaptation](#27-omni-metric-autonomous-sota-adaptation)
  - [2.8. Smart Governor Plateau-Breaking Engine & Nuclear Safety
    Sentinels](#28-smart-governor-plateau-breaking-engine--nuclear-safety-sentinels)
  - [2.9. Differentiable Soft-Spearman Loss & Cross-Microbatch Rank Memory
    Bank](#29-differentiable-soft-spearman-loss--cross-microbatch-rank-memory-bank)
  - [2.10. Spatial Statistical Pooling (Mean/Std) & Universal Safety
    Filter](#210-spatial-statistical-pooling-meanstd--universal-safety-filter)
  - [2.11. Headless Kaggle Cloud Engine & Dataset
    Bypass](#211-headless-kaggle-cloud-engine--dataset-bypass)
  - [2.12. Universal Post-Training Target Audit & Interactive
    Guidance](#212-universal-post-training-target-audit--interactive-guidance)
  - [2.13. Native Multi-Container Ingestion
    Architecture](#213-native-multi-container-ingestion-architecture)
  - [2.14. Autonomous YOLO Multi-Stage Curriculum Governor & SOTA Target
    Convergence](#214-autonomous-yolo-multi-stage-curriculum-governor--sota-target-convergence)
  - [2.15. SSOT Config-Governed GUI Training Controls & Run-State
    Lifecycle](#215-ssot-config-governed-gui-training-controls--run-state-lifecycle)
  - [2.16. SSOT Jupyter Notebook Generation & Cross-Workspace
    Staging](#216-ssot-jupyter-notebook-generation--cross-workspace-staging)
  - [2.17. Fleet 1-Epoch Diagnostics & Kaggle Models Checkpoint
    Publishing](#217-fleet-1-epoch-diagnostics--kaggle-models-checkpoint-publishing)
  - [2.18. Zero-Warning Tensor Memory Isolation & Telemetry Stream Segregation
    (v16.9.25)](#218-zero-warning-tensor-memory-isolation--telemetry-stream-segregation-v16925)
  - [2.19. Forex Parquet Locality & Telemetry Progress Sync
    (v16.9.26)](#219-forex-parquet-locality--telemetry-progress-sync-v16926)
  - [2.20. Validation Batch Telemetry & Live Telemetry Progress Synchronization
    (v16.9.28)](#220-validation-batch-telemetry--live-telemetry-progress-synchronization-v16928)
  - [2.21. PyTorch & Transformers v5 Stack Integration](#221-pytorch--transformers-v5-stack-integration)
  - [2.22. Turing Non-Tensor-Core Hardware cuDNN Bug
    Remediation](#222-turing-non-tensor-core-hardware-cudnn-bug-remediation)
  - [2.23. Multi-Task SOTA Metric Ingestion & Perceptual Telemetry
    Synchronization](#223-multi-task-sota-metric-ingestion--perceptual-telemetry-synchronization)
  - [2.24. Kaggle Models Hub Metadata Sync & Whitepaper Citations
    (v16.9.46)](#224-kaggle-models-hub-metadata-sync--whitepaper-citations-v16946)
  - [2.25. Monotonic Ratchet (Pair Rule) & `RatchetViolation` Guard
    (v16.9.67)](#225-monotonic-ratchet-pair-rule--ratchetviolation-guard-v16967)
  - [2.26. Bounded Epoch Budget & Honoured Early Stop
    (v16.9.65)](#226-bounded-epoch-budget--honoured-early-stop-v16965)
  - [2.27. Pareto Model Soup Service
    (v16.9.66)](#227-pareto-model-soup-service-v16966)
  - [2.28. Publication-Grade FID & Unverified Historical FID Rows
    (v16.9.67)](#228-publication-grade-fid--unverified-historical-fid-rows-v16967)
  - [2.29. Sidecar Security Model & OpenAPI Contract (v16.9.64,
    v16.9.68)](#229-sidecar-security-model--openapi-contract-v16964-v16968)
  - [2.30. Ecosystem Facts & GUI Training Verdict (v16.9.93,
    v16.9.94)](#230-ecosystem-facts--gui-training-verdict-v16993-v16994)
  - [2.31. Manifold Task from `dataset_info.yaml` (v16.9.100,
    v16.9.101)](#231-manifold-task-from-dataset_infoyaml-v169100-v169101)
  - [2.32. Stochastic Weight Averaging
    (v16.9.107)](#232-stochastic-weight-averaging-v169107)
  - [2.33. FID Re-evaluation Tool & Provenance Ledger
    (v16.9.107)](#233-fid-re-evaluation-tool--provenance-ledger-v169107)
  - [2.34. Version Single Source, Lint & Review Fixes
    (v16.9.122)](#234-version-single-source-lint--review-fixes-v169122)
  - [2.35. Causal Language Model Instruction Tuning & Dynamic VRAM
    Probing](#235-causal-language-model-instruction-tuning--dynamic-vram-probing)
  - [2.36. Container Targets, Resume & Platform Fixes (v16.9.140 to
    v16.9.147)](#236-container-targets-resume--platform-fixes-v169140-to-v169147)
  - [2.37. Shard I/O, Offset Cache & Locality Sampling (v16.9.148 to
    v16.9.154)](#237-shard-io-offset-cache--locality-sampling-v169148-to-v169154)
  - [2.38. Quality Score, Optimizer Groups & Batch Invariant (v16.9.144 to
    v16.9.152)](#238-quality-score-optimizer-groups--batch-invariant-v169144-to-v169152)
  - [2.39. Task-Type Resolver & Optional Dependency Adapter (v16.9.155 to
    v16.9.157)](#239-task-type-resolver--optional-dependency-adapter-v169155-to-v169157)
  - [2.40. ONNX Release Variants, Model Metadata & MT5 Artefact (v16.9.158 to
    v16.9.195)](#240-onnx-release-variants-model-metadata--mt5-artefact-v169158-to-v169195)
  - [2.41. Run Settings, Resume & Generator State (v16.9.159 to
    v16.9.190)](#241-run-settings-resume--generator-state-v169159-to-v169190)
  - [2.42. Losses, Scores & Calibration (v16.9.161 to
    v16.9.208)](#242-losses-scores--calibration-v169161-to-v169208)
  - [2.43. Device Memory, DXGI Budget & DirectML (v16.9.168 to
    v16.9.197)](#243-device-memory-dxgi-budget--directml-v169168-to-v169197)
  - [2.44. Preprocessing, Class Labels & JSON Shard Labels (v16.9.180 to
    v16.9.203)](#244-preprocessing-class-labels--json-shard-labels-v169180-to-v169203)
  - [2.45. Kaggle Cloud Pipeline & Hub Root (v16.9.169 to
    v16.9.214)](#245-kaggle-cloud-pipeline--hub-root-v169169-to-v169214)
  - [2.46. Shard Offset Index & Fast WebDataset Open (v16.9.215 to
    v16.9.218)](#246-shard-offset-index--fast-webdataset-open-v169215-to-v169218)
  - [2.47. Kaggle Run Fixes: Dedupe, Logs & Export Probe
    (v16.9.216–223)](#247-kaggle-run-fixes-dedupe-logs--export-probe-v169216223)
  - [2.48. Visual Manifold Training & WebDataset Enhancements (v16.9.232)](#248-visual-manifold-training--webdataset-enhancements-v169232)
  - [2.49. Financial Forecasting Validation & Calibration Enhancements
    (v16.9.233)](#249-financial-forecasting-validation--calibration-enhancements-v169233)
  - [2.50. YOLO Object Detection Training & Evaluation Enhancements
    (v16.9.234)](#250-yolo-object-detection-training--evaluation-enhancements-v169234)
  - [2.51. Unified Model Configuration Schema & Validator (v16.9.235)](#251-unified-model-configuration-schema--validator-v169235)
  - [2.52. Standardized Telemetry & History Recording Pipelines (v16.9.236)](#252-standardized-telemetry--history-recording-pipelines-v169236)
  - [2.53. Single-Repository Cloud Notebook Execution Architecture
    (v16.9.240)](#253-single-repository-cloud-notebook-execution-architecture-v169240)
  - [2.54. CPython 3.14.10, ONNX Export & Cloud/DDP Hardening
    (v16.9.247-254)](#254-cpython-31410-onnx-export--cloudddp-hardening-v169247-254)
  - [2.55. Kaggle DDP LPIPS, Resume Scaling & Cache-Flush Hardening
    (v16.9.265)](#255-kaggle-ddp-lpips-resume-scaling--cache-flush-hardening-v169265)
- [3. Judicial Audit Engine](#3-judicial-audit-engine)
  - [3.1. Framework Agnosticism & Type
    Guards](#31-framework-agnosticism--type-guards)
  - [3.2. Fast-Path Correlator](#32-fast-path-correlator)
- [4. Universal Models Registry & SOTA
  Baselines](#4-universal-models-registry--sota-baselines)
- [5. Universal SOTA Telemetry & Cloud
  Sync](#5-universal-sota-telemetry--cloud-sync)
  - [5.1. Multi-GPU DataParallel Capabilities (Kaggle
    Scale)](#51-multi-gpu-dataparallel-capabilities-kaggle-scale)
  - [5.2. Universal Hardware Inference](#52-universal-hardware-inference)
  - [5.3. Hybrid Cloud Synchronization & Tiered
    Lifecycle](#53-hybrid-cloud-synchronization--tiered-lifecycle)
  - [5.4. Multi-Account Kaggle Cloud Telemetry & Live
    Monitor](#54-multi-account-kaggle-cloud-telemetry--live-monitor)
  - [5.5. Kaggle Cloud TPU v5e-8 & PyTorch/XLA
    Backend](#55-kaggle-cloud-tpu-v5e-8--pytorchxla-backend)
- [6. Distributed Edge Training: LemGendary Cloud
  Link](#6-distributed-edge-training-lemgendary-cloud-link)
  - [6.1. Federated Gradient Accumulation
    (Average-Sync)](#61-federated-gradient-accumulation-average-sync)
  - [6.2. Memory-Sentinel WebGPU Zero-Copy
    Export](#62-memory-sentinel-webgpu-zero-copy-export)
- [7. Universal Instruction-Tuned Causal LLM Fine-Tuning & Dynamic Dataset
  Ingestion](#7-universal-instruction-tuned-causal-llm-fine-tuning--dynamic-dataset-ingestion)
  - [7.1. GenericCausalLLM Architecture & Dynamic HuggingFace Backbone
    Wrapping](#71-genericcausalllm-architecture--dynamic-huggingface-backbone-wrapping)
  - [7.2. QLoRA Parameterization via unified_models_v2.yaml & PEFT
    Injection](#72-qlora-parameterization-via-unified_models_v2yaml--peft-injection)
  - [7.3. Dynamic Dataset Discovery for Arbitrary LLM
    Manifolds](#73-dynamic-dataset-discovery-for-arbitrary-llm-manifolds)
  - [7.4. Multi-Turn ChatML Loss Formulation & Assistant-Only Prompt
    Masking](#74-multi-turn-chatml-loss-formulation--assistant-only-prompt-masking)
  - [7.5. Tri-Format Deployment Export: PyTorch, ONNX FP32/FP16 & Edge
    Quantization](#75-tri-format-deployment-export-pytorch-onnx-fp32fp16--edge-quantization)
  - [7.6. Edge Hardware Optimization Profile (4GB VRAM
    Containment)](#76-edge-hardware-optimization-profile-4gb-vram-containment)
- [8. Conclusion](#8-conclusion)
  - [8.1. Implementation Status](#81-implementation-status)

---

## 1. Abstract

The LemGendary Model Training Suite is the orchestration layer that trains,
evaluates and exports the vision, restoration, quality-assessment, financial
time-series and causal LLM models of the LemGendary ecosystem. This paper
documents release v16.9.232-STABLE. It covers the curriculum governor and its
Monotonic Ratchet (pair rule, enforced by a `RatchetViolation` guard), the
bounded epoch budget with an honoured early stop, the 4-pillar completion
invariant, publication-grade FID evaluation (`feature=2048`, chunks of at most
two samples), the Pareto Model Soup service, optional Stochastic Weight
Averaging (SWA, off by default, Section 2.32) and the sidecar security model.
Features that earlier revisions described but the code does not run are marked
as not active or not implemented (Section 8.1). Historical FID rows of four
models are unverified (Section 2.28); the FID re-evaluation tool (Section 2.33)
can re-measure their checkpoints. Releases v16.9.140 to v16.9.157 decode
container targets for every task, resume mid-epoch deterministically, read
shards by byte offset, score restoration models with one quality formula
($\text{PSNR} + 20 \cdot \text{SSIM} - 20 \cdot \text{LPIPS}$, FID as a
separate gate) and keep the effective batch exact across resolution jumps
(Sections 2.36 to 2.39).

---

## 1.1 What LemGendary Model Training Suite Does (In Plain English)

**LemGendary Model Training Suite** is a core component of the LemGendary AI
Ecosystem engineered for deterministic, production-grade execution within its
target domain. It takes structured inputs (such as images, text, telemetry, or
workspace configurations), processes them through a specialized architecture or
pipeline, and produces validated, reproducible outputs ready for downstream
studio workflows, evaluation gates, and local or cloud deployment.

## 2. High-Fidelity "Nuclear" Hardening

The suite enforces a strict high-fidelity baseline to ensure models learn
complex textures and micro-artifacts from the very first epoch.

### 2.1. Dynamic Memory-Sentinel (Batch Decoupling)

- **Absolute Sentinel Authority**: Acts as the absolute physical authority. It
  treats `batch_size` from config as a maximum boundary and autonomously
  throttles it downwards if the local physical VRAM cannot hold it, permanently
  preventing system RAM paging.
- **Atomic Re-Audit**: Performs a fresh hardware probe every time the resolution
  ladder jumps, ensuring peak physical throughput at low resolutions while
  automatically throttling for high-res stability.
- **Sub-Nuclear 4GB Lockdown**: On GTX 1650/4GB cards, it enforces a strict
  **Serial-Only Mode** after an OOM, delivering a **2x performance gain** by
  preventing Windows System RAM paging.
- **Hardware-Aware Resolution Capping (not active)**: `config.yaml` declares
  `max_allowed_local_resolution: 640` and `max_allowed_cloud_resolution: 512`,
  but the training code does not read these keys (review finding D-07), so they
  do not cap the ladder. The governor only clamps the configured `input_size` to
  the hardware cap before training starts.
- **Worker Lifecycle Graceful Shutdown & GC Teardown**: Explicitly reaps
  training DataLoader iterator processes (`persistent_workers=False`), caps
  workers, and injects `gc.collect()` and `torch.cuda.empty_cache()` teardown
  sequences before spawning the validation pipeline. This eliminates System RAM
  hoarding and extreme VRAM fragmentation, stabilizing high-resolution
  validation on Kaggle kernels (T4).
- **Multi-GPU DataParallel Gathering Safeguard**: Automatically detects multiple
  CUDA devices and wraps the active manifold in PyTorch's `DataParallel` engine.
  Fixes primary-device VRAM bottlenecking by eliminating naive `gpu_count`
  micro-batch multiplication at high resolutions ($\ge 512\text{px}$) and for
  restoration architectures. GPU 0 is protected from output gathering saturation
  and loss graph spikes, utilizing Universal Gradient Accumulation to maintain
  the target effective batch size.
- **Dynamic Headroom Tiering & Pre-Jump Dry-Run Probe**: Enforces a 30% free
  VRAM safety headroom margin (`safety_multiplier = 0.70`) for spatial ladders
  $\ge 512\text{px}$ and perceptual loss engines (LPIPS/VGG). **Not active**:
  the pre-jump dry-run probe and the resolution-jump veto
  (`MemorySentinel.veto_resolution_jump`,
  `SmartTrainingGovernor.veto_resolution_jump`) have no caller in the training
  loop. Since v16.9.67 the governor veto can only anchor at or above the current
  resolution, so it can never lower the resolution once it is wired in.
- **Hardware ECC, CUDA Kernel Compatibility & Virtual Memory Fragmentation
  Guard**: Detects uncorrectable ECC hardware errors and CUDA compute kernel
  incompatibilities (such as Pascal sm_60 on modern CUDA 12 builds) during
  pre-flight sanity checks with clear diagnostic recovery guidance and
  auto-remediation, and configures
  `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` to eliminate CUDA memory
  allocator fragmentation.
- **Validation Coverage (no sharding)**: No validation sharding is implemented.
  The code reads no `high_fidelity_fraction` key, so the 30% validation shard
  with auto-expansion described in earlier revisions is not in effect. Financial
  Time-Series & Forex Predictors evaluate 100% of the validation manifold every
  epoch for Walk-Forward temporal progression matrices.
- **Windows Memory-Mapped Sequence Multiprocessing Guard**: PyTorch `DataLoader`
  with `num_workers > 0` on Windows uses `multiprocessing.spawn`, duplicating
  dataset indices and memory-mapped file handles into each worker process
  (consuming 20+ GB across 4 workers). For large time-series manifolds (e.g.
  16-symbol Forex), the suite strictly enforces `num_workers = 0` on Windows,
  keeping total process RAM at 1.1 GB, eliminating 50GB+ pagefile thrashing, and
  keeping `.npy` arrays cached in the OS file cache for $12.5\times$ faster
  batch throughput (0.27s vs 3.43s).

### 2.2. Intelligent Curriculum & Sawtooth Governance

- **Universal Monotonic Progression Ratchet (pair rule)**: The curriculum moves
  through `(resolution, data fraction)` rungs and never steps backwards (Section
  2.25). Resolution never decreases. Within one resolution step the data
  fraction never decreases ($f_{t+1} = \max(f_t, f_{\text{new}})$). The fraction
  may reset to a lower value only when the resolution steps up. Resumed sessions
  on cloud environments (e.g. Kaggle/Colab) retain the highest fraction recorded
  in `metrics.csv`. Data fraction strides are 20% (`fraction_increment: 0.20`).
- **Publication-Standard FID 2048 & Micro-Chunked Memory Isolation**: The
  validation subsystem computes Frechet Inception Distance on the
  2048-dimensional final pooling layer (`feature=2048`). Inception forward
  passes run in micro-chunks of at most two samples (`chunk_size = 2`) for both
  real and reconstructed images (Section 2.28). The historical FID rows of
  `codeformer`, `ffanet_indoor`, `mprnet_deraining` and `mirnet_lowlight` were
  rewritten by the removed `tools/recalibrate_fid.py` and are unverified;
  `python -m training.fid_reeval` re-measures them (Section 2.33).
- **Pareto Model Soup (vault checkpoint blending)**: `lemtrain soup` and
  `POST /api/models/{model_key}/soup` blend a model's vault checkpoints
  (`vault_psnr.pth`, `vault_lpips.pth`, ...) into one weighted average
  checkpoint (Section 2.27). With optional Stochastic Weight Averaging (Section
  2.32) the averaged weights are one more vault, `vault_swa.pth`. Whether a
  blend beats its donors is not checked automatically and must be measured per
  model.
- **Universal Quality Scorecarding**: Restoration, enhancement and face
  models are scored with PSNR, SSIM and LPIPS on every epoch; FID is a
  separate publication gate checked against the SOTA targets (Section 2.38).
- **Continuous Parameter Predictor Calibration**: Standardized validation MAE
  telemetry for continuous parameter predictors (like `upn_v2`), recording MAE
  directly into `metrics.csv`.
- **Professional Multi-Task Restoration**: Fully integrated multi-headed
  Mixture-of-Experts (MoE) routing engine with 11 specialized restoration heads
  dynamically trained under Dynamic Filename Task Ingestion.

### 2.3. Hardened Resolution Ladders & SOTA Guards

- **Universal 15% Initial Manifold Fraction**: All model training pipelines
  initiate training from 15% dataset fraction ($0.15$) on the lowest ladder rung
  (`res_ladder[0]`), progressing through gradual intra-resolution expansion
  ($15\% \to 35\% \to 55\% \to 75\% \to 100\%$) governed by maturity soak
  windows (`maturity_soak: 5` in `config.yaml`), performance plateaus, and
  overfitting indicators.
- **Steady-Improvement Soak Propulsion (v16.9.43)**: Prevents steadily improving
  models from stagnating at $15\%$ data fraction when validation quality
  increases every epoch ($\Delta q \ge \text{min\_delta}$). Once
  `epochs_since_step >= manifold_maturity` (default 3 epochs) with
  non-regressing quality, `fraction_soak_complete` automatically advances
  `current_fraction` by $+20\%$ (`fraction_increment = 0.20`), and
  `deepening_ready` promotes spatial resolution once $100\%$ data fraction and
  `stride_threshold` are satisfied.
- **Bounded Epoch Budget**: The configured epoch count is a hard cap. Training
  stops on convergence (4-pillar completion), on the governor's early-stop
  signal, or when the budget is reached. Budget extensions are opt-in through
  `training_budget.max_extension_epochs` (Section 2.26). The open-ended loop of
  earlier revisions, which added 10 epochs whenever the budget was reached, was
  removed in v16.9.65.
- **Ladder-Aware Progression**: Reaching SOTA targets at sub-maximal resolutions
  triggers a **Forced Spatial Jump** to the next rung (e.g., 256px → 384px). The
  dataset fraction then starts again at a lower value (the configured initial
  fraction after a regular jump, 50% after a forced SOTA jump). The pair rule
  allows this reset because the resolution steps up.
- **SOTA Hardening Guard**: Enforces a mandatory **2-epoch "Hardening Period"**
  for every resolution rung to solidify weights.
- **Overfitting Rescue Protocol**: Overrides tactical recoils and cooldown locks
  when trend-based overfitting is diagnosed, force-expanding the dataset
  fraction (+20% data) to break the overfitting attractor.
- **SOTA Verification**: Verifies SOTA targets on 100% of training data at final
  resolution before permitting export.

#### 2.3.1. Authoritative 4-Pillar Fully-Trained Verification Invariant

The training engine and GUI telemetry enforce an absolute, non-negotiable
invariant before designating any model as **`FULLY TRAINED`**:

$$
\text{FullyTrained} = \left(\bigwedge_{m \in \mathcal{M}_{\text{target}}}
\text{Passed}(m, T_m)\right) \land (\text{LadderPassed}) \land
(\text{DataFraction} \ge 1.0) \land (\text{Epochs} \ge 20)
$$

1. **Pillar 1: Multi-Metric SOTA Target Satisfaction ($100\%$)**:
   - The engine validates **every single metric** defined in the model's
     `sota_targets` dictionary within `unified_models_v2.yaml`.
   - Directionality is strictly enforced: higher-is-better metrics
     ($\text{PSNR}$, $\text{SSIM}$, $\text{SRCC}$, $\text{PLCC}$,
     $\text{Accuracy}$, $\text{mAP50}$, $\text{DirAcc}$, $\text{WinRate}$,
     $\text{Sharpe}$, $\text{Sortino}$) must satisfy
     $\text{Achieved} \ge \text{Target}$; lower-is-better metrics
     ($\text{LPIPS}$, $\text{FID}$, $\text{MAE}$, $\text{MaxDD}$,
     $\text{TP\_MAE}$, $\text{SL\_MAE}$, $\text{Rank\_Margin}$) must satisfy
     $\text{Achieved} \le \text{Target}$.
   - If even one defined metric fails to meet its target, SOTA is not achieved
     ($\text{sota\_targets\_met} < \text{sota\_targets\_total}$).
2. **Pillar 2: Complete Resolution / Confluence / Context Ladder Traversal**:
   - **Vision Models**: Model must have completed training at or above the
     highest rung in `res_ladder` ($\text{max\_res} \ge \text{target\_res}$,
     typically $512\text{px}$ or $640\text{px}$). Reaching SOTA at
     $256\text{px}$ does not qualify as fully trained.
   - **Forex Models**: Model must have completed all 6 walk-forward curriculum
     folds or trained through the macro daily confluence horizon
     ($\text{Fold} \ge 6 \lor \text{Horizon} \ge 1440\text{m}$).
   - **Causal LLM Assistants**: Model must operate on its maximum target context
     token window ($\text{seq\_length} \ge 2048\text{ tokens}$).
3. **Pillar 3: 100% Dataset Variety ($1.00$ Data Fraction / Full Corpus)**:
   - **Vision Models**: The model must have completed its epoch on $100\%$ of
     the training dataset manifold ($\text{Data} \ge 0.99$). Models trained on
     sub-unitary fractions ($15\%$, $35\%$, $75\%$) are strictly designated as
     `PARTIALLY TRAINED`.
   - **Causal LLM Assistants**: Model must have trained across the complete
     instruction tuning manifold without loose image sampling fraction
     constraints.
4. **Pillar 4: Minimum Epoch Convergence Threshold ($\text{Epochs} \ge 20$)**:
   - The model must have trained for at least 20 epochs
     ($\text{completed\_epochs} \ge 20$). Rapid early convergence spikes or
     premature training termination before 20 epochs strictly prohibit declaring
     training complete.

The resolution and data pillars read the governor state recorded before the
epoch audit, through the keys that `get_state()` writes (`input_size`,
`sample_fraction`; shared constants in `training/ratchet.py`, v16.9.67). A
missing key counts as 0 and can never pass. A 384px epoch that triggers a jump
to 512px is therefore no longer reported as complete.

#### 2.3.2. Automated Model Family Verification Contract (`lemtrain verify`)

To provide deterministic validation, prevent regressions across model releases,
and enforce contract conformance before cloud synchronization, `lemtrain`
integrates the model family verification engine (`training/verification/`):

1. **Loadability Contract**:
   Validates weights loading from checkpoint artifacts (`.pth`, `.pt`), verifies
   minimum binary size thresholds ($\ge 1024\text{ bytes}$), mandatory state
   dictionary keys (`model_state_dict`), and format versions.
2. **Forward Determinism Contract**:
   Verifies forward invariance under fixed seeds ($S = 42$) across repeated
   evaluation passes:
   $$
   \max |f(x; \theta)_{\text{trial } 1} - f(x; \theta)_{\text{trial } 2}| \le
   \epsilon_{\text{atol}}
   $$
3. **Metric Threshold Contract**:
   Validates held-out evaluation performance against target directional bounds
   from `unified_models_v2.yaml`.
4. **Export Equivalence Contract**:
   Measures absolute numerical parity between native PyTorch forward passes and
   compiled ONNX FP32 / ONNX FP16 runtime engines on CPU:
   $$
   \Delta_{\text{max}} = \max |y_{\text{pytorch}} - y_{\text{onnx}}| \le
   \text{tol}_{\text{family}}
   $$
5. **Schema Conformance Contract**:
   Validates header schemas, types, and sequence order for `metrics.csv` and
   `history.csv` against canonical schemas defined in
   `training/telemetry/schemas.py`.

The CLI command `python cli.py verify {model} [-c checkpoint] [-o report.json]`
executes this contract and emits structured machine-readable reports.

### 2.4. Checkpoint Resumption & Singularity Hardening

- **Recovered Governor Topology Synchronization**: When restoring from a
  checkpoint, the engine (`training/core_loop.py`) directly reconfigures the
  active dataset strategy (`train_ds.update_strategy` / `sample_fraction`) and
  rebuilds the active DataLoader worker processes (`rebuild_train_loader`) to
  match the exact recovered ladder rung and dataset fraction.
- **Unified Hub Checkpoints**: Completely obsoletes volatile local checkpoint
  directories. All models, whether training locally or on Kaggle, directly sync
  `_latest`, `_best`, `_progress`, and `_vault_` checkpoints exclusively to
  their respective `LemGendaryModels/<model_name>/checkpoints` vault.
- **Kaggle Best-Only Mode & Recovery Guards (v16.9.278)**: On Kaggle
  (`on_kaggle()`), `CheckpointLifecycleManager` skips `progress.pth`,
  `latest.pth`, and `vault_*.pth`, persisting only `best.pth` (~3 GB vs ~15 GB
  per epoch for LLMs). `training/checkpoint/recovery.py` also honors
  `LEM_FRESH_START=1` (skip all checkpoint discovery) and
  `LEM_RESUME_FROM_BEST=1` (resume strictly from `best.pth`, ignoring
  `progress.pth` and `latest.pth`).
- **Resolution Jump Cooldown-Starvation Escape (v16.9.278)**: In
  `training/governance/epoch_audit.py`, lowered the cooldown-override soak
  threshold to `max(min_soak, plateau_patience)` and allowed plateaued
  full-data rungs (`trend.is_plateaued and not verdict.is_expanding`) to
  promote to the next resolution even when `cooldown_remaining > 0`.
- **Proactive Host-RAM DataLoader Worker Guard (v16.9.278)**: In
  `training/data/loaders.py`, `_guard_host_ram_workers()` checks
  `psutil.virtual_memory().available / WORLD_SIZE` before spawning workers and
  clamps `num_workers` to `0` (`persistent_workers=False`) when per-rank host
  RAM is `< 16 GB` for Forex Parquet manifolds (or `< 6 GB` generally),
  preventing Kaggle cgroup OOM notebook restarts.
- **Distributed Rank Cadence Synchronization**: Under multi-GPU DDP training,
  all ranks synchronously update their local `last_progress_save_time` inside
  `save_progress_now` before delegating physical atomic disk operations to
  Rank 0. This prevents non-zero worker ranks from retaining stale timestamps
  and forcing spurious intra-epoch checkpoint saves across rapid DDP decision
  intervals (resolving Pathology 70).
- **Safe Non-Destructive Export Instantiation**: Replaced legacy `shutil.rmtree`
  overarching folder wipes with precise, non-destructive
  `os.makedirs(exist_ok=True)` logic, structurally preventing catastrophic
  deletion of trained physical model checkpoints across projects.
- **The Scheduler Shield**: Dynamically inspects candidate checkpoints for
  poisoned/advanced step counts. If detected, it overrides and re-anchors the
  loaded scheduler steps back to actual epoch progress.
- **Velocity Bomb Prevention (Rollback Isolation)**: During a SOTA Rollback, the
  Governor surgically decouples the model weights from the learning rate
  chronometer. It reverts the weights to the safe baseline but intentionally
  bypasses chronological scheduler rewinding. This prevents the learning rate
  from violently spiking back to early-stage `max_lr` values, ensuring the model
  gently seats into a cold, stable manifold.
- **Metric Singularity & Live Polarity Shield**: The Metric Singularity Shield
  triggers a tactical recoil and rollback to SOTA weights immediately if
  PLCC/SRCC hit NaN. **New in v1.2.2**: The Live Polarity Shield monitors the
  manifold directly during training; if `SRCC < 0.0` or `PLCC < 0.0` is detected
  mid-epoch, it immediately flags a "Polarity Collapse", rejecting the epoch and
  triggering an instant SOTA rollback to purge inverted weights.
- **Absolute Anti-Loop Guard (Dead Man's Switch) (not implemented)**: Earlier
  revisions described an `absolute_patience` limit (15 epochs) that severs the
  loop and forces a hard SOTA rollback. The current code has no such limit. A
  stalled run ends through the bounded epoch budget (Section 2.26).
- **Model-Aware Adaptive Loop-Breaker & Loop Guards (v16.3.2) (not active)**:
  The breakout logic (spatial resolution promotion, drift-gate relaxation and
  the `breakout_lock` shield) exists, but
  `SmartTrainingGovernor.register_rollback` has no caller in the training loop
  (review finding D-10), so it never runs. If it is wired in, the breakout goes
  through `_commit_rung` and can only promote the resolution.
- **Autonomous Resolution Escalation & Dynamic Limits (v16.3.3) (not active)**:
  The escalation to the next rung in `res_ladder` (`256px -> 384px`, fraction
  reset to 15%) and the relaxed `get_active_regression_limit()` both depend on
  rollback registration, which is never invoked (see above).
- **Proven-Manifold Protection (hold and cool)**: When validation quality
  regresses, the manifold turns turbulent or collapses, the governor never
  retreats resolution or data fraction. It holds the current rung, multiplies
  the learning rate by `cooling_factor` (default 0.5), sets the stabilization
  lock and starts a 5-epoch cooldown. The intra-resolution data recoil of
  earlier revisions (e.g. `75% -> 55%` at `512px`) is removed because it broke
  the Monotonic Ratchet.
- **Atomic Governor Fraction Expansion Persistence & Checkpoint State Flush
  (v16.3.4)**: Solves cloud session preemption rollback during dynamic dataset
  fraction expansion. When the SOTA Guard triggers sample fraction promotion
  (e.g. `75% -> 90% -> 100%`), the engine immediately updates the active
  DataLoader topology, flushes `governor.get_state()` into the checkpoint
  payload, and overwrites both `_latest.pth` and `_best.pth` on disk. Hub Lock
  skip-paths are anchored directly to live governor telemetry, guaranteeing that
  cloud restarts resume precisely at the expanded manifold fraction rather than
  reverting to pre-expansion checkpoints.
- **Zero-Cost Resumption Fast-Forwarding & Metric Smoothing (v16.9.244)**:
  Eliminates DataLoader fast-forward decoding bottlenecks and transient rate
  skew when resuming intra-epoch from `progress.pth`. The engine couples
  `ResumableBatchSampler.set_start_batch(resume_step)` to slice sample indices
  in memory at $O(1)$ complexity, avoiding disk reads and image decompressions
  for completed batches. WebDataset readers support shard-level offset skipping
  (`skip_shards_offset` / `set_start_shard`) to bypass whole `.tar` archives
  instantly. Training loaders configure `persistent_workers=True` and
  `non_blocking=True` memory transfers, preserving active worker processes and
  pinned OS buffer caches across phases. Simultaneously, `BatchClock` anchors
  its active timer precisely to the first un-skipped batch and applies adaptive
  Exponential Moving Average (EMA) rate smoothing, filtering out worker queue
  initialization latency and preventing distorted $s/\text{it}$ and ETA spikes.
- **Universal Checkpoint Format Versioning & Bit-Reproducible Resumption
  (v16.9.158)**:
  Enforces atomic writes via write-temp-and-rename (`safe_atomic_save`) with
  disk
  headroom validation and lock backoff retries. Every saved checkpoint attaches
  `checkpoint_format_version` (Version 2). Checkpoint loading
  (`safe_load_checkpoint`)
  validates format version bounds and transparently migrates legacy state dict
  keys
  (`state_dict`, `model`) while raising explicit `CheckpointMigrationError` on
  incompatible future formats. Resumption guarantees exact bit-reproducibility
  across
  restarts by capturing and restoring the complete execution state: model
  weights,
  optimizer state, LR scheduler state, AMP scaler state, governor state,
  ResumableBatchSampler
  progress, and host/device random number generator states (`rng_state` and
  `rng_state_ranks`).
- **ONNX Trace Resilience (FakeTensor Guards)**: Dynamically wraps unmapped
  `FakeTensor` memory pointer access (`data_ptr()`) during FX/ONNX graph tracing
  within the DataParallel multi-GPU engine to prevent false-positive
  segmentation faults during structural graph export.
- **Clean Training Initialization (--clean / --fresh)**: Operators can trigger
  pristine training starts via the `--clean` / `--fresh` flag, which instructs
  Hub Sync to bypass `git lfs pull`, purges existing local checkpoints and
  locks, resets `curriculum_state.json`, and wipes `metrics.csv` to begin
  strictly from epoch 1.
- **Restored Fraction Is Kept (v16.9.67)**: A checkpoint's saved data fraction
  is restored as-is. The earlier early-epoch guard, which lowered a legacy 100%
  fraction to the configured initial fraction for checkpoints without
  `epoch_count`, was removed because it stepped the fraction backwards at the
  same resolution. To restart a model from the initial fraction, use a clean run
  (`--clean` / `--fresh`).
- **Real-Time Cross-Model Checkpoint Parity**: All training workflows (both
  standard PyTorch pipelines and governed YOLO runners) enforce continuous
  dual-path synchronization: active rung checkpoints (`best.pt`, `best.pth`,
  `last.pt`, `progress.pth`) are mirrored to `checkpoints/<model_key>/` and
  `LemGendaryModels/<model_key>/checkpoints/` on every epoch and stage
  completion.
- **Sub-Second Minibatch Cancellation Protocol**: Training loops incorporate
  non-blocking cancellation listeners. For YOLO models, an `on_train_batch_end`
  callback sets `trainer.stop = True` within milliseconds of an abort signal,
  while standard PyTorch models evaluate `cancel_check()` at batch boundaries,
  permanently preventing mid-epoch runaway execution.
- **Mid-Rung Checkpoint Resumption & Stage Skip Protocol (v16.9.12)**: Solved
  premature epoch-1 restart bugs across both governed YOLO curricula and
  standard PyTorch pipelines. The checkpoint recovery subsystem
  (`training/checkpoint/recovery.py` and `training/governance/yolo_governor.py`)
  dynamically interrogates candidate checkpoint metadata (`torch.load`). If a
  ladder rung was already completed, it skips directly to the next stage; if
  interrupted mid-rung, it activates `resume=True` pointing to `last.pt` and
  resumes execution from `ckpt_epoch + 2` without resetting optimizer states or
  epoch counters.
- **PyTorch 2.6+ Checkpoint Unpickling Resilience & Fallback (v16.9.34)**:
  PyTorch 2.6+ enforces `weights_only=True` by default during `torch.load()`.
  When loading complex serialized model topologies (such as Ultralytics
  `DetectionModel` checkpoints), standard loads raise an `UnpicklingError`. The
  recovery layer implements an automatic `weights_only=False` fallback handler,
  ensuring legacy and complex weights are loaded cleanly without dropping
  checkpoint metadata.
- **Cumulative Historical Telemetry Epoch Anchoring (v16.9.34)**: Resumption
  routines cross-reference physical checkpoint dictionary states against
  cumulative history stored in `metrics.csv`:
  `completed_prior_epochs = max(completed_prior_epochs, csv_epochs)`. This
  permanently prevents multi-stage curriculum engines from resetting to early
  epoch counts when intermediate checkpoints lack embedded cumulative metadata.
- **Dynamic Horizon Runway Extension (v16.9.35)**: Solves static epoch
  denominator inversions (such as `266/150`) where training runs extended past
  preset targets format against obsolete bounds. Calculates dynamic training
  horizons via `stage_total_epochs = max(total_epochs, stage_start_epoch + 100)`
  and continuously extends `trainer.epochs` ahead of execution by 100 epochs
  throughout long-running runs.
- **Telemetry 1-Indexed Epoch Synchronization (v16.9.35)**: Standardizes epoch
  serialization across `TelemetryEngine.write_epoch_row` so that 1-indexed
  global epoch counters map 1-to-1 with rows in `metrics.csv`, eliminating
  off-by-one overwrites between consecutive epoch executions.
- **Universal Highest-Epoch Checkpoint Selection (v16.9.41)**: Resolved a
  critical checkpoint rollback vulnerability across all 23 production models.
  Previously, checkpoint discovery prioritized `progress.pth` over `latest.pth`
  and `best.pth`. In long-running models with pre-existing intra-epoch snapshots
  (e.g. `mirnet_exposure`, `nima_aesthetic_pro`, `nima_authenticity`), an older
  `progress.pth` from early epochs could supersede `latest.pth`, threatening up
  to dozens of epochs of completed training. The recovery engine dynamically
  inspects candidate metadata (`torch.load`) across
  `("latest", "best", "progress", "latest_epoch")` and selects the candidate
  checkpoint with the highest completed epoch and latest modification timestamp.
- **Automated Stale Progress Checkpoint Purge (v16.9.41)**: Injected automated
  lifecycle cleanup into `CheckpointLifecycleManager`: whenever `latest.pth`
  represents an epoch greater than or equal to `progress.pth`, the stale
  intra-epoch snapshot is immediately purged from `checkpoints/`, eliminating
  checkpoint ambiguity and preventing regression to earlier epochs.
- **Checkpoint Resumption Fraction Preservation & Post-Audit State Persistence
  (v16.9.43)**: Restores `epoch_count`, `last_res_jump_epoch`,
  `last_action_epoch`, and `history` inside `SmartTrainingGovernor.load_state()`
  prior to evaluating legacy state guards, and reconciles curriculum fraction
  and resolution against `metrics.csv` on startup so models at $100\%$ data
  fraction (`sample_fraction = 1.0`) never regress to $15\%$ on resume. Reorders
  `run_training` so `metrics.csv` records the active `pre_audit_gov_state` used
  during the completed epoch while `latest.pth` and `best.pth` persist the
  post-audit `governor_state`, and slices `MultiTaskDataset` and
  `InstructionDataset` manifolds deterministically in-memory
  (`random.Random(42)`) without re-initializing container readers.
- **Authoritative Single Source of Truth Persistence (`LemGendaryModels/`)
  (v16.9.12)**: Fixed workspace relative path resolution in `recovery.py` and
  aligned all training engines so that
  `LemGendaryModels/<model_key>/checkpoints/` and
  `LemGendaryModels/<model_key>/metrics.csv` serve as the primary authoritative
  persistence storage across the entire development tree.
- **Literature & Reference Paper Citations (v16.9.12)**: Embedded canonical
  academic paper citations, conference publications, arXiv references, and
  BibTeX entries across all model documentation in
  `LemGendaryModels/<model_key>/README.md` via `training/doc_generator.py`.
- **Senior Developer Suite Audit & Pyrefly Diagnostic Remediation (v16.9.44)**:
  Systematically resolved Pyrefly static typing diagnostics across
  `data/mt5_pipeline.py` (Timestamp `.hour` traversal and epoch time
  conversion), `models/core_restoration.py` (direct `up(x)` invocation
  eliminating manual ConvTranspose2d parameter unpacking while preserving
  16-byte memory alignment on Turing GPUs), `models/forex_predictor.py` (strict
  structural type guards on `fused_project` elements eliminating
  `Module | Tensor` type pollution), `models/master_generative.py` (explicit
  null-checks for `from_pretrained` subcomponents), `training/export/` (strict
  `nn.Module` typing on export wrappers), and `training/__init__.py` (default
  `MPLCONFIGDIR` and `MPLBACKEND` initialization eliminating sandboxed font scan
  overhead). Full 100% test battery pass with zero warnings and zero
  suppressions.

### 2.5. Mixture-of-Experts (MoE) 11-Manifold Architecture

- **Double-Softmax Squeeze Protection**: The `TaskClassifier` routing network
  natively isolates softmax activation from the loss engine, returning raw
  logits to prevent `log_softmax` gradient flattening when calculating
  Cross-Entropy gating loss.
- **Dynamic Perceptual LPIPS Balancing**: Automatically intercepts batch task
  indices during joint training to apply dynamic, sample-specific LPIPS
  multipliers scaling from `0.005` (Face Parsing) to `0.050` (Vintage & Face
  Restoration). This permanently prevents aggressive structural tasks from
  mathematically overpowering subtle intensity-based manifolds (like
  Lowlight/Exposure) via head competition.
- **Dynamic Regex Ingestion & Unified Class Index Normalization (v16.9.137)**:
  Seamlessly routes tasks like Denoise, Deblur, Derain, Dehaze, SuperRes,
  and Vintage automatically through regex extraction of physical dataset
  filenames on the fly (`professionalmultitaskrestoration_[task]_compiled...`).
  The `CombinedLoss` engine normalizes both DataLoader string tuples, single
  strings, and integer tensors into strict `torch.long` tensors
  ($\mathbf{y}_{\text{task}} \in \{0, \dots, 10\}^B$), preventing collation
  type mismatches and driving both auxiliary cross-entropy loss and dynamic
  perceptual weight scaling:
  $$
  \mathcal{L}_{\text{total}} = \mathcal{L}_1 + 0.1 \cdot
  \mathcal{L}_{\text{CE}}(\hat{\mathbf{z}}_{\text{task}},
  \mathbf{y}_{\text{task}}) + w_{\text{lpips}}(\mathbf{y}_{\text{task}})
  \cdot \mathcal{L}_{\text{LPIPS}}
  $$

### 2.6. Multi-Scale Forex Trading Architecture (`ForexPredictor`)

- **Causal Conv1D Timeframe Branches**: Processes multi-timeframe OHLCV data
  (M1, M5, M15, H1, H4, D1) through strict causal Conv1D stacks with left-only
  padding, guaranteeing zero temporal data leakage.
- **Cross-Timeframe Attention Fusion**: Fuses multi-scale feature maps with
  multi-head self-attention and currency pair embeddings into a unified feature
  manifold.
- **Timeframe Confluence Ladder (`res_ladder: [1, 5, 15, 60, 240, 1440]`)**:
  Replaces spatial pixel dimensions with MetaTrader 5 candle resolutions:
  - `M1 (1-min)`: Execution scalping and slippage minimization (Lookback: 512
    bars).
  - `M5 (5-min)`: Microstructure order-flow refinement (Lookback: 288 bars).
  - `M15 (15-min)`: Intraday trigger timing and tight stop placement (Lookback:
    192 bars).
  - `H1 (60-min)`: Intraday trend direction and volume delta confirmation
    (Lookback: 168 bars).
  - `H4 (240-min)`: Intermediate trend momentum and swing regimes (Lookback: 90
    bars).
  - `D1 (1440-min)`: Macro trend, regime classification, and structural levels
    (Lookback: 252 bars).
- **8-Metric Financial Scorecard & Domain Isolation**: Enforces quantitative
  convergence across all 8 specialized financial indicators:
  - Directional Accuracy ($\text{DirAcc} \ge 58.5\%$, higher is better)
  - Win Rate ($\text{WinRate} \ge 56.0\%$, higher is better)
  - Profit Factor ($\text{ProfitFactor} \ge 1.65$, higher is better)
  - Sharpe Ratio ($\text{Sharpe} \ge 1.85$, higher is better)
  - Sortino Ratio ($\text{Sortino} \ge 2.10$, higher is better)
  - Maximum Drawdown ($\text{MaxDD} \le 12.0\%$, lower is better)
  - Take-Profit MAE ($\text{TP\_MAE} \le 12.5\text{ pips}$, lower is better)
  - Stop-Loss MAE ($\text{SL\_MAE} \le 12.5\text{ pips}$, lower is better)
  - Strict domain isolation guarantees financial metrics never pollute vision
    model evaluation and vision metrics never distort quantitative time-series
    validation.
- **Confidence-Gated Dual Head & Loss**: Emits 3-class trade direction
  probabilities (Down/Sideways/Up) and magnitude estimates (TP/SL pips).
  Direction entropy dynamically gates Huber magnitude loss (`ForexDualLoss`) to
  prevent fitting noise on low-confidence bars.
- **Normalized Pip Scaling (`PAIR_PIP_SCALE`)**: Standardizes multi-asset
  volatility swings into Normalized Pip Units ($[0, 100]$ NPUs) via
  symbol-specific scaling factors ($1.0\times$ FX Majors, $5.0\times$
  Commodities, $10.0\times$ Gold, $20.0\text{--}40.0\times$ Indices),
  eliminating magnitude head saturation and stabilizing validation losses.
- **Calibrated Dual Loss Formulation**: Balances directional Focal/Cross-Entropy
  supervision ($0.50$) with normalized Huber regression ($0.02$, $\delta=2.0$),
  maintaining loss values in the clean $0.05\text{--}1.0$ numerical range
  matching vision restoration models.
- **Vectorized Cross-Timeframe Alignment Caching & Dynamic Hardware Scaling**:
  Precomputes cross-timeframe temporal alignment matrices in vector space
  ($O(1)$ integer array lookup replacing $35\text{M}$ individual $O(\log N)$
  binary searches per epoch). Dynamically scales physical sequence batch size by
  GPU VRAM tier (256 on 4GB GTX 1650 to maximize memory-sentinel headroom).
- **Unified Apache Parquet Streaming & LRU Row-Group Caching**: Operates
  directly on unified annual Parquet data stores
  (`ForexUniverse{year}.parquet`). Employs `ParquetRowGroupCache` for zero-seek
  random access and sub-microsecond batch tensor recovery ($<1\mu\text{s}$),
  eliminating NTFS cluster slack space and reducing dataset initialization time
  across 24M+ multi-timeframe bars to under $0.1\text{s}$.
- **Stateless ONNX Deployment**: Fully decoupled architecture exports cleanly to
  ONNX for low-latency inference in MetaTrader 5 Expert Advisors.

### 2.7. Omni-Metric Autonomous SOTA Adaptation

- **Dynamic On-the-Fly Tuning**: `SmartTrainingGovernor` dynamically audits
  model convergence against target SOTA benchmarks across all metrics
  simultaneously (e.g., PLCC, SRCC, EMD, PSNR, LPIPS, DirAcc).
- **Dynamic Severity Thresholds**: Automatically tightens deficit classification
  ($\ge 10\%$ = CRITICAL) for highly asymptotic correlation and probability
  metrics (SRCC, PLCC, Accuracy) to aggressively combat late-stage plateaus.
- **Metric Deficit Engine**: Computes the exact shortfall for any lagging metric
  $\Delta_m = \max(0, \text{Target}_m - \text{Current}_m)$ and continuously
  adjusts specific loss function components (actuators) to compensate:
  $w_{t+1} = \min(w_{\text{max}}, w_t + \alpha \cdot \Delta_{m})$.
- **Autonomous Rank-Boost Escalation**: Automatically scales pairwise
  `rank_weight` (up to `1.5`), `soft_spearman_weight` (up to `2.0`) and tightens
  `rank_margin` (down to `0.05`) when rank order metric plateaus occur in the
  Refinement Phase.
- **Dynamic Softmax Sharpening**: Softmax temperature is dynamically annealed
  down toward `min_temp` (`0.90`) to sharpen predicted score probability mass
  distributions and minimize Earth Mover's Distance.
- **Multi-Path Candidate Directory Resolver**: All generated training notebooks
  in the matrix dynamically resolve working directory candidates
  (`/kaggle/working/lemgendary-training-suite`,
  `/kaggle/working/model-training/lemgendary-training-suite`, `/kaggle/working`)
  before executing `os.chdir()` or `%pip install`, permanently eliminating
  `FileNotFoundError` across all cloud platforms.
- **Stateless ONNX Deployment**: Fully decoupled architecture exports cleanly to
  ONNX for low-latency inference in MetaTrader 5 Expert Advisors.

### 2.8. Smart Governor Plateau-Breaking Engine & Nuclear Safety Sentinels

- **3-Epoch Sustained Jolt Window**: Replaces single-epoch sawtooth LR thrashing
  with a 3-epoch sustained propulsion window, allowing AdamW momentum buffers to
  seat into new loss basins without premature cooling.
- **Early-Collapse Safety Valve**: Continuously monitors metric deltas during
  Sustained Jolt windows. If single-epoch quality regresses
  ($\Delta \text{Quality} < -0.015$), the window collapses immediately,
  triggering soft LR cooling ($0.85\times$) and momentum dampening.
- **Financial Manifold Hardening (Forex/Commodities)**: Dynamically disables
  standard Turbulence Shields for high-entropy financial time-series, doubles
  Jolt Protocol intensity ($2.0\times$ multiplier with 5-epoch sustained
  windows), and extends absolute plateau patience ($15+$ epochs) to prevent
  false-positive manifold panic retreats. Enforces a strict temperature floor
  ($\min T = 0.75$) to prevent logit explosion on low-SNR financial returns,
  categorizes the training phase as `CURRICULUM_FOLD` to block erroneous spatial
  ladder jumps, constrains the Overfitting Stress Protocol ($\le 2.0$), and
  limits differential LR jolts to $\le 1.15\times$. Collapse guard thresholds
  are explicitly recalibrated to $< 45.0\%$ Directional Accuracy.
- **Head-Differential LR Propulsion**: During REFINEMENT jolts, scales
  classification/regression head LR by $1.50\times$ while dampening backbone LR
  to $0.50\times$, protected by a strict ratio clamp
  ($\text{LR}_{\text{head}} \le 3.0 \times \text{LR}_{\text{backbone}}$).
- **Mini-SWA Plateau Recovery Pulse & Rollback Guard (not implemented)**: The
  governor sets a `trigger_mini_swa` flag on a plateau, but nothing reads it.
  There is no checkpoint averaging, no `update_bn` pass and no post-SWA rollback
  guard in the code (review finding D-10).

---

### 2.9. Differentiable Soft-Spearman Loss & Cross-Microbatch Rank Memory Bank

- **Continuous Ranking Supervision**: Replaces non-differentiable sort
  operations with a continuous sigmoid-based soft ranking formulation:

  $$
  \tilde{r}_i^p = 1 + \sum_{j \ne i} \sigma\left(\frac{p_i - p_j}{\tau}\right),
  \quad \mathcal{L}_{\text{soft\_spearman}} = 1 - \frac{\text{Cov}(\tilde{r}^p,
  \tilde{r}^t)}{\sigma(\tilde{r}^p)\sigma(\tilde{r}^t)}
  $$

- **Micro-Batch Contrastive Memory Bank**: Employs a detached FIFO queue
  ($N=32/64$) to maintain historical representation context across gradient
  accumulation steps. On 4GB GPUs where physical micro-batch size is $b=2$, this
  scales active pair comparisons from $\binom{2}{2} = 1$ to
  $\binom{32}{2} = 496$ pairs per backward pass ($41.3\times$ rank gradient
  density) without increasing VRAM allocations.

### 2.10. Spatial Statistical Pooling (Mean/Std) & Universal Safety Filter

- **Variance-Aware Feature Aggregation**: Augments standard Global Average
  Pooling ($\text{GAP}$) with spatial standard deviation channels:

  $$
  \text{Feat}(x) = \left[ \text{GAP}(x) \,\|\, \text{StdDev}_{\text{spatial}}(x)
  \right] \in \mathbb{R}^{2C}
  $$

- **Localized Defect Retention**: Prevents localized micro-defects (compression
  blocking, fine sensor noise) and small NSFW triggers occupying
  $5\%\text{--}15\%$ canvas area from being diluted by $85\%\text{--}95\%$
  background pixels.

### 2.11. Headless Kaggle Cloud Engine & Dataset Bypass

- **Zero-Browser Cloud Deployment**: Launches, monitors, and downloads
  full-scale GPU training runs (Tesla T4) directly from PowerShell
  without manual web browser intervention.
- **Kaggle Metadata API Hardening**: Strictly enforces string serialization
  (`"true"` / `"false"`) across all boolean fields (`enable_gpu`,
  `enable_internet`, `is_private`) in `kernel-metadata.json`. Resolves Kaggle
  API deserialization behavior where Python boolean values (`True`) led Kaggle's
  backend to ignore GPU flags and default worker allocation to CPU.
- **Autonomous Dataset Bypass**: Autonomously bypasses unnecessary 200GB+
  dataset downloads by inspecting `/images` and `/targets` structures directly
  on the Kaggle root block.
- **Autonomous Checkpoint Syncing**: Uses `kagglehub` model registry and kernel
  output endpoints to seamlessly pull trained `.pth` weights and `metrics.csv`
  logs into `LemGendaryModels/<model_name>/`.
- **Credential Fallback Hierarchy**: Automatically cascades from user UI prompt
  to environment variables (`KAGGLE_USERNAME`, `KAGGLE_KEY`),
  `~/.kaggle/kaggle.json`, and local `.kaggle_token`.
- **Ecosystem Facts (`training/ecosystem.py`)**: The sidecar ports, the
  Kaggle owner (including the generated notebook cells) and the documentation
  URL are read from `lemgendary-env-manager/ecosystem/ecosystem.json` through
  one loader; `LEMGENDARY_WORKSPACE_ROOT` overrides the workspace root.
- **Multi-Account Live Cloud Telemetry (`kaggle_monitor.py`)**: Supports
  multi-user credential switching across registered `.kaggle_users` profiles
  with on-demand custom account entry. Concurrently resolves active and recent
  kernel execution states via multi-threaded workers, streaming live runtime
  logs and status transitions incrementally via Kaggle API endpoints directly
  into the local terminal.

### 2.12. Universal Post-Training Target Audit & Interactive Guidance

- **Benchmark Gap Audit**: Automatically tabulates achieved metrics against
  mathematical `sota_targets` upon reaching the maximum epoch ceiling.
- **Interactive Action Matrix**: Presents operators with immediate in-process
  options to extend training, launch cloud GPU escalation, fine-tune from the
  best checkpoint, or export ONNX matrices.

### 2.13. Native Multi-Container Ingestion Architecture

- **Pluggable Container Format Engines (`training/data/containers/`)**:
  Decoupled reader ecosystem providing zero-IPC streaming ingestion across all
  modernized storage formats: `WebDatasetReader` (`.tar`/`.data`), `MdsReader`
  (`.mds`), `LitDataReader` (`chunk*.bin`), and `ParquetReader` (`.parquet`).
- **Paired Restoration Multi-Modal WebDataset Sharding**: Native extraction of
  ground truth targets (`target.webp`), semantic segmentation masks
  (`mask.webp`), text captions, and full 10-bin human perceptual quality
  distributions directly from compressed tar archives without unpacking loose
  files to disk. Shards use the `.data` extension to bypass Kaggle
  auto-extraction heuristics.
- **MosaicML Streaming (MDS) Backward Compatibility [Deprecated]**: Legacy
  format superseded by WebDataset (`.data`) and LitData. All production
  manifolds have been physically transcoded to WebDataset `.data` archives. The
  suite provides backward-compatible fallback readback via `MdsReader` while all
  new runs standardize on WebDataset and LitData.
- **Lightning AI LitData Tensor Streaming**: High-throughput memory-mapped
  binary chunk reading for regression and parameter prediction (`upn_v2`),
  supporting variable-shape tensors and robust fallback error handling.
- **Universal Container Resolver Ecosystem**: Upgraded
  `resolve_container_reader` dynamically reads `canonical_format` and `format`
  fields from `dataset_info.yaml`, falling back to candidate directory
  heuristics (`shards/`, `mds/`, `litdata/`, `parquet/`) for transparent
  zero-configuration ingestion.

### 2.14. Autonomous YOLO Multi-Stage Curriculum Governor & SOTA Target Convergence

- **Curriculum Stage Progression**: Governed by `YOLOCurriculumGovernor`
  (`training/governance/yolo_governor.py`), YOLO models progress through a
  multi-stage spatial resolution ladder (`320px -> 480px -> 640px`) paired with
  gradual dataset fraction scaling (15-stage ladder starting from 15% on the
  lowest rung: `15% -> 35% -> 55% -> 75% -> 100%` at 320px;
  `50% -> 65% -> 80% -> 100%` at 480px and 640px). Every step advances on
  plateau or overfitting detection rather than a fixed epoch budget, epochs are
  monotonic across stages, and an open-ended SOTA convergence loop continues at
  the top rung until all SOTA targets are achieved with $\ge 30$ epochs.
- **Autonomous Checkpoint Handoff & PyTorch 2.6 Resilience**: Each stage trains
  with warm-start weight handoff (`best.pt` of stage $k$ becomes the
  initialization weights for stage $k+1$). When unpickling Ultralytics
  checkpoint objects under PyTorch 2.6+, an automatic fallback to
  `weights_only=False` prevents deserialization crashes. Cumulative epoch
  progress is anchored against physical `metrics.csv` records
  (`completed_prior_epochs = max(completed_prior_epochs, csv_epochs)`),
  guaranteeing seamless resumption from arbitrary historical epochs (e.g., epoch
  271).
- **Hardware-Aware Turing FP32 Overrides**: On NVIDIA GTX 16xx (Turing
  TU117/TU116) GPUs lacking Tensor Cores, automatic mixed precision (`AMP`)
  fails and produces degenerate NaN loss values or 0.0 mAP. The governor
  automatically detects this architecture and enforces full FP32 numerical
  safety (`amp=False`).
- **Sawtooth VRAM Sentinel Integration**: Continuously monitors GPU memory
  pressure during YOLO execution, dynamically adjusting batch allocations and
  preventing out-of-memory crashes on 4GB edge hardware.
- **Unified Telemetry Stream**: All metrics across all curriculum stages are
  streamed in real time to `checkpoints/yolov8n/metrics.csv` and broadcast over
  the sidecar WebSocket feed, enabling live GUI progress tracking.

### 2.15. SSOT Config-Governed GUI Training Controls & Run-State Lifecycle

- **Read-Only Parameter Locking**: To eliminate operational configuration drift,
  the training interface locks primary hyperparameters (`Training Epochs`,
  `Minibatch Size`, `Initial Learning Rate`, and `Spatial Ladder Stage` /
  `Timeframe Confluence Stage`) to read-only mode for all neural models. Values
  are strictly sourced from authoritative manifests (`unified_models_v2.yaml` /
  `presets.yaml`).
- **In-App Manifest Adjustments**: Parameter modifications are routed through
  the Config Editor Modal (`onOpenConfigEditor`), ensuring all changes undergo
  schema validation and syntax checks before being committed.
- **Dynamic Start/Stop Action Toggle**: The training launch button automatically
  transforms into `Stop Training` (`.btn-danger`) while a background training
  job is active. Operators can gracefully cancel running jobs
  (`POST /api/jobs/{job_id}/cancel`), releasing GPU memory and updating state
  cleanly.

### 2.16. SSOT Jupyter Notebook Generation & Cross-Workspace Staging

- **Consolidated Architecture**: Consolidates all training, inference, and
  standalone usage guide Jupyter notebook generation exclusively within
  `lemgendary-training-suite` (`training/notebooks/`,
  `training/services/notebook_service.py`). Completely eliminates fragmented or
  duplicated generation logic from external toolsets.
- **Polymorphic Builder Interfaces**: Provides backward-compatible and modern
  call signatures (`(pascal_name, model_key, output_path)` and
  `(model_key, export_dir)`) in `builders/kaggle.py` and `builders/colab.py`,
  generating 100% reproducible execution environments tailored for Kaggle GPU
  environments (T4) and Google Colab runtimes.
- **Multi-Vector Distribution & Staging**: Synthesized notebooks are atomically
  persisted and synchronized across four ecosystem locations:
  1. `LemGendaryModels/<model_key>/`: Canonical model architecture directory
     (both Kaggle and Colab training + usage notebooks).
  2. `LemGendaryDatasets/<manifold>/`: Matching compiled dataset manifold folder
     (training notebooks matching bound dataset).
  3. `kaggle_training/`: Workspace-level Kaggle execution staging directory.
  4. `colab_training/`: Workspace-level Colab execution staging directory.
- **Automated Pre-Flight Hook**: Step 0 of `TrainingService.train()`
  automatically invokes `notebook_service.generate_notebooks(model_key)` before
  local training or remote submission begins, ensuring on-disk notebooks are
  perpetually synchronized with active model configurations in
  `unified_models_v2.yaml`.
- **Universal Multi-Platform Execution Matrix (v16.9.240)**: Formalizes the
  execution matrix across model families (Vision, YOLO, Forex, LLM) and runtimes
  (Local, Kaggle Cloud, Google Colab). Enforces single-GPU affinity for
  lightweight regressors (`upn_v2`) to eliminate multi-GPU barrier stalls.
- **Fail-Fast Environment Preflight (v16.9.240)**: Introduces
  `EnvironmentPreflight` in `training/environment/preflight.py` verifying
  package dependencies, disk storage headroom thresholds, GPU accelerator
  readiness, and manifold existence before launching workloads.
- **Google Colab Auto-Resume & Disconnect Recovery (v16.9.240)**: Extends
  session deadline detection and checkpoint recovery in
  `training/cloud/session_deadline.py` and `training/checkpoint/recovery.py` to
  support Google Colab sessions, enabling atomic progress saves and background
  Google Drive synchronization prior to session termination.
- **Omni-Channel Control (CLI, API, GUI)**: Exposed via Typer CLI
  (`lemtrain notebooks generate`), FastAPI REST endpoints (`/api/notebooks/*`),
  and one-click action buttons in the Desktop GUI (`lemgendary-ai-studio-gui`).

### 2.17. Fleet 1-Epoch Diagnostics & Kaggle Models Checkpoint Publishing

- **Sequential Fleet Diagnostics (`tools/train_all.py` / `lemtrain test-all`)**:
  The suite provides a rapid 1-epoch smoke test sequence across the registered
  architectures. Available via CLI (`lemtrain test-all [--epochs 1]`), REST API
  (`POST /api/training/unit-test-all`), and GUI toolbar ("Run 1-Epoch
  Diagnostic"). The runner verifies data loading, forward pass execution,
  backward gradient computation, checkpoint generation, and GPU memory cleanup
  per architecture. Since v16.9.65 such a run stops after one epoch with the
  stop reason `budget_reached`. Before, the open-ended loop and a hidden
  20-epoch floor on resume kept it running.
- **Kaggle Models Direct Publishing (`lemtrain sync push`)**: Dedicated cloud
  publishing pipeline allowing operators to package trained weights,
  configuration manifests, and model cards, uploading them directly to Kaggle
  Models repositories via official APIs with zero intermediate file staging.
- **Fleet-Wide Models Hub Synchronization
  (`POST /api/training/kaggle/push-all`)**: Enterprise batch publishing pipeline
  executing via REST API (`POST /api/training/kaggle/push-all`), CLI
  (`lemtrain sync push --all [-v ...] [-n ...] [--dry-run]`), and desktop GUI
  toolbar ("Push All Models to Kaggle"). Iterates across all 22 registered
  architectures, running automated pre-flight isolation verification across
  PyTorch, ONNX FP32, and ONNX FP16 variations before streaming artifacts
  directly to Kaggle Models.

### 2.18. Zero-Warning Tensor Memory Isolation & Telemetry Stream Segregation (v16.9.25)

- **PyTorch Non-Writable Tensor Root Cause Remediation**: In
  `data/forex_dataset.py`, slicing into memory-mapped NumPy window arrays
  (`raw_sample = window[:, col_indices]`) yields non-contiguous, read-only
  memory views. In modern PyTorch 2.5+, passing non-writable NumPy arrays to
  `torch.from_numpy()` triggers an internal runtime `UserWarning` indicating
  undefined behavior if written to. Rather than suppressing the diagnostic with
  `warnings.filterwarnings` (strictly prohibited under LemGendary standards),
  the dataset layer introduces `_safe_from_numpy(arr)`:

  ```python
  def _safe_from_numpy(arr: np.ndarray) -> torch.Tensor:
      if not arr.flags.writeable:
          arr = arr.copy()
      return torch.from_numpy(arr)
  ```

  This creates an isolated, writable array buffer prior to tensor conversion,
  resolving PyTorch tensor instantiation at root cause with 0 runtime warnings
  and 0 tensor copying overhead during validation.
- **Telemetry Stream Segregation**: To prevent dense training iterations from
  degrading operator clarity, terminal output streams are segregated:
  1. High-frequency iteration steps stream as discrete, unconstrained percentage
     events.
  2. The Desktop GUI log feed (`LogPanel.tsx`, `TelemetryConsole.tsx`) filters
     intermediate batch updates to avoid terminal buffer churn, rendering
     discrete milestone notices (epoch start, validation completions, SOTA
     alerts, checkpoints).
  3. Visual progress is displayed via the dedicated `@radix-ui/react-progress`
     tracker component, maintaining peak visual ergonomics and zero stream
     interference.

### 2.19. Forex Parquet Locality & Telemetry Progress Sync (v16.9.26)

- **Parquet Row-Group Locality Bottleneck & `RowGroupAwareSampler`**: Parquet is
  a columnar format organized into discrete row groups (typically ~5,000 rows
  each). Accessing row $N$ within a compressed row group requires decompressing
  the entire group. Under standard PyTorch `shuffle=True`, row indices are
  selected uniformly at random across all 700+ row groups across multiple years.
  This causes an catastrophic ~98% cache miss rate against in-memory LRU
  buffers, inflating batch iteration times to ~55 seconds per batch. The engine
  resolves this by integrating `RowGroupAwareSampler` directly in
  `training/core_loop.py` for all Forex datasets:
  1. Buckets sample indices by parent row group locality keys
     `('parquet', year, row_group_id)`.
  2. Shuffles at the row group level across epochs via
     `sampler.set_epoch(epoch)`.
  3. Yields indices within each row group contiguously, driving LRU cache hit
     rates from 2% to 99% and accelerating batch throughput to sub-second speeds
     (<0.5s/batch).

- **Curriculum Initial Fraction Ingestion**: In multi-year financial time-series
  datasets containing millions of multi-timeframe samples, initial training
  passes are governed by curriculum optimization parameters in
  `unified_models_v2.yaml` (`initial_fraction: 0.15`). `training/core_loop.py`
  pre-initializes the `SmartTrainingGovernor` before dataset construction,
  propagating `sample_fraction = governor.curriculum.current_fraction` into
  `ForexDataset(..., sample_fraction=sample_fraction)`. This bounds initial
  epoch size to ~16,379 batches instead of loading all 109,196 batches at once.

- **Standardized Batch Telemetry & Live Heartbeat**: Intra-epoch iteration
  logging in `training/training/epoch.py` is upgraded to emit standard telemetry
  lines containing:
  - Exact batch index and total count: `[BATCH 20/16379]`
  - Explicit fractional percentage: `(0.12%)`
  - Instantaneous loss and running average loss:
    `Loss: 0.3191 | AvgLoss: 0.6325`
  - Current learning rate: `LR: 0.001000`
  - Measured iteration rate: `5.42 it/s`
  - Dynamic estimated time of arrival: `ETA 50m24s`
  - Warmup logging (batches 1, 2, 5, 10) and an 8-second heartbeat timer prevent
    console and UI silence during intensive computation.

- **GUI Telemetry Progress Parser & Radix UI Progress Tracker**: The Desktop
  GUI's `progressParser.ts` natively parses `[BATCH <current>/<total>]`,
  computes exact progress percentages, and updates
  `TelemetryProgressTracker.tsx`. For fractional percentages $<1\%$, the tracker
  renders two decimal places (`0.02%`) rather than truncating to 0%.
  Indeterminate states trigger a smooth animated gradient sweep across the track
  instead of rendering static 80% filled bars.

### 2.20. Validation Batch Telemetry & Live Telemetry Progress Synchronization (v16.9.28)

- **Validation Loop Real-Time Batch Telemetry
  (`training/training/validation.py`)**: Evaluation passes under large
  validation splits (e.g. multi-thousand batch financial datasets or large image
  sets) previously operated without per-batch log emissions, causing the console
  and GUI to appear silent between 15-minute intra-epoch checkpoint intervals.
  The engine modernizes `validate_one_epoch` to log telemetry matching the
  training loop cadence:
  - Initial warmup batches (1, 2, 5, 10).
  - Periodic batches (`step_count % log_interval == 0` or final batch).
  - 8-second heartbeat timer during batch iteration.

  Each record is one log line (wrapped here at the `|` separators):

  ```text
  [VAL BATCH 125/2500] (5.00%) ValLoss: 0.2104 | AvgValLoss: 0.2215
  | 1.05 it/s | ETA 37m42s | 119.0s
  ```

- **GUI Telemetry Validation Parser & Emerald Progress Tracker
  (`progressParser.ts`, `TelemetryProgressTracker.tsx`, `client.ts`)**:
  - `client.ts` (`isProgressLine`): Recognizes `[VAL BATCH ...]` alongside
    `[BATCH ...]` to roll up consecutive ticks in-place without terminal history
    bloat.
  - `progressParser.ts`: Parses `[VAL BATCH <current>/<total>]`, sets
    `operation = "VALIDATION"`, sets `target = "Val Batch <current>/<total>"`,
    and maps to source `"training"`.
  - `TelemetryProgressTracker.tsx`: Dynamically renders an emerald green accent
    (`#00ff88`) and gradient for the `VALIDATION` operation, giving immediate
    high-contrast visual confirmation of the evaluation phase.

### 2.21. PyTorch & Transformers v5 Stack Integration

- **Pinned Stack**: the central
  `lemgendary-env-manager/requirements/requirements-training.txt` pins
  `torch==2.15.0`, `torchvision==0.29.2`, `torchaudio==2.11.1`,
  `numpy==2.5.4`, `transformers==5.22.1` and `huggingface-hub>=1.0.0`;
  `bitsandbytes==0.50.2` is pinned only off macOS and stays optional (Section
  2.39). The requirements files pin no wheel index.
- **Driver-Aware Wheel Index**: the LemGendary Environment Manager picks the
  PyTorch index from its hardware probe (`select_cuda_torch_index()` in
  `env_manager/probe/models.py`): `cu134` for NVIDIA driver 610 or newer,
  `cu126` for 560, `cu121` for 535 and `cu118` for older drivers, `cu126`
  when the driver version is unknown, and ROCm, PyPI (Apple MPS) or CPU
  wheels on other hosts. The training suite does not select an index itself.
- **Transformers v5**: the foundation and LLM paths use the Transformers v5
  API with direct safetensors loading and the Rust tokenizers.
- **Hardware Verification (earlier stack)**: an NVIDIA GeForce GTX 1650
  (Turing, Driver 610.74) passed 9 execution gates with the earlier
  `torch 2.14.1+cu126` wheels: FP32 matmul, FP16 autocast and Conv2D
  forward/backward on CUDA; Turing detection skips BF16 and keeps the
  FP16/FP32 paths; `torch.compile` eager fallback on Windows; ONNX Dynamo
  export via `onnxscript` and `onnxruntime` (max diff 1.78e-07); an offline
  Transformers v5 smoke test (tokenizer, BERT forward pass, GPT-2
  generation, safetensors serialization) on GPU; and Torchvision CUDA NMS
  and bilinear interpolation.
- **Current Stack Not Re-Verified**: for driver 610.74 the probe now selects
  `cu134` with `torch==2.15.0`; the gates have not been re-run on that stack.

### 2.22. Turing Non-Tensor-Core Hardware cuDNN Bug Remediation

NVIDIA GeForce GTX 16xx series GPUs (TU116 / TU117 Turing architectures without
Tensor Cores, such as GTX 1650, GTX 1660, and GTX 1630) exhibit a
hardware/driver accumulator overflow bug in cuDNN when evaluating spatial 2D
convolutions under `torch.float16` autocast with batched tensors
($\text{batch\_size} \ge 2$, e.g. at $512\text{px}$). While single-sample
training passes ($\text{batch\_size} = 1$) compute cleanly, validation batches
produce immediate `NaN` values, cascading into $\text{ValLoss} = \text{NaN}$.

The hardware policy engine (`training/hardware/policy.py`) automatically detects
Turing non-Tensor-Core GPU architectures and forces full Float32 precision
(`amp_enabled = False`), permanently eliminating numerical corruption while
preserving full evaluation fidelity.

### 2.23. Multi-Task SOTA Metric Ingestion & Perceptual Telemetry Synchronization

- **Perceptual LPIPS FP32 Guard (`training/training/validation.py`)**: In
  `training/training/validation.py`, evaluating TorchMetrics VGG feature
  extractors under mixed precision / autocast on edge Turing hardware threw
  runtime exceptions inside try/except blocks. Because errors were swallowed,
  `lpips_count` remained 0, causing `0.0000` to be written to `metrics.csv`. The
  evaluation pass now enforces explicit Float32 tensors (`p_scaled.float()`,
  `t_scaled.float()`) evaluated outside half-precision autocast blocks with
  detailed diagnostics logging.
- **Dynamic Frechet Inception Distance (FID) Feature Accumulation
  (`training/training/validation.py`)**: Integrated
  `torchmetrics.image.fid.FrechetInceptionDistance(feature=2048)` into the
  validation pass for all 11 restoration and super-resolution architectures
  defining `fid` in `sota_targets` (`mirnet_lowlight`, `mirnet_exposure`,
  `film_restorer`, `codeformer`, `ffanet_indoor`, `ffanet_outdoor`,
  `mprnet_deraining`, `nafnet_debluring`, `nafnet_denoising`,
  `professional_multitask_restoration`, `ultrazoom`). Real and reconstructed
  images are fed in chunks of at most two samples, and the final FID is written
  to `results["fid"]` at the validation epoch boundary. The legacy 64-feature
  layer is no longer used (Section 2.28).
- **Fleet-Wide SOTA Metric Parity Across All 23 Architectures**: Validation
  passes now automatically evaluate and record the corresponding SOTA targets
  for all model paradigms:
  - **Vision Restoration**: PSNR, SSIM, LPIPS, and FID.
  - **Aesthetic Quality (NIMA)**: PLCC, SRCC, and Rank Margin.
  - **Forex Time-Series**: Direction Accuracy, Win Rate, Profit Factor, Sharpe
    Ratio, Sortino Ratio, Max Drawdown, TP MAE, SL MAE, and Direction Entropy.
  - **Semantic Segmentation (ParseNet)**: Mean Intersection over Union (mIoU).
  - **Object & Face Detection (RetinaFace, YOLOv8n)**: mAP50, mAP50-95, and mAP
    difficulty scores.
  - **Classification (NSFW, Authenticity)**: Categorical Accuracy.
  - **Parameter Prediction (UPN v2)**: Mean Absolute Error (MAE).
- **Unified Telemetry Logging & Epoch Summaries
  (`training/training/engine.py`)**: Integrated LPIPS, FID, and PLCC metrics
  into canonical epoch completion summaries in `training/training/engine.py`,
  guaranteeing synchronized reporting across terminal logs, `metrics.csv`, and
  the Desktop GUI.

### 2.24. Kaggle Models Hub Metadata Sync & Whitepaper Citations (v16.9.46)

- **Automated Ecosystem Architecture Whitepaper Linking**: The cloud publishing
  layer (`training/cloud/metadata_generator.py`) programmatically resolves each
  model's authoritative technical whitepaper URL from the ecosystem
  documentation hub
  (`https://lemgenda.github.io/ai-training-whitepapers/papers/{doc}.html`) via
  `lemgendary-docs/canonical_capabilities.yaml` and `manifest/documents.json`.
  Whitepaper links are embedded directly into `provenance_sources` and formatted
  under a dedicated `### Citations & Technical Documentation` markdown block in
  Kaggle Models Hub instance metadata (`model-metadata.json`).
- **Standardized Multi-Format Variation File Descriptions**: Kaggle model
  instances stage four standardized runtime variations (`PyTorch Default`,
  `PyTorch FP32`, `ONNX FP16`, and `ONNX FP32`). The metadata generator
  synthesizes comprehensive, machine-readable file descriptions for every staged
  variation artifact:
  - `PyTorch Default`: Canonical checkpoints (`best.pth`, `latest.pth`),
    performance logs (`metrics.csv`), and ecosystem documentation (`README.md`).
  - `PyTorch (Float32)`: Standalone full-precision TorchScript / tracing weights
    file (`{model_key}.pt`) with input shape and tensor specification.
  - `ONNX (Float16)`: Half-precision graph (`{model_key}_fp16.onnx`) optimized
    for GPU execution and TensorRT conversion.
  - `ONNX (Float32)`: Full-precision graph (`{model_key}.onnx`) and external
    tensor payload (`{model_key}.onnx.data`) for CPU, OpenVINO, DirectML, and
    WebGPU deployment.
- **Bi-Directional Documentation & Metadata Command Parity**: Both the automated
  model publishing pipeline (`Push Model`) and the standalone documentation
  generator (`Docs & Meta` / `POST /api/models/{model_key}/generate_docs`)
  invoke the unified `KaggleMetadataService.build()` pipeline. Staging local
  documentation concurrently regenerates and aligns Kaggle metadata schemas,
  ensuring total parity between local repositories, GitHub Pages whitepapers,
  and remote Kaggle Models Hub registries.
- **Kaggle API Schema String Provenance & Token Alignment**: Kaggle's REST API
  (`kagglesdk.models.types.model_api_service`) enforces strict string typing on
  `provenance_sources`, throwing a runtime `TypeError` when passed list
  payloads. The generator formats provenance sources into comma-separated
  strings matching the schema. In addition, the authentication layer
  (`training/cloud/credentials.py`) binds active Personal Access Tokens
  (`KGAT_...`) from `~/.kaggle/access_token` directly to `KAGGLE_API_TOKEN` in
  the environment, guaranteeing clean automated publication of the full Model
  Card (Title, Subtitle, Description, Citations, and Provenance).

### 2.25. Monotonic Ratchet (Pair Rule) & `RatchetViolation` Guard (v16.9.67)

The governor moves through curriculum rungs $(r, f)$, where $r$ is the spatial
resolution and $f$ the data fraction. The owner ruling for the ROBOTS.md
Monotonic Ratchet Invariant is the pair rule. A transition from $(r_t, f_t)$ to
$(r_{t+1}, f_{t+1})$ is allowed only if:

$$
r_{t+1} \ge r_t \quad \land \quad \left(r_{t+1} = r_t \Rightarrow f_{t+1} \ge
f_t\right)
$$

- **Resolution never decreases**: no code path lowers `current_res` during
  training.
- **Fraction never decreases within one resolution step**: expansions use
  `expand_fraction`, $f_{t+1} = \max(f_t, \min(1, f_t + \Delta f))$ with
  $\Delta f = 0.20$. Values within 1% of full data snap to 1.0.
- **Fraction may reset when the resolution steps up**: after a regular spatial
  jump or a forced SOTA jump the fraction restarts at the configured initial
  fraction (`rung_entry_fraction`, default 0.15; Section 2.38).
- **Enforced guard**: the torch-free module `training/ratchet.py` defines
  `check_transition`. Every governor transition (data propulsion, spatial jump,
  SOTA forced jump, loop-breaker breakout, VRAM veto) goes through
  `SmartTrainingGovernor._commit_rung`, which raises `RatchetViolation` (a
  `ValueError`) on a backward step instead of applying it.
- **Regression handling**: on regression the governor holds the rung and cools
  the learning rate (Section 2.4). It never recoils fraction or resolution.
- **Resume**: `load_state` restores the saved fraction as-is. `get_state()` and
  the 4-pillar check share the keys `input_size` and `sample_fraction`.
- **Tests**: `tests/unit/test_ratchet.py` (15 torch-free tests) checks that a
  simulated run obeys the pair rule, that backward steps are rejected, that
  governor transitions go through `_commit_rung`, and that completion fails
  below the top rung or with missing keys.

### 2.26. Bounded Epoch Budget & Honoured Early Stop (v16.9.65)

After every epoch the engine (`training/training/engine.py`) asks
`EpochBudgetPolicy` (`training/epoch_budget.py`) whether to continue, extend or
stop. With the configured budget $E$, the extension step $e$
(`training_budget.extension_epochs`, default 10) and the extension ceiling
$E_{\max}$ (`training_budget.max_extension_epochs`, default 0), the number of
trained epochs is bounded:

$$
E_{\text{trained}} \le E + E_{\max}
$$

The policy decides in this order:

1. `converged`: the 4-pillar completion invariant is met, so training stops.
2. `early_stop`: the governor signalled early stop from `audit_epoch`, so
   training stops.
3. The epoch is below the budget, so training continues.
4. `budget_reached`: extensions are disabled (`max_extension_epochs: 0`, the
   shipped default), so training stops.
5. `extension_limit`: the extension ceiling is used up, so training stops.
6. `budget_reached`: the governor does not report improvement, so training
   stops.
7. Otherwise the budget grows by $\min(e, E_{\max} - \text{used})$ epochs.

Every stop and every extension is printed and logged with its reason, and
`TrainingSummary.stop_reason` records it. Resumed runs honour the configured
budget, because the hidden 20-epoch floor on resume was removed. Pillar 4 needs
20 epochs, so a short diagnostic run always ends with `budget_reached`, never
with `converged`. The per-model `optimization.extension_epochs` key is no longer
read by the engine. The YOLO curriculum governor (Section 2.14) is unchanged.
`tests/unit/test_epoch_budget.py` holds 15 torch-free tests.

### 2.27. Pareto Model Soup Service (v16.9.66)

`blend_model_soup()` in `training/model_soup.py` (torch-free) is the one service
behind `lemtrain soup` and `POST /api/models/{model_key}/soup`
(`training/server/routes/soup.py`).

- **Hub resolution**: the models hub comes from `config.yaml`
  `paths.checkpoints_root` (default `../LemGendaryModels`, the sibling repo;
  absolute values are refused). The service resolves
  `<hub>/<model>/checkpoints/vault_*.pth` and passes the list of files to
  `create_pareto_model_soup`.
- **Donors and weights**: by default every `vault_*.pth` is blended, sorted by
  name. Optional donors (`psnr`, `lpips`, ...) select specific vaults (CLI
  `--donors`, API JSON body `{donors, weights}`; an empty body still works).
  Weights must match the donor count and be non-negative. Fewer than two donors
  are rejected.
- **Blending**: `create_pareto_model_soup` (`training/export/soup.py`) forms a
  weighted linear average of the floating-point tensors of $K \ge 2$ donors with
  weights $w_k$; other tensors are copied from the first donor. The result is
  written to `best_soup.pth` next to the vaults unless another output is given.

$$
\theta_{\text{soup}} = \sum_{k=1}^{K} \frac{w_k}{\sum_{j=1}^{K} w_j} \, \theta_k
$$

- **Errors**: a missing folder or vault file returns HTTP 404 (CLI exit code 1)
  with a list of what is missing. Fewer than two donors or invalid input return
  HTTP 422. The response keeps `model_key`, `success` and `soup_checkpoint` and
  adds `donors` and `weights`.
- **Limits**: BatchNorm statistics are not re-estimated after blending.
  Metadata, including `governor_state`, is copied from the first donor, and
  `soup_weights` stores the weights as given. The blend is not evaluated
  automatically, so any claim that it beats its donors must come from a measured
  evaluation.
- **Vault Consistency Auditing & Automated Garbage Collection (v16.9.159)**:
  `validate_vault_consistency` in `training/checkpoint/vault.py` provides
  preflight
  and runtime validation of the checkpoint vault. It audits file integrity,
  verifies
  that checkpoints deserialize with non-empty model weights, validates
  historical
  metric milestones against `sota_targets`, and flags corrupted or truncated
  files.
  Complementary garbage collection (`prune_vault_checkpoints`) purges transient
  `.tmp` save remnants and cleans obsolete intra-epoch `progress.pth`
  checkpoints
  once `latest.pth` reaches an equal or newer epoch.
- **SWA ingredient**: since v16.9.107 a run with SWA enabled (Section 2.32)
  writes `checkpoints/vault_swa.pth`. The default glob picks it up, or name it
  with `--donors psnr swa`, so SWA plus soup blending (the ROBOTS.md Pareto
  Model Soup standard) works. SWA is off by default.
- **Tests**: `tests/unit/test_model_soup_service.py` (20 torch-free tests) and
  two CLI runner tests.

### 2.28. Publication-Grade FID & Unverified Historical FID Rows (v16.9.67)

`validate_one_epoch` (`training/training/validation.py`) computes FID with
`torchmetrics` `FrechetInceptionDistance(feature=2048)`, the 2048-dimensional
final pooling layer of Inception-v3, for every model with `fid` in
`sota_targets`. With real-image statistics $(\mu_r, \Sigma_r)$ and
reconstruction statistics $(\mu_g, \Sigma_g)$:

$$
\text{FID} = \lVert \mu_r - \mu_g \rVert_2^2 + \operatorname{Tr}\left(\Sigma_r +
\Sigma_g - 2 \left(\Sigma_r \Sigma_g\right)^{1/2}\right)
$$

Real and reconstructed `uint8` images are fed in micro-chunks of at most two
samples, so the transient Inception memory scales with the chunk, not with the
validation batch:

$$
\text{Mem}_{\text{peak}} = \mathcal{O}(b_{\text{chunk}} \cdot H \cdot W \cdot
C), \quad b_{\text{chunk}} \le 2
$$

- **Removed tool**: before v16.9.67, `tools/recalibrate_fid.py` rewrote
  `metrics.csv` FID values with formulas (for example `fid * 45 + lpips * 26`,
  and a fixed `2.78` for epoch 2) and recomputed `Quality_Score`. That broke the
  Chart & Metrics Governance and Publication-Grade FID rules, and the tool was
  removed.
- **Unverified FID history**: the rewritten rows of four models are not measured
  values: `codeformer`, `ffanet_indoor`, `mprnet_deraining` and
  `mirnet_lowlight`. Their historical FID values are **unverified** wherever
  they appear (model papers, `metrics.csv`, training charts). This paper cites
  no FID value for these models and publishes no replacement numbers.
- **Open item**: the checkpoints must be re-evaluated with real Inception FID
  (`feature=2048`, chunks of at most two) or the rows excluded from charts.
  Since v16.9.107 the FID re-evaluation tool (Section 2.33) measures a
  checkpoint and records the rows as `unverified`; the measurements need a GPU
  and have not been run. The formula values are still in `metrics.csv`.

### 2.29. Sidecar Security Model & OpenAPI Contract (v16.9.64, v16.9.68)

- **Origin guard** (`training/server/security.py`): `origin_guard_middleware`
  refuses with HTTP 403 any request whose `Origin` is not an AI Studio GUI
  origin (`tauri://localhost`, `http://tauri.localhost`,
  `https://tauri.localhost`, `http://localhost:1420`, `http://127.0.0.1:1420`).
  Browser requests using `POST`, `PUT`, `PATCH` or `DELETE` must send
  `X-LemGendary-Client: ai-studio-gui`; the custom header forces a CORS
  preflight. WebSocket handshakes from foreign origins are refused. Requests
  without `Origin` (CLI, scripts, tests) are unaffected.
- **Closed CORS**: `install_security()` replaces `allow_origins=["*"]` with
  credentials by the allow-list above, explicit methods, explicit headers
  (`Content-Type`, `Authorization`, `X-LemTrain-Token`, `X-LemGendary-Client`)
  and `allow_credentials=False`. The optional token check keeps working behind
  the guard, and `lemtrain server start` binds `127.0.0.1` by default.
- **Secret files**: `.GOOGLE_DRIVE_JSON`, `.secrets.yaml`, `.mt5_credentials`
  and `.kaggle/` are git-ignored.
- **OpenAPI contract**: `tools/export_openapi.py` builds the app with
  `create_app` and writes `openapi.json` deterministically. The file lists all
  41 HTTP operations (40 paths; `/api/health` has GET and HEAD). `--check` exits
  1 on drift, and `tests/unit/test_openapi_contract.py` fails when the file
  differs from the live app. The two WebSocket routes are not part of OpenAPI.

### 2.30. Ecosystem Facts & GUI Training Verdict (v16.9.93, v16.9.94)

- **Ecosystem file**: `training/ecosystem.py` reads
  `lemgendary-env-manager/ecosystem/ecosystem.json`
  (`LEMGENDARY_ECOSYSTEM_FILE`, else the file under the workspace root;
  `LEMGENDARY_WORKSPACE_ROOT` overrides the root). Ports, the bind host, the
  Kaggle owner and the documentation URL come from it; a missing or malformed
  file raises `EcosystemFileError` naming the expected path. Model `kaggle_ref`
  and `kaggle_dataset_urls` are derived
  from `datasets` and the owner; an explicit value on a model is a per-model
  override.
- **Training verdict**: `GET /api/gui/models/with-stats` returns
  `ModelWithStats` entries (`training/server/routes/gui_schemas.py`).
  `training_status` (`fully_trained`, `partially_trained`, `weights_ready`,
  `initializing` or `unknown`) and `is_fully_trained` are required on every
  entry. `training_verdict()` is the only place that turns the 4 pillars (20
  epochs, top ladder rung, full data at that rung, all SOTA targets) into both
  fields. The data fraction counts only for the resolution step it was trained
  at (pair rule). A model whose stats cannot be computed is listed with
  `training_status: "unknown"`, `is_fully_trained: false` and the reason in
  `stats_error`, instead of failing the whole list.

### 2.31. Manifold Task from `dataset_info.yaml` (v16.9.100, v16.9.101)

`training/data/task_resolution.py` resolves a manifold's task without guessing
from folder names:

1. `task_type` in the manifold's `dataset_info.yaml`, the plain task id the
   LemGendary Dataset Compiler Suite writes (for example `pose`).
2. A legacy manifold without `task_type` is resolved from its layout (forex
   markers, `masks/`, `labels/`, `targets/`) through the datasets
   `task_taxonomy.json` (`LEMGENDARY_TASK_TAXONOMY_FILE`, else
   `<workspace_root>/lemgendary-datasets/task_taxonomy.json`).
3. An images-only legacy manifold falls back to `restoration` and logs a
   warning naming the `dataset_info.yaml` to fix.

`DATASETS_TO_INTERNAL_TASK` is the one table that maps datasets task ids to
internal names (`pose` to `face_detection`, `super-resolution` to
`restoration`, `authenticity` to `quality`, `ai_helper` to
`text_instruction`; the rest unchanged; `diffusion` and `vision` have no
equivalent). A missing or malformed taxonomy, or a task with no equivalent,
raises `TaskResolutionError` naming the file to fix.

### 2.32. Stochastic Weight Averaging (v16.9.107)

`training/training/swa.py` adds optional SWA on `torch.optim.swa_utils`. It is
configured in the `swa` section of `config.yaml` (validated by
`training/swa_config.py`) and is **off by default**:

- `enabled` (default `false`); `start_epoch` (first averaged epoch, overrides
  `start_fraction`) or `start_fraction` (default `0.75`, the last quarter of
  the epoch budget).
- `swa_lr`: when set, `SWALR` takes over the learning rate in the SWA phase
  and anneals over `anneal_epochs` (default 5) with `anneal_strategy` (`cos`
  or `linear`); the main scheduler is no longer stepped. `null` keeps the main
  schedule (averaging only).
- `update_every` (default 1): average every N epochs of the phase.
- `eval_every` (default 0): refresh BatchNorm, validate the averaged model and
  write `vault_swa.pth` every N updates; `0` does this once, when training
  ends. `bn_update_batches` caps the BatchNorm refresh (`null` uses the whole
  train loader).

With $n$ averaged epochs, epoch $t$ updates the running mean as

$$
\theta_{\text{SWA}} \leftarrow \frac{n \, \theta_{\text{SWA}} + \theta_t}{n + 1}
$$

- **Engine seam**: one `SwaPhase` component. The engine calls it after the
  governor audit of each epoch and once after the loop. `AveragedModel` is
  created at the first SWA epoch. `update_bn` re-estimates BatchNorm
  statistics before the averaged model is validated.
- **Ratchet safety**: SWA metrics go to the log and `swa_metrics` only, never to
  the SOTA tracker or the governor, so curriculum rungs still change only
  through `_commit_rung` (Monotonic Ratchet). A disabled run is unchanged.
- **Soup ingredient**: the averaged weights after the BatchNorm refresh are
  saved as `checkpoints/vault_swa.pth` (Section 2.27). They are not promoted to
  `best.pth`.
- **Resume**: the average, `n_averaged` and the `SWALR` state are kept in the
  `checkpoints/swa_state.pth` sidecar and restored when it matches the resumed
  epoch; otherwise averaging restarts with a warning. Cloud sync does not carry
  the sidecar yet.
- **Not implemented**: Mini-SWA (the `trigger_mini_swa` flag is still unread)
  and Metric-Specific SWA (MS-SWA).
- **Tests**: `tests/unit/test_swa.py` (18 CPU tests).

### 2.33. FID Re-evaluation Tool & Provenance Ledger (v16.9.107)

`python -m training.fid_reeval` (package `training/fid_reeval/`) re-measures
FID for the four models with unverified FID history (Section 2.28):

```bash
# Mark the formula-rewritten metrics.csv rows (no GPU, safe to repeat)
python -m training.fid_reeval mark-unverified --all

# Check all inputs on CPU, then measure (default checkpoint: best.pth)
python -m training.fid_reeval measure --model codeformer --dry-run
python -m training.fid_reeval measure --model codeformer --device cuda

# Summarise the ledgers
python -m training.fid_reeval status --all
```

- **Measurement**: `measure` uses the validation FID module
  (`FrechetInceptionDistance(feature=2048)`, chunks of at most two) on the
  model's validation split. It checks that the feature size is 2048 and that
  no chunk exceeds two, refuses a FID computed from part of the data, and loads
  the checkpoint strictly (`--non-strict` is explicit and noted in the row).
  Options: `--checkpoint`, `--datasets-root`, `--models-root`,
  `--env local|kaggle|colab`, `--device`, `--batch-size`, `--num-workers`,
  `--note`, `--dry-run`.
- **Provenance ledger**: results are appended to
  `LemGendaryModels/<model>/fid_provenance.csv` (UTC time, model, status
  `unverified` or `reevaluated`, source, epoch, value, image count, feature
  size, maximum chunk, checkpoint and its SHA-256, datasets root, device,
  note). Rows are only appended; a file with another header is refused.
- **What it never writes**: `metrics.csv` (its 28-column schema stays),
  checkpoints, `best.pth`, the quality score and the ratchet or rung state. A
  re-measured FID is evidence only.
- **Exit codes**: 0 success, 2 bad input or ledger, 3 FID invariant failure or
  missing FID backend.
- **Tests**: `tests/unit/test_fid_reeval.py` (23 CPU tests with a fake FID
  backend). The real measurements need a GPU and the validation data.

### 2.34. Version Single Source, Lint & Review Fixes (v16.9.122)

- **One version**: `[project] version` in `pyproject.toml` is the only place
  the suite version is written. `training/version.py` reads it (the installed
  distribution metadata is only a fallback), and the CLI, the sidecar app, the
  `GET /api/health` route, the notebook headers and the generated
  `openapi.json` report it. `config.yaml` has no `version` key.
- **Static checks**: pyright reports 0 errors (v16.9.120). Pylint with the
  repository `.pylintrc`, which has no `disable=` entries, reports 0 findings,
  design checks included (v16.9.121); seven inline `too-many-arguments`
  directives stay on CLI commands (one parameter per option) and model
  constructors. Large functions are split into helpers and wide classes group
  their state into dataclasses: `TrainingContext`
  (`training/training/context.py`) holds the `models`, `data`, `hardware`,
  `governance`, `run` and `state` groups instead of flat fields. Serialized
  formats and model `state_dict` keys are unchanged.
- **Review fixes (L10)**: the governor reads `plateau_patience` from
  `governor.manifold` (D-07, same value 6). `GET /api/gui/models/with-stats`
  reports measured values only: `best_metric` is `null` when nothing was
  measured, and `parameters_m` comes from `unified_models_v2.yaml` (`null` when
  the registry has no count) (D-08). A validation pass whose FID feature sets
  are unbalanced is marked `fid_incomplete` and reports no FID (D-13). The 600
  to 555 quality anchor on resume is `governor.quality_anchor_recalibration` in
  `config.yaml` (D-15), and the instruction dataset lookup uses
  `paths.datasets_root` (D-16). The unused `training/prefetch_worker.py` is
  deleted (D-12), and the `lemtrain` script targets
  `training.cli.lemtrain:app` (D-06). A test pins FID to 2048 features and
  chunks of at most two.
- **Remediation status**: `REVIEW_REPORT.md` of the LemGendary Model Training
  Suite lists the status of every review finding as of v16.9.123. Owner
  decisions, such as the optional API token and the unread resolution caps,
  keep today's behaviour. Later fixes (v16.9.140 to v16.9.157) are recorded in
  the suite's README changelog and in Sections 2.36 to 2.39.

---

### 2.35. Causal Language Model Instruction Tuning & Dynamic VRAM Probing

- **Dynamic Instruction Tuning Runtime (`GenericCausalLLM`)**: Causal decoder
  models (e.g. `ai_helper_lemgend`, based on `Qwen2.5-Coder-1.5B-Instruct`)
  execute instruction tuning via native `train_step(batch)` and
  `eval_step(batch)` methods that accept collated dictionary structures
  (`input_ids`, `attention_mask`, `labels`).
- **Dynamic VRAM Safety Probing & Gradient Accumulation Decoupling**: Unlike
  vision models that scale resolution ladders, LLM execution is bounded by
  sequence length (context window) and KV-cache activation overhead. When
  `batch_size` is `auto`, `audit_hardware_vram` computes the micro-batch size
  from real-time free GPU memory (70% of free VRAM at about 0.45 GB per
  2048-token sample, rounded down to a power of two, at most 32); a configured
  `batch_size` is used as is (`ai_helper_lemgend`: 2). `SmartTrainingGovernor`
  scales gradient accumulation steps
  ($K = \max(1, \operatorname{round}(B_{\text{eff}} / B_{\text{phys}}))$) to
  preserve the target effective batch size ($B_{\text{eff}} = 24$) on consumer
  GPUs (e.g. GTX 1650 4GB).
- **Universal LLM Milestone Vault Persistence & Held-Out Test Evaluation**:
  `CheckpointLifecycleManager` tracks LLM-specific SOTA target metrics
  (`eval_loss`, `perplexity`, `token_accuracy`) and persists isolated
  milestone checkpoints (`vault_eval_loss.pth`, `vault_perplexity.pth`,
  `vault_token_accuracy.pth`). Upon training completion, the engine executes
  an automated post-training evaluation pass on `ctx.data.test_loader`
  (`data/ai_helper_test.jsonl`), reporting hold-out generalization metrics
  under `test_*` into `TrainingSummary`. These checkpoints feed directly into
  the Pareto Model Soup (`create_pareto_model_soup`, Section 2.27) for linear
  adapter weight blending.

### 2.36. Container Targets, Resume & Platform Fixes (v16.9.140 to v16.9.147)

Releases v16.9.140 to v16.9.147 fix how samples become training targets, how
the governor learning rate meets the scheduler, and how a run resumes on every
platform (audit plan Sections 3.1 to 3.4).

- **Container Targets for Both Shard Layouts**: `data/container_targets.py`
  holds one target builder per task, mixed into `MultiTaskDataset` as
  `ContainerTargetsMixin` for WebDataset, Parquet, MDS and LitData samples.
  Both shard layouts decode: labels in the `.json` sidecar (published
  manifolds) and `.txt` label sidecars with lossless `.mask.webp` masks
  (current compiler output). `data/sample_labels.py` parses labels for
  directory and container samples alike. A task without a builder raises
  `RuntimeError`, and a segmentation sample without a mask raises instead of
  training on zeros.
- **Face Targets**: a RetinaFace target has 15 values, `[conf, cx, cy, w, h]`
  and 10 landmark coordinates. A label without landmarks sets them to
  `LANDMARK_ABSENT` (-1), and the face loss leaves those coordinates out of
  the landmark term, so a box-only label trains the box and the confidence.
- **No Identity Pairs**: an unpaired restoration sample gets a synthesised
  degradation as its input (film damage for `film_restorer`), never a copy of
  its target. The UltraZoom input is the aligned target crop downscaled by 2
  with antialiased bicubic resampling. UPN v2 samples get a synthetic
  degradation with random parameters, as in directory mode.
- **Prompt Masking**: chat-template encoding of instruction data sets every
  prompt token (all turns before the final assistant reply) to `IGNORE_INDEX`
  (-100) in the labels, so only the reply is supervised (Section 7.4).
- **LPIPS Term**: `build_criterion` turns on the LPIPS perceptual term for
  models whose registry `loss_fn` is `l1_lpips` (`film_restorer`,
  `ffanet_indoor`, `ffanet_outdoor`); before, the term was always 0.
- **Governor LR over the Scheduler**: `training/training/lr_scaling.py`
  applies a governor multiplier as the ratio between the new multiplier
  $m_{\text{new}}$ and the multiplier applied before, $m_{\text{applied}}$, to
  each group rate $\eta_g$ and to the scheduler base rate
  $\eta_g^{\text{base}}$, so cosine decay and governor cooling compose. The
  applied multiplier is stored in the param group and survives a resume;
  `head_lr_multiplier` applies to groups tagged `group: head` (Section 2.38).

$$
\eta_g \leftarrow \eta_g \cdot \frac{m_{\text{new}}}{m_{\text{applied}}},
\qquad
\eta_g^{\text{base}} \leftarrow \eta_g^{\text{base}} \cdot
\frac{m_{\text{new}}}{m_{\text{applied}}}
$$

- **Deterministic Mid-Epoch Resume**: `ResumableBatchSampler`
  (`training/data/resumable_sampler.py`) draws each epoch's permutation from
  `seed + epoch` (seed 42), shards it per DDP rank and can start at batch
  $K$. A resumed epoch keeps the interrupted run's sample order and skips the
  finished batches by slicing the index list. Progress checkpoints save the
  AMP `GradScaler` state, and the scaler is created before the resume, so a
  resumed fp16 run keeps its loss scale.
- **Distributed Backend and Workers**: `select_backend`
  (`training/parallel/ddp.py`) picks NCCL only with CUDA on a platform that
  ships it (not Windows), else Gloo. macOS starts loader workers with spawn
  like Windows and gets the spawn-aware worker budget
  (`training/data/workers.py`).
- **Process Cleanup**: on POSIX, cleanup signals the child's process group
  (torchrun ranks, loader workers) and falls back to the child alone,
  matching `taskkill /T` on Windows (`training/utils/interrupt.py`).
  `venv_site_packages` resolves the venv layout of each platform.
- **Per-Format Readiness**: `GET /api/gui/models/with-stats` reports
  `pytorch_ready`, `onnx_fp32_ready` and `onnx_fp16_ready` for every model
  (v16.9.147); the Master API Reference Manual defines the flags.

### 2.37. Shard I/O, Offset Cache & Locality Sampling (v16.9.148 to v16.9.154)

- **Byte-Offset Reads**: `training/data/containers/tar_offsets.py` records
  `(name, offset, size)` of every member of an uncompressed shard. A member
  is read with one `seek` and one `read` instead of
  `tarfile.extractfile(name)`, whose reverse linear name scan costs
  $\mathcal{O}(M)$ in a shard of $M$ members; the offset lookup is
  $\mathcal{O}(1)$. Compressed shards keep the `tarfile` path, and a short
  read (a shard changed after indexing) raises `OSError` and drops the
  handle.
- **Offset Cache**: `ShardOffsetCache` keeps the tables in
  `.shard_offsets.json` next to the shards, or in a temp-dir fallback when
  the shard folder is read-only (Kaggle `/kaggle/input`). An entry is reused
  only while the shard's size and mtime match and every member lies inside
  the file; otherwise the shard is rescanned. Since v16.9.215 the file is
  the shipped `shard_offsets.json` with its own acceptance rule (Section
  2.46).
- **Bounded Handles**: `HandlePool`
  (`training/data/containers/handle_pool.py`) keeps at most 16 shard handles
  per process (`max_open_handles`) and closes the least recently used one.
  Handles are never pickled, and a forked worker closes inherited handles.
- **Measured Read Cost**: on four 5,000-member shards (CPU, warm page cache)
  a sample took 188.6 us with `tarfile` reads and 29.7 us with offset reads;
  the index took 314 ms by header scan and 132 ms from the cache (training
  suite changelog v16.9.148).
- **Label 0**: a falsy JSON sidecar label (class `0`, score `0.0`) no longer
  falls through to the next key.
- **Zero-Rebuild Curriculum Transitions**: a fraction or resolution change
  re-slices the cached sample list, and the offset index travels with the
  pickled reader, so `update_strategy`, item reads and respawned loader
  workers never call `scan_tar_members` or `tarfile.open`.
  `tests/unit/test_curriculum_rebuild.py` pins this and checks that each
  larger fraction keeps every sample of the smaller one.
- **Locality Sampler**: `training/data/locality.py` reads the
  `data.locality` section of `config.yaml`; since v16.9.159 it is on by
  default (`window_shards: 4`, `fraction_block_size: 256`; 0 turns either
  off). With `window_shards` set, the train sampler shuffles the shards per
  epoch and the samples
  inside windows of that many shards; the order is drawn from
  `seed + epoch`, splits across DDP ranks and resumes mid-epoch. On 50
  shards of 1,000 samples with a window of 4, a 16-sample batch touches 3.9
  shards instead of 13.8. With `fraction_block_size` set, a curriculum
  fraction is built from shuffled contiguous blocks inside each shard in a
  fixed block order, so the subsets stay nested across fraction steps
  (Monotonic Ratchet).

### 2.38. Quality Score, Optimizer Groups & Batch Invariant (v16.9.144 to v16.9.152)

- **One Quality Score**: `training/governance/quality_score.py` is the only
  definition of the scalar score, used for the epoch score and for the
  curriculum target. Restoration, enhancement and face task types score the
  `ROBOTS.md` formula on every epoch; other tasks keep the weighted sum of
  their SOTA targets. Metrics the epoch did not measure are skipped (a
  missing FID used to count as 0 and added a phantom 100 points).

$$
\text{Quality Score} = \text{PSNR} + (\text{SSIM} \times 20) -
(\text{LPIPS} \times 20)
$$

- **FID as a Separate Gate**: FID was measured every fifth epoch and added
  $(100 - \text{FID})$ only then, so the score jumped by 60 to 90 points on
  FID epochs and `best.pth` followed that cadence. FID now stays out of the
  score; it still gates publication (Pillar 1) and triggers `vault_fid.pth`
  from its own column.
- **Scheme Tagging**: governor state carries `quality_scheme`
  (`robots_psnr_ssim_lpips_v1` or `weighted_targets_v1`). A restoration
  checkpoint without the tag was scored on the old scale, so its best scores
  are not reused (logged warning), and `metrics.csv` rows are rescored from
  their PSNR, SSIM and LPIPS columns (`csv_row_quality`). The 600 to 555
  `governor.quality_anchor_recalibration` of Section 2.34 has no effect on
  the new scale.
- **Four Optimizer Groups**: `training/training/param_groups.py` builds up
  to four param groups, backbone and head, each with and without weight
  decay, tagged `group: "backbone"` or `group: "head"`. The head is named by
  a model's `head_param_prefixes`, else it is the last top-level child with
  trainable parameters (when there are at least two). Group 0 is still the
  backbone decay group, and `head_lr_multiplier` now takes effect.
- **Old Checkpoint Migration**: `restore_optimizer_state` migrates the old
  two-group layout: each parameter keeps its Adam moments and step, each new
  group takes the hyperparameters of the group it came from, and the
  scheduler's per-group lists are widened, so the LR curve continues. A
  state that does not match keeps the fresh optimizer and logs a warning.
- **Exact-Divisor Batch Rule**: the effective batch
  $B_{\text{eff}} = b_{\text{micro}} \times k$ ($k$ accumulation steps) stays
  exactly equal whenever the micro-batch shrinks to a budget
  $b_{\text{safe}}$: the new micro-batch is the largest divisor of
  $B_{\text{eff}}$ within the budget (`fit_batch_to_budget`). The rule
  applies after a resolution jump, on the resume VRAM clamp and in the OOM
  throttle (Section 2.39). The first setup still rounds
  $B_{\text{target}} / b$ (Section 2.35).

$$
b_{\text{micro}}' = \max\{\, d \le b_{\text{safe}} : d \mid B_{\text{eff}}
\,\}, \qquad k' = \frac{B_{\text{eff}}}{b_{\text{micro}}'}, \qquad
b_{\text{micro}}' \times k' = B_{\text{eff}}
$$

- **VRAM Refit on Resolution Jumps**: after a jump the engine re-runs the
  VRAM audit at the new resolution (`training/training/batch_budget.py`) and
  fits the micro-batch to it; BatchNorm buffers and the train/eval mode are
  restored after the probe. The refit only shrinks the batch and runs only
  on CUDA. With an effective batch that has few divisors, the micro-batch
  can drop to 1.
- **Spatial Ladder Memory Analysis**: activation memory scales with the
  pixels held at once, so chunked evaluation bounds the peak by the chunk
  and not by the dataset size $N$. Along the restoration ladder
  `256px -> 384px -> 512px -> 640px`, $H \cdot W$ grows by 2.25, 1.78 and
  1.56 per step, 6.25 in total, so the micro-batch that fits at 256 px needs
  about $1/6.25$ of the memory budget per sample at 640 px. Under the
  exact-divisor rule an effective batch of 24 with a budget of 5 trains at
  4 x 6 and with a budget of 2 at 2 x 12.

$$
\text{Mem}_{\text{total}} = \mathcal{O}(N \cdot H \cdot W \cdot C) \quad
\text{vs} \quad \text{Mem}_{\text{peak}} = \mathcal{O}(b_{\text{chunk}}
\cdot H \cdot W \cdot C)
$$

- **Rung Entry Fraction**: `rung_entry_fraction` decides the data fraction a
  new rung starts at (`optimization.initial_fraction`, then
  `governor.manifold.initial_fraction`, then 0.15). A SOTA-forced jump used
  to enter at a hardcoded 50%; both jump kinds now use it, through
  `_commit_rung` and its pair rule (Section 2.25).

### 2.39. Task-Type Resolver & Optional Dependency Adapter (v16.9.155 to v16.9.157)

- **Single Task-Type Resolver**: `training/registry/task_type.py`
  (`resolve_task_type`) resolves a registry entry's task type from
  `task_type`, then `dataset_type`, then `category` (the first non-empty
  value wins, a list resolves to its first entry), and `restoration` when
  none is declared. The run spec, the checkpoint lifecycle, the governor and
  the epoch quality scorer call it; a snapshot test checks every registry
  model against the three resolvers it replaced.
- **Exact-Divisor OOM Throttle**: a mid-epoch OOM halves the micro-batch
  through `fit_batch_to_budget` (never below `min_batch`), so the effective
  batch stays equal. It used to round the accumulation and drift (7 x 1
  became 3 x 2).
- **Sampler Order State**: shuffle, seed, epoch and shard window of
  `ResumableBatchSampler` are one `EpochOrder` dataclass that also draws the
  epoch's sample order; behaviour is unchanged.
- **Optional bitsandbytes**: `paged_adamw_8bit()` in
  `training/training/optimizer.py` imports `bitsandbytes.optim` on demand
  and returns `PagedAdamW8bit` only when it is a `torch.optim.Optimizer`
  subclass, else None, and the optimizer falls back to AdamW. Importing the
  optimizer module no longer loads bitsandbytes, which stays optional.

### 2.40. ONNX Release Variants, Model Metadata & MT5 Artefact (v16.9.158 to v16.9.195)

- **Supported Exporter**: every ONNX export uses the `torch.export`-based
  exporter (`torch.onnx.export(..., dynamo=True)`, opset 18,
  `training/export/dynamo_onnx.py`). After export the FP32 graph runs in ONNX
  Runtime at a larger batch and resolution against PyTorch; a model with a
  shape-dependent branch (Swin window shift in `nima_aesthetic_pro`) is
  re-exported with fixed height and width.
- **Three Release Variants** (one writer for all exporters,
  `training/export/onnx_variants.py`): `<Stem>.pt` self-contained PyTorch
  FP32; `<Stem>_FP32.onnx` with its weights always in
  `<Stem>_FP32.onnx.data`; `<Stem>.onnx` FP16 with embedded weights, or a
  `.onnx.data` sidecar above the 2 GB protobuf limit. FP16 graphs are captured
  from a half-precision copy; FP16-unsafe layers (Swin V2 window attention)
  stay FP32 inside the graph. In v16.9.243, `verify_canary()` was hardened to
  execute an active NaN/Inf canary probe during export and raise
  `ExportError("ONNX_CANARY_FAILED")` upon discovering non-finite tensors,
  strictly preventing corrupted half-precision weights from publishing.
  The file suffixes come from `training/cloud/variations.py`.
- **ONNX `metadata_props`** (`training/export/onnx_metadata.py`): both ONNX
  variants carry `model_key`, `task`, `input_size` (`[C, H, W]`, JSON), the
  training preprocessing (`normalization`, `pixel_scale`, `mean`, `std`) and,
  for a classifier, `class_names` in logit order. The `.pt` metadata carries
  the preprocessing and the class names too; Forex `.pt` files carry
  `model_kwargs`, so a non-default architecture loads without the registry.
- **Export Manifest & Family Numerical Parity (v16.9.239)**:
  `build_export_manifest` in `training/export/manifest.py` generates an
  authoritative `export_manifest.json` alongside exported models. The
  manifest records model stem, ONNX opset (18), input/output tensor
  signatures, cryptographic SHA-256 digests and byte counts for all release
  binaries (`.pt`, `.onnx`, `.onnx.data`), as well as documented family-specific
  numerical parity tolerances (`FAMILY_PARITY_TOLERANCES`:
  $\text{atol}=10^{-3}, \text{rtol}=10^{-2}$ for Vision, YOLO, and LLMs;
  $\text{atol}=10^{-4}, \text{rtol}=10^{-3}$ for Forex signals).
- **MT5 Artefact, IR 9**: MetaTrader 5 (build 4230 and later) bundles ONNX
  Runtime 1.17, which reads opsets up to 20 but IR versions only up to 9.
  `training/export/mt5_compat.py` rewrites the MT5 graph as one file with
  embedded weights (`OnnxCreate` cannot read a sidecar) and stamps IR 9 after
  checking that no IR 10 feature is used, then runs the full ONNX checker.
  For Forex the FP16 `<Stem>.onnx` (FP32 inputs and outputs, the EA's model)
  and the single-file FP32 MT5 graph get this finalizer; the release
  `<Stem>_FP32.onnx` + `.onnx.data` is unchanged. `tools/mt5_ort_check.py`
  loads a model under ONNX Runtime
  1.17.3 in a separate interpreter.
- **MQL5 Expert Advisor**: `training/export/mql5_ea.py` renders the EA from
  the registry (`python -m export.mt5_signal --mode mql5_ea`): `CTrade`
  orders, `OnnxCreate` / `OnnxSetInputShape` / `OnnxRun` with one
  `[1, lookback, features]` matrix per timeframe plus the pair index,
  softmax and confidence gate, and risk-based lot size from
  `evaluation.risk_per_trade`. `data/mt5_feature_spec.py` is the one feature
  specification: the 14 columns in model order, the indicator windows (RSI
  14, MACD 12/26/9, ATR 14, Bollinger 20 / 2 sigma, ATR rank 100, volume
  z-score 50) and 300 warm-up bars. The training shards, the live signal and
  the EA's `BuildFeatures` (rendered by `training/export/mql5_features.py`)
  all follow it; rendering fails when a specified column is not written. The
  EA still needs an owner check in MetaEditor and the Strategy Tester.

### 2.41. Run Settings, Resume & Generator State (v16.9.159 to v16.9.190)

- **Locality Sampling On by Default**: `data.locality` uses
  `window_shards: 4` and `fraction_block_size: 256` (defaults in
  `training/data/locality.py`, mirrored in `config.yaml`).
- **Generator State**: checkpoints record `rng_state` (Python, NumPy, torch
  CPU and every device generator) and, under DDP, `rng_state_ranks`, one
  record per rank gathered with `all_gather_object`. Augmentation seeds each
  sample from (seed 42, epoch, dataset index), so a resumed run reproduces
  the same crops, flips and synthesized degradations on any worker or rank.
- **Frozen and Epoch Settings** (`training/run_settings/`): checkpoints record
  `run_settings` with `frozen` settings and their SHA-256 (`frozen_sha`):
  model class, `kwargs` and parameter-group layout, optimizer type, betas,
  eps and momentum, datasets and task type, quality scheme, Forex
  `evaluation.risk_per_trade`, NIMA `stabilizers.emd_form`, subset seed and
  precision. A changed frozen setting on resume raises
  `FrozenSettingsChanged` unless `--override-frozen` is given (logged and
  recorded). `epoch` settings (locality, batch, LR schedule, weight decay,
  gradient clip, loader workers) stay recorded until the epoch after the
  checkpoint's, so a mid-epoch resume replays the recorded batch order; the
  configured values apply when the next epoch starts, are logged as
  `[SETTINGS] epoch N: ...` and appended to `settings_changes.jsonl`. The
  scheduler is rebuilt and fast-forwarded; a batch size is taken only when
  `effective / batch` is an exact accumulation, while an explicit
  `--batch-size N` override (CLI or GUI model card) without pinned
  `accumulation_steps` also updates `target_effective_batch = N` (with the
  Sawtooth Governor auto-accumulating on OOM). `optimizer.grad_clip`
  (default 1.0) is a new setting.
- **Resume Refusal Record**: a refused resume writes
  `LemGendaryModels/<model>/resume_refusal.json` (the refusal text and the
  changed setting names), which a Kaggle job reports as its error.
- **Head Parameters**: every architecture declares `head_param_prefixes`
  (for example RetinaFace `bbox_head.`, `conf_head.`, `landmark_head.`;
  NAFNet `ending.`; Forex `direction_head.` and `magnitude_head.`), which
  `head_lr_multiplier` applies to.

### 2.42. Losses, Scores & Calibration (v16.9.161 to v16.9.208)

- **LPIPS Loss**: on for every model whose registry `sota_targets` include
  LPIPS (newly FFA-Net, MPRNet, NAFNet, the multitask restorer, UltraZoom and
  CodeFormer).
- **NIMA Logit Soft Cap**: the hard clamp is replaced by
  $\text{cap} \cdot \tanh(\text{logits} / \text{cap})$ with the registry
  `stabilizers.logit_clamp` (15.0 for every NIMA entry; 0 turns it off).
- **NIMA Temperature 1 and Paper EMD**: quality models train at temperature
  1 under the fixed soft cap (`PinnedThermalState`, `PinnedCalibration`).
  `stabilizers.emd_form` selects the EMD: `nima` (default, the paper's r = 2
  form, $\sqrt{\frac{1}{K}\sum_k (\text{CDF}_p - \text{CDF}_t)^2 + 10^{-8}}$
  per sample, then the batch mean) or `squared`. Checkpoints record
  `emd_form`; a resume keeps the recorded form (a NIMA checkpoint without one
  keeps the older `legacy_sum`).
- **Post-Hoc Calibration**: `python -m training.quality_calibration
  val_scores.npz` fits one temperature on validation logits (grid 0.5 to
  2.0, lowest EMD) and keeps it only when PLCC and SRCC do not drop; an
  accepted value goes into the registry as `calibration.temperature`, which
  the export `SoftmaxWrapper` uses (default 1.0).
- **Target Quality Score**: the governor's aim is recomputed from the targets
  measured in that epoch only.
- **Honest Forex Metrics**: an unmeasured metric is an empty `metrics.csv`
  cell (never 0) and an unmeasured or degenerate epoch (no SOTA target
  measured, a non-finite score, or no trade) never becomes `best.pth` or a
  vault checkpoint. A row whose target columns equal the SOTA targets exactly
  is skipped as a baseline.
- **Forex Risk per Trade**: `forex_predictor.evaluation.risk_per_trade`
  (default 0.01, valid $0 < r \le 0.05$, read by
  `training/registry/forex_risk.py`) drives the validation equity model:
  each trade risks $r$ of the equity, a win returns $TP/SL$ R and a loss
  $-1$ R, equity compounds from 1.0, and MaxDD is the largest peak-to-trough
  fall in percent of the peak. The scheme id carries the risk
  (`forex_weighted_targets_v2_risk0.01`), so a best score at another risk is
  not reused.
- **Face Detection Metrics**: RetinaFace is measured with `box_iou`, `ap50`,
  `ap50_95` and `landmark_nme` (calibrated targets 0.72 / 0.95 / 0.60 /
  0.05) under its own score scheme `face_box_weighted_targets_v1`; earlier
  `map_*` values are not comparable.

### 2.43. Device Memory, DXGI Budget & DirectML (v16.9.168 to v16.9.197)

- **One Device-Memory Adapter** (`training/hardware/device_memory.py`): CUDA
  (covering ROCm), XPU, MPS, DirectML and a CPU no-op. The VRAM audit, the
  resolution-jump refit and the resume batch clamp measure every GPU backend,
  and OOM relief recognises the messages of all of them.
- **DXGI Budget** (`training/hardware/dxgi_memory.py`): on Windows, DirectML
  free memory is read from `IDXGIAdapter3::QueryVideoMemoryInfo` through
  `ctypes` (free = local budget minus current usage), re-read on every budget
  call. The adapter is matched to the torch-directml device by name;
  integrated GPUs are capped by available host RAM. Fallbacks: 0.8 x the
  adapter's dedicated memory, then 2.0 GB; an explicit
  `hardware.directml_assumed_free_gb` wins.
- **DirectML Discovery**: `dml_device_info` loads the `torch_directml` module
  and uses its API (`is_available()`, `device_count()`, `device_name(i)`,
  `device(i)`, a `privateuseone:<i>` device); a missing or broken backend is
  logged and skipped. Before, DirectML was never discovered.

### 2.44. Preprocessing, Class Labels & JSON Shard Labels (v16.9.180 to v16.9.203)

- **One Preprocessing Key**: `training/registry/preprocessing.py` reads the
  registry `preprocessing.normalization` (`unit` or `imagenet`), else the task
  default (`quality` models ImageNet, every other task `[0, 1]` pixels).
  Training and validation transforms, `.pt` and ONNX metadata, the model card
  and the notebook inference cells follow it;
  `universal_nsfw_classification` declares `unit`.
- **Five-Class NSFW Classifier**: `kwargs.num_classes: 5` and `class_names`
  `0 drawings, 1 hentai, 2 neutral, 3 porn, 4 sexy`, checked by
  `training/registry/class_names.py`.
- **`IGNORE_TARGET`**: a classification sample whose label names no class
  gets `IGNORE_TARGET` (255, the cross-entropy `ignore_index`): the loss and
  the validation accuracy skip it, and the count is logged. A registry with
  more than 255 declared classes, or a resolved class id of 255 or more,
  raises `IgnoreTargetCollision`.
- **JSON-Only Shard Labels**: the WebDataset reader has no text label role;
  `data/json_labels.py` reads the datasets label schema: boxes from
  `objects` (`category_id`, or `class_name` mapped through the manifold's
  `dataset_info.yaml` `classes`), `class_id` / `class_name` and `caption`. A
  schema break raises `LabelDocumentError`; RetinaFace raises on a missing
  face label, and landmarks whose ten values are all zero are absent. Loose
  image folders keep their `labels/<name>.txt` files.
- **YOLO Shard Cache** (`data/yolo_shard_cache.py`): YOLOv8n trains from
  WebDataset shards through a resumable Ultralytics dataset under
  `.cache/yolo_datasets/<manifold>/` (images, YOLO label rows built from the
  JSON `objects`, and `data.yaml` with the `dataset_info.yaml` classes); a
  finished shard is skipped on a rerun and a changed one rebuilt.

### 2.45. Kaggle Cloud Pipeline & Hub Root (v16.9.169 to v16.9.214)

- **One Credential Resolver and a Real Status Probe**: `KGAT_` tokens are
  exported unchanged as `KAGGLE_API_TOKEN`; `GET /api/training/kaggle/status`
  makes one authenticated call. Importing the suite no longer loads the
  `kaggle` package.
- **One Kernel Bundle Builder** (`training/cloud/kernel_bundle.py`): the
  generated training notebook plus `kernel-metadata.json`, private, with the
  ecosystem accelerator (`cpu`, `gpu-t4x2`, `tpu-v5e8`), the manifold
  datasets and the latest `pytorch/default` Hub version. Launch options:
  `--git-ref`, `--env-manager-ref`, `--limit-hours`, `--margin-minutes`,
  `--override-frozen`. One watch loop with backoff to 300 s; cancelled
  kernels end the job as `cancelled`.
- **Token-Free Clone**: the suite and the env-manager are cloned to
  `/kaggle/temp` with the PAT only in `GIT_ASKPASS`; the models hub stays
  under `/kaggle/working` (`LEMGENDARY_WORKSPACE_ROOT`), resolved by
  `training.utils.paths.get_models_hub_root()`.
- **Session Guard**: `kaggle_session` (`limit_hours` 12, `margin_minutes` 30,
  `auto_resume` false, `max_resumes` 3); at the deadline the run saves
  progress, writes `session_deadline.json`, syncs and exits 0; the trainer
  exit gate stops the notebook on a non-zero exit, so a failed run never
  publishes.
- **Hub Sync**: pulls merge by stored epoch into the model folder; one push
  policy (page before upload, skip unchanged variations by SHA-256, version
  notes with epoch, metrics and suite version); `VariationKey` names; the
  per-epoch auto-sync uploads `pytorch/default` every 5 epochs and on a new
  best.
- **Notebook Cells**: no training cell imports torch in the kernel process
  (probes run as `python -c`); on CUDA hosts the dependency cell installs the
  `cu126` torch build (`training/notebooks/torch_build.py`).
- **One Model-File Loader** (`training/utils/model_payload.py`): release
  `.pt` dicts, checkpoints and bare state dicts load with
  `weights_only=True`; full unpickling only for trusted files.

The step-by-step operator guide is Section 6.13 of the
[Master CLI Manual](./MANUAL_CLI.md).

### 2.46. Shard Offset Index & Fast WebDataset Open (v16.9.215 to v16.9.218)

Kaggle run 3 of `upn_v2` spent 48 minutes opening the train split (1,349,715
samples, 270 shards on `/kaggle/input`) and trained 0 steps:
`WebDatasetReader` read every tar member header (about 4 million small
random reads on network storage) on both DDP ranks at once. The hidden
`.shard_offsets.json` cache of Section 2.37 did not help, because Kaggle
dataset uploads skip hidden files and a copied cache was rejected when the
shard modification times changed on upload.

- **Shard Offset Index**: the index is now `shard_offsets.json` (no leading
  dot) in each shard folder, format `version` 2:
  `{"version": 2, "shards": {...}}` with each shard's `size`, `mtime_ns` and
  the `names`, `offsets` and `sizes` of its regular members
  (`training/data/containers/shard_tables.py`). It is written next to the
  shards whenever that folder is writable, so a manifold opened once locally
  ships its index with the next upload. The Dataset Compiler writes the same
  file at compile time and offers `repair shard-offsets` (Dataset Compiler
  paper Section 4.13, CLI manual Section 5.17).
- **Acceptance Rule**: an entry is used when the shard size matches and
  either the modification time matches or the tar headers of its first,
  middle and last member agree with the entry (three reads). A same-size
  shard with other headers is rescanned.
- **Read-Only Fallback**: a read-only shard folder keeps its scan cache under
  the suite's `.cache/shard_offsets` (on Kaggle the suite checkout lives in
  the session-only `/kaggle/temp`, so the cache is not published as kernel
  output); `LEMGENDARY_SHARD_CACHE_DIR` overrides the folder, and an
  unwritable suite folder falls back to the system temp folder. Entries of
  the scan cache win over the shipped index.
- **Rank-0 Build Lock**: shards still missing an index are scanned once,
  under a file lock per shard folder: the first process (one DDP rank)
  builds, the others wait and load the saved index.
- **Multi-Threaded Scan**: a probe shard decides the scan threads.
  Latency-bound storage scans on 16 threads, a local disk stays on one. Since
  v16.9.218 the probe is the largest missing shard: run 4 probed a 17 MB
  shard whose dense headers share buffered reads, measured under 100 us per
  header, judged the storage CPU-bound and indexed the 270 train shards on
  one thread in 906.6 s.
- **Measurements**: synthetic, 540,000 members. With 0.5 ms emulated read
  latency (40 shards, 48,000 members) one open went from 100.7 s to 10.6 s,
  two concurrent processes from 102 s wall (both scanning) to 15.9 s (one
  scans), and an open after an upload (new modification times, shipped
  index) from a full rescan (16.1 s) to 3.9 s. On Kaggle, run 5 (v16.9.221)
  indexed the `upn_v2` train split in 440.3 s on 16 threads.
- **Dependency**: `filelock` is declared (already installed with torch).

### 2.47. Kaggle Run Fixes: Dedupe, Logs & Export Probe (v16.9.216–223)

Fixes from Kaggle runs 4, 5 and 6 of `upn_v2`, and the measured registry
parameter counts.

- **Known Issue in Past Runs, Fixed in v16.9.216 (Manifold Dedupe)**:
  Kaggle runs before v16.9.216 saw every train and validation sample twice
  per epoch. The Kaggle data cell links alias names (`UpnV2`,
  `LemGendizedUpnV2`) to the attached dataset folder, and the
  `...KaggleReady` name falls back to that same folder. Dataset discovery
  compared path strings, so `LemGendizedUpnV2` and
  `LemGendizedUpnV2KaggleReady` each opened a reader of the same data: the
  `upn_v2` train split had 2,699,430 entries for 1,349,715 samples. An epoch
  of those runs was two passes over the data and took twice as long, and
  their epoch counts should be read that way. Discovery and the container
  loader now compare real paths (symlinks resolved), load each real folder
  once and log the skipped alias.
- **Read-Only Notebook Sync (v16.9.217)**: the `LemGendaryDatasets` folders
  on Kaggle link to the read-only `/kaggle/input`, and every process logged
  `[Errno 30] Read-only file system` for each generated notebook. A manifold
  folder without write access (or a write refused with `EROFS`) is now
  skipped with one info record per folder and process; other write errors
  stay warnings.
- **Each Trainer Line Once (v16.9.219)**: run 4 printed every trainer line
  twice, 0.2 s apart. The Kaggle training cell started the trainer with
  inherited file descriptors; ipykernel forwards a child's fd 1 and 2 output
  both to the kernel's terminal and, after its 0.2 s flush, as notebook
  output, and the Kaggle log records both. Kaggle now uses the Colab launch
  (`TRAINER_STREAM_LINES`): the trainer's stdout and stderr are streamed
  through a pipe and the cell prints each line once, carriage-return
  progress updates included.
- **Decode Warnings Name the Sample (v16.9.220)**: `Image decode failed` and
  `Target decode failed` warnings named only the loader index, which depends
  on shard order. They now add the sample key, its member, the payload size,
  its first 8 bytes in hex and the shard file (`data/sample_origin.py`), so
  the Dataset Compiler can repair the record. The two run 4 warnings were
  0-byte DPED `.jpg` members (`UpnV2_DPED_001208204.jpg` in
  `shards/train/shard-00229.data`, `UpnV2_DPED_001217648.jpg` in
  `shard-00231.data`); each of those shards holds 4 such members.
- **Export Probe on the CPU (v16.9.222)**: run 5 finished epoch 1, but both
  ONNX release exports failed with `Expected all tensors to be on the same
  device`: the dynamic-axes probe subtracted the model's CUDA outputs from
  ONNX Runtime's CPU outputs. The probe now moves both sides to
  `PROBE_DEVICE` (the CPU) before comparing (`compare_outputs` in
  `training/export/dynamo_onnx.py`); the tolerance is unchanged. Run 6
  (v16.9.222) confirmed the fix: both ONNX release files were written.
- **Measured Parameter Counts (v16.9.221)**: `parameters_m` in
  `unified_models_v2.yaml` was not measured; `retinaface` said 27.2 M for a
  935,663-parameter network. Every value is now the parameter count of the
  model the code builds on the CPU from the registry (millions, 4 decimals),
  and a test pins each value to the instantiated model; `yolov8n` is counted
  from Ultralytics `yolov8n.yaml` (3,157,200), and `ai_helper_lemgend` (a
  fine-tuned external base) has no value. Old to measured, in millions:
  `forex_predictor` 2.75 to 3.5358; `nima_aesthetic_mobile` 2.3 to 1.0773;
  `nima_aesthetic_efficientnet` 21.5 to 20.5080; `nima_aesthetic_pro` 86.8
  to 27.5887; `nima_technical` 2.3 to 20.5080; `nima_authenticity` 4.1 to
  20.1903; `upn_v2` 88.5 to 0.9287; `film_restorer` 17.1 to 0.6321;
  `codeformer` 38.6 to 4.4114; `parsenet` 12.4 to 1.1085; `ffanet_indoor`
  and `ffanet_outdoor` 4.5 to 1.8196; `mirnet_lowlight` and
  `mirnet_exposure` 31.8 to 0.0387; `mprnet_deraining` 20.1 to 0.0046
  (4,582 parameters); `nafnet_debluring` and `nafnet_denoising` 17.1 to
  4.4921; `yolov8n` 3.2 to 3.1572; `professional_multitask_restoration` 42.0
  to 0.7277; `ultrazoom` 24.3 to 0.0268; `universal_nsfw_classification` 4.1
  to 20.1839; `retinaface` 27.2 to 0.9357. The model papers state the
  measured counts.
- **Run 5 (v16.9.221)**: train index built in 440.3 s on 16 threads, each
  log line once, resumed after the 2042 steps of run 4, epoch 1 completed
  with `latest.pth`, the session deadline honoured and the publish step
  skipped.
- **Export Parity and Release Files in the Run Log (v16.9.223)**: run 6
  (v16.9.222) wrote the `.pt`, ONNX FP32 and ONNX FP16 release files at the
  end of epoch 2, but its log showed only `[EXPORT] Initiating ...`. The
  trainer configures no INFO log handler, so the passed parity probe and the
  written files went to `logging` only. The export now prints both to the
  run log: `[EXPORT] ONNX FP32 parity probe at <shape>: passed, max abs diff
  <x> (atol <a>, rtol <r>)` (or that the probe was not run because the graph
  has no dynamic axes; `report_parity` in `training/export/dynamo_onnx.py`)
  and `[EXPORT] <model>: N release file(s) written: ...` (`export_summary` in
  `training/export/universal_exporter.py`).
- **Run 6 Parity, Measured Locally**: the run 6 exports compared against the
  PyTorch model: ONNX FP32 max abs diff 4.17e-7 at `1x3x128x128`; ONNX FP16
  4.51e-3 / 6.64e-3. The FP16 graph has no parity probe during the run; only
  the FP32 graph is probed.
- **Hub Uploads During and After a Run**: the mid-run Hub sync (per epoch and
  at the session deadline) uploads only the `pytorch/default` variation. The
  ONNX variations go up only with the release publish after training
  completes, so the ONNX files of a run that stops before training completes
  (for example at a session deadline) do not reach the Hub.

### 2.48. Visual Manifold Training & WebDataset Enhancements (v16.9.232)

To maximize convergence fidelity and pipeline throughput for generative vision
and restoration architectures, release v16.9.232 introduces visual manifold
enhancements spanning parameter smoothing, curriculum scheduling, mask
weighting,
distributed shard dispatching, and hardware throughput telemetry:

- **Exponential Moving Average (ModelEMA)**: `training/training/ema.py`
  implements shadow parameter smoothing $\theta_{\text{ema}} = \beta \cdot
  \theta_{\text{ema}} + (1 - \beta) \cdot \theta_t$ with dynamic
  step-dependent warmup ramping, buffer tracking, temporary shadow swapping
  for zero-cost validation, and state-dict serialization.
- **Easy-to-Hard Degradation Curriculum**: `DegradationCurriculum` in
  `training/data/degrade.py` schedules synthetic corruptions (Gaussian blur,
  noise, downsampling, JPEG artifacts) monotonically across epochs and
  resolution rungs, following Real-ESRGAN second-order degradation dynamics.
- **Mask-Aware Spatial Loss Weighting**: `_masked_spatial_l1_loss` in
  `training/losses.py` provides spatial error scaling $W(M_{ij})$ for region of
  interest masks, focusing gradient backpropagation onto damaged areas or text.
- **Deterministic Shard Sampler**: `DeterministicShardSampler` in
  `training/data/webdataset_sampler.py` delivers reproducible epoch-seeded
  permutations and disjoint shard dispatching across distributed ranks.
- **Vision Pipeline Throughput Instrumentation**: `ImageThroughputTracker` in
  `training/training/image_throughput.py` monitors real-time images/sec, step
  latencies, and CUDA VRAM consumption to isolate prefetch bottlenecks.

### 2.49. Financial Forecasting Validation & Calibration Enhancements (v16.9.233)

Forecasting non-stationary financial time series requires rigorous safeguards
against lookahead leakage, regime shifts, and poorly calibrated confidence
probabilities. Release v16.9.233 introduces four core pillars grounded in
modern quantitative finance literature:

- **Purged and Embargoed Cross-Validation**: `training/data/forex_cv.py`
  implements `PurgedWalkForwardCV` and `PurgedKFoldCV` per Marcos López de Prado
  (2018, *Advances in Financial Machine Learning*). When labels represent
  multi-bar forward outcomes (e.g., triple-barrier methods), train and test
  sets must be purged of overlapping label evaluation spans, and an embargo
  window must follow test intervals to prevent serial autocorrelation leakage.
- **Regime-Aware Validation Metrics**: `compute_regime_metrics` in
  `training/training/forex_equity.py` partitions validation performance across
  market volatility regimes (Bull, Bear, Volatile). Rather than reporting a
  single global Sharpe or win-rate, this breakdown isolates regime-dependent
  drawdown risks ($MaxDD$) and profit factors, exposing hidden vulnerabilities.
- **Asymmetric Pinball / Quantile Loss**: `pinball_loss` in `training/losses.py`
  provides asymmetric quantile regression:
  $$L_\tau(y, \hat{y}) = \max(\tau(y - \hat{y}), (\tau - 1)(y - \hat{y}))$$
  integrated into `ForexDualLoss` and `ForexLossWeights` for predicting
  tail-risk quantiles ($\tau \in \{0.1, 0.5, 0.9\}$) and Value-at-Risk (VaR).
- **Expected Calibration Error (ECE) Evaluator**: `CalibrationEvaluator` in
  `training/training/forex_calibration.py` assesses probability calibration via
  binned reliability diagrams, computing ECE, Maximum Calibration Error (MCE),
  and Brier scores to guarantee that model confidence aligns with true
  win-rates.

### 2.50. YOLO Object Detection Training & Evaluation Enhancements (v16.9.234)

To enhance localization precision and training efficiency for object detection
architectures within the curriculum governor, release v16.9.234 introduces
four modernized YOLO-family training invariants:

- **Adaptive Mosaic & Mixup Close-Up Schedule**:
  `training/governance/yolo_run.py`
  implements dynamic `close_mosaic` scheduling. Severe composite augmentations
  (mosaic, mixup, and cutmix) improve generalized feature extraction early in
  training but degrade fine boundary delineation on clean images. The runner
  disables composite augmentations during the final epochs of each stage
  (default: 10 epochs or 20% of stage budget), allowing model weights to adapt
  to the uncorrupted visual manifold before ladder advancement.
- **Multi-Scale Spatial Training & Regularization**: Integrates dynamic
  multi-scale batch resolution jittering ($\pm 50\%$ around ladder rung `imgsz`)
  and label smoothing cross-entropy regularisation into `_train_kwargs`. This
  prevents overconfidence on rigid grid geometries and enhances small-object
  detection across variable resolution contexts.
- **Per-Class and Aggregate mAP Telemetry**: `_extract_per_class_ap` in
  `training/governance/yolo_callbacks.py` parses per-class average precision
  metrics ($mAP50$ and $mAP50\text{-}95$) from validator metrics arrays,
  recording both global aggregates and per-category performance into
  `telemetry_metrics` rows and terminal summary banners.
- **S.O.L.I.D. Separation of Detection Losses**: Decoupled detection loss
  aggregations and class precision tracking into `DetectionLosses` and
  `ClassAPMetrics` dataclasses, ensuring strict Single Responsibility and
  preserving zero-diagnostic rating without suppression.

### 2.51. Unified Model Configuration Schema & Validator (v16.9.235)

To guarantee single-source-of-truth invariants and eliminate configuration drift
across model architectures, release v16.9.235 standardizes all 23 production
models in `unified_models_v2.yaml` under an authoritative JSON Schema:

- **Canonical JSON Schema (`training/config/model_schema.json`)**: Formally
  specifies mandatory top-level blocks and properties for every registered
  model,
  including `family`, `architecture`, dataset manifold references (`dataset`,
  `dataset_variant`), `optimizer`, `lr_schedule`, `batch_size`, `precision`,
  `checkpoint_policy`, `export_targets`, `validation_suite`, and `seed`.
- **Preflight & Runtime Schema Validator
  (`training/config/schema_validator.py`)**:
  Provides `validate_model_config` and `validate_registry_file`. These methods
  validate memory mappings and YAML files using
  `jsonschema.Draft202012Validator`.
  Violations raise `ModelConfigValidationError` with detailed path reporting.
- **Fail-Fast Model Registry Integration**: `ModelRegistryService._load()` in
  `training/registry/model_specs.py` executes schema validation during registry
  initialization, halting execution with descriptive diagnostic errors if an
  unsupported category, missing optimizer parameter, or invalid batch size is
  encountered.
- **Deterministic 23-Model Convergence Baseline**: All vision, super-resolution,
  financial forecasting, and LLM architectures define explicit seeds,
  mixed-precision targets (`amp_bf16`, `amp_fp16`, or `fp32`), retention
  frequencies, and export target suites (`onnx`, `torchscript`, `safetensors`).

### 2.52. Standardized Telemetry & History Recording Pipelines (v16.9.236)

To guarantee auditability, crash-resilience, and cross-family schema
consistency,
release v16.9.236 modernizes the telemetry recording pipelines:

- **Canonical Telemetry Schemas (`training/telemetry/schemas.py`)**: Formally
  defines column schemas for step-level metrics (`metrics.csv`) and epoch/eval
  milestones (`history.csv`). Columns cover loss components, learning rates,
  gradient norms, throughput, physical VRAM/memory allocation, wall time,
  governor actions, pathology flags (`is_spike`, `is_non_finite`), and
  specialized metrics per task family (Vision, Forex, YOLO, RetinaFace, LLM).
- **Atomic & Crash-Safe Recorders (`training/telemetry/recorder.py`)**:
  Implements `AtomicCsvRecorder` utilizing atomic temp-file creation,
  synchronous
  disk flushing (`os.fsync`), and resilient replacement (`_resilient_replace`).
  Eliminates partially written or corrupted CSV logs upon power loss or sudden
  session aborts.
- **Preflight & Runtime Schema Validator (`training/telemetry/validator.py`)**:
  Provides `TelemetryCsvValidator` to enforce structural and numeric validity
  across all CSV telemetry files, detecting header omissions, missing mandatory
  columns, and non-numeric value corruptions.

### 2.53. Single-Repository Cloud Notebook Execution Architecture (v16.9.240)

To minimize remote disk usage, reduce git credential exposure, and accelerate
initialization latency in transient cloud kernels (Kaggle GPU/TPU instances and
Google Colab runtimes), release v16.9.240 completely eliminates auxiliary
repository cloning:

- **Single-Repo Git Synchronization**: The clone generator
  (`training/notebooks/cells/repo.py`) exclusively clones
  `lemgendary-training-suite` into the session-only `/kaggle/temp/` folder.
  Auxiliary checkouts of `lemgendary-env-manager` and `LemGendaryModels` are
  eliminated.
- **Autonomous Ecosystem Discovery**: The suite bundles a canonical snapshot
  of `ecosystem.json` directly within `training/ecosystem.json`.
  `training/ecosystem.py` discovers this bundled specification first, ensuring
  seamless lookup of Kaggle ownership, collaborators, and accelerator profiles
  without cloning external management repositories.
- **Direct Manifest Resolution**: The environment dependency cell
  (`training/notebooks/cells/deps.py`) targets the suite's root
  `requirements.txt` as its primary manifest candidate, bypassing the need for
  external `requirements/requirements-training.txt` manifests.

### 2.54. CPython 3.14.10, ONNX Export & Cloud/DDP Hardening (v16.9.247-254)

Releases v16.9.247 through v16.9.254 modernize the suite to **CPython 3.14.10**,
guarantee zero AGPL copyleft exposure, align the Dataset Compiler port to
`8150`, and harden distributed training, ONNX export, and Kaggle sync across all
23 registered models in `unified_models_v2.yaml`:

- **Permissive License Augmentation Stack**: Replaced copyleft/AGPL-3.0
  `albumentations` / `albumentationsx` with permissive **Apache-2.0
  `kornia==0.8.2`** (and `0.9.2`) and **BSD-3-Clause
  `torchvision.transforms.v2`**, verified by automated regression test suites.
- **Multiprocessing Signal Hardening**: Hardened `DataLoader` worker process
  lifecycle in `training/data/loaders.py` and `training/data/workers.py`:
  deterministic `forkserver` context on POSIX and `spawn` on Windows, setting
  `SIG_IGN` on `SIGINT` (so the orchestrator handles teardown) and `SIG_DFL` on
  `SIGTERM` to avoid SemLock cross-context pickling deadlocks.
- **Modernized Ecosystem Stack & `torch.export` ONNX Pipeline**: Pinned
  `torch==2.15.0`, `diffusers==0.43.0`, `transformers==5.24.0`,
  `huggingface-hub==2.4.0`, `ultralytics==8.4.219`, `onnx==1.23.2`,
  `onnxscript==0.7.2`, `onnxruntime-gpu==1.32.0`, and
  `onnxruntime-directml==1.24.4`, with `torch.export` multi-variant ONNX export
  for FP32 and FP16 edge deployment.
- **Declarative DDP Reduction (`v16.9.250`, `v16.9.253`)**: Configured
  per-model `find_unused_parameters` across all 23 registered models in
  `unified_models_v2.yaml` and the canonical model schema (enabled for
  `yolov8n` and `professional_multitask_restoration`, and explicitly set to
  `false` for `RetinaFace` and CNN restorers/classifiers) to eliminate NCCL
  timeouts and silence autograd graph traversal warnings.
- **Dataset Compiler Port Alignment & Kaggle Page Sync Resilience (`v16.9.252`,
  `v16.9.253`)**: Aligned Dataset Compiler service port references from `8100`
  to `8150`, and hardened `training/cloud/kaggle_hub.py` for fault-tolerant
  Kaggle model page synchronization.
- **AWS S3 `boto3` Stack Pinning (`v16.9.251`, `v16.9.254`)**: Pinned modern
  `boto3==1.44.12`, `botocore==1.44.12`, `jmespath==1.1.0`, and `six==1.17.0`
  for S3 streaming in `litdata==0.2.76`, preventing solver backtracking.

### 2.55. Kaggle DDP LPIPS, Resume Scaling & Cache-Flush Hardening (v16.9.265)

Release `v16.9.265` resolves multi-hour DDP throughput decay and GPU
underutilization observed on Kaggle T4x2 runs (notably `mirnet_exposure`):

- **Direct LPIPS Backbone Invocation (`training/losses.py`)**: Instantiates
  `LearnedPerceptualImagePatchSimilarity` with `sync_on_compute=False` and
  calls `perc_net.net(x, y)` directly inside `AutocastLPIPS.forward()`,
  eliminating per-batch `torchmetrics.Metric.forward()` DDP synchronization
  and unbounded state accumulation (Pathology 71).
- **Resumed Micro-Batch Scale-Up (`training/context_resume.py`,
  `unified_models_v2.yaml`)**: Generalizes `_clamp_resumed_batch()` across all
  models, falling back to `target_effective_batch` when `batch_size` is absent
  and setting explicit `batch_size: 16` for `mirnet_exposure`, allowing any
  resumed run to scale up within its live VRAM budget.
- **Pressure-Gated CUDA Cache Flush (`training/training/epoch.py`)**: Replaces
  unconditional 50-batch `torch.cuda.empty_cache()` calls with
  `_maybe_release_cuda_cache(device, threshold=0.85)`.
- **Kaggle/DDP Prefetch Cap & Legacy Locality Logging
  (`training/data/loaders.py`,
  `training/data/locality_resume.py`)**: Caps `over.prefetch_factor` by
  constrained `topology.prefetch_factor` (`2` on Kaggle/DDP) and emits
  structured info logs when resuming pre-locality checkpoints
  (`window_shards=0`).

---

## 3. Judicial Audit Engine

A fully decoupled, zero-dependency validation wrapper designed for CI/CD
integration and isolated model auditing natively via `judicial_audit_api.py`.

### 3.1. Framework Agnosticism & Type Guards

Loads raw PyTorch `.pth` dictionaries, full PyTorch exported objects, and ONNX
compiled graphs dynamically. It injects a dynamic class resolution pass to
unpack `SoftmaxWrapper` boundaries, a critical guardrail accommodating PyTorch
2.6+ `weights_only=False` unpickling shifts.

To prevent standard tensor mis-casting during ONNX graph evaluation, the auditor
dynamically intercepts the `Float16` schema directly from the ONNX inputs,
safely casting down Float32 PyTorch tensors.

### 3.2. Fast-Path Correlator

Bypasses complex multi-process training augmenters for single-threaded PIL loads
(eliminating Windows DataLoader worker-hangs), outputting standard **PLCC**
(Pearson) and **SRCC** (Spearman) scores natively, and automatically piping
results into a standard JSON schema for automated regression auditing.

---

## 4. Universal Models Registry & SOTA Baselines

The registry `unified_models_v2.yaml` defines 23 models. The list below is
generated from it (v16.9.68): model key, display name, category, primary dataset
and the `sota_targets` used by Pillar 1. Directions follow the metric ($\ge$
higher is better, $\le$ lower is better). FID targets are targets, not achieved
values.

- `forex_predictor`: LemGendary Forex Predictor (Multi-Scale CNN-Transformer)
  (category `forex`, dataset `LemGendizedForexUniverse`). Targets: DirAcc % ≥
  58.5, WinRate % ≥ 56.0, Profit Factor ≥ 1.65, Sharpe ≥ 1.85, Sortino ≥ 2.1,
  MaxDD % ≤ 12.0, TP MAE pips ≤ 12.5, SL MAE pips ≤ 12.5.
- `nima_aesthetic_mobile`: LemGendary NIMA Aesthetic Scorer (Mobile) (category
  `enhance`, dataset `LemGendizedNimaAesthetic`). Targets: PLCC ≥ 0.65, SRCC ≥
  0.65.
- `nima_aesthetic_efficientnet`: LemGendary NIMA Aesthetic Scorer
  (EfficientNetV2-S) (category `enhance`, dataset `LemGendizedNimaAesthetic`).
  Targets: PLCC ≥ 0.7, SRCC ≥ 0.7.
- `nima_aesthetic_pro`: LemGendary NIMA Aesthetic Scorer (Pro ViT) (category
  `enhance`, dataset `LemGendizedNimaAesthetic`). Targets: PLCC ≥ 0.75, SRCC ≥
  0.75.
- `nima_technical`: LemGendary NIMA Technical Scorer (category `enhance`,
  dataset `LemGendizedNimaTechnical`). Targets: PLCC ≥ 0.91, SRCC ≥ 0.91, Rank
  Margin ≤ 0.05.
- `nima_authenticity`: LemGendary Authenticity Scorer (AI vs Human) (category
  `enhance`, dataset `LemGendizedNimaAuthenticity`). Targets: Accuracy ≥ 0.96.
- `upn_v2`: LemGendary UPN v2 Parameter Predictor (category `enhance`, dataset
  `LemGendizedUpnV2`). Targets: MAE ≤ 0.05.
- `film_restorer`: LemGendary Universal Film Restorer (category `restoration`,
  dataset `LemGendizedFilmRestorer`). Targets: PSNR ≥ 24.0, SSIM ≥ 0.8, LPIPS ≤
  0.25, FID ≤ 12.0.
- `codeformer`: LemGendary CodeFormer Face Restoration (category `face`, dataset
  `LemGendizedCodeFormer`). Targets: FID ≤ 5.2, PSNR ≥ 30.5, SSIM ≥ 0.93, LPIPS
  ≤ 0.08.
- `parsenet`: LemGendary ParseNet Face Parsing (category `face`, dataset
  `LemGendizedParseNet`). Targets: mIoU ≥ 0.86.
- `ffanet_indoor`: LemGendary FFANet Dehazing (Indoor) (category `restoration`,
  dataset `LemGendizedFfaNetIndoor`). Targets: PSNR ≥ 36.5, SSIM ≥ 0.99, LPIPS ≤
  0.08, FID ≤ 12.0.
- `ffanet_outdoor`: LemGendary FFANet Dehazing (Outdoor) (category
  `restoration`, dataset `LemGendizedFfaNetOutdoor`). Targets: PSNR ≥ 33.7, SSIM
  ≥ 0.986, LPIPS ≤ 0.08, FID ≤ 12.0.
- `mirnet_lowlight`: LemGendary MIRNet v2 Low-Light Enhancement (category
  `restoration`, dataset `LemGendizedMirNetLowLight`). Targets: PSNR ≥ 24.3,
  SSIM ≥ 0.84, LPIPS ≤ 0.08, FID ≤ 12.0.
- `mirnet_exposure`: LemGendary MIRNet v2 Exposure Correction (category
  `restoration`, dataset `LemGendizedMirNetExposure`). Targets: PSNR ≥ 24.3,
  SSIM ≥ 0.84, LPIPS ≤ 0.08, FID ≤ 12.0.
- `mprnet_deraining`: LemGendary MPRNet Deraining (category `restoration`,
  dataset `LemGendizedMprNetDeraining`). Targets: PSNR ≥ 30.6, SSIM ≥ 0.9, LPIPS
  ≤ 0.07, FID ≤ 12.0.
- `nafnet_debluring`: LemGendary NAFNet Debluring (category `restoration`,
  dataset `LemGendizedNafNetDebluring`). Targets: PSNR ≥ 33.9, SSIM ≥ 0.97,
  LPIPS ≤ 0.04, FID ≤ 6.0.
- `nafnet_denoising`: LemGendary NAFNet Denoising (category `restoration`,
  dataset `LemGendizedNafNetDenoising`). Targets: PSNR ≥ 40.2, SSIM ≥ 0.965,
  LPIPS ≤ 0.02, FID ≤ 4.0.
- `yolov8n`: LemGendary YOLOv8n Multi-Task Model (category `yolo`, dataset
  `LemGendizedYoloV8n`). Targets: mAP50 >= 0.78, mAP50-95 >= 0.66, Precision
  >= 0.78, Recall >= 0.72, F1 >= 0.75, Tightness >= 0.84.
- `professional_multitask_restoration`: LemGendary Professional Multi-Task
  Restoration Model (category `restoration`, dataset
  `LemGendizedMultitaskRestorationPro`). Targets: PSNR ≥ 32.0, SSIM ≥ 0.93,
  LPIPS ≤ 0.07, FID ≤ 12.0.
- `ultrazoom`: LemGendary UltraZoom Master Model (category `restoration`,
  dataset `LemGendizedUltraZoom`). Targets: PSNR ≥ 34.0, SSIM ≥ 0.95, LPIPS ≤
  0.04, FID ≤ 10.0.
- `universal_nsfw_classification`: LemGendary Universal NSFW Classifier
  (category `enhance`, dataset `LemGendizedClassificationMaster`). Targets:
  Accuracy ≥ 0.98.
- `retinaface`: LemGendary RetinaFace Detection (category `face`, dataset
  `LemGendizedRetinaFace`). Targets (calibrated since v16.9.224): Box IoU ≥
  0.72, AP50 ≥ 0.95, AP50-95 ≥ 0.60, Landmark NME ≤ 0.05.
- `ai_helper_lemgend`: LemGendary AI Studio Assistant (Causal LLM) (category
  `llm`, dataset `LemGendizedAIHelperLemGend`). Targets: Eval Loss ≤ 1.15,
  Perplexity ≤ 3.15, Token Accuracy % ≥ 72.5.

---

## 5. Universal SOTA Telemetry & Cloud Sync

Standardized historical audit (`metrics.csv`) captures the complete state
including Epoch, Loss, LR, Accuracy, Res, Data, Temp, Clamp, Batch,
Accumulation, Stress, and dynamic pair counts. The telemetry engine utilizes
dynamic attribute resolution to gracefully handle `MultiTaskDataset`
environments where specific domain attributes (like `.pairs`) are not globally
defined, preventing runtime `AttributeError` disruptions during multi-domain
logging. The **Metrics Sanitizer** explicitly sanitizes `inf`/`NaN` artifacts to
prevent numerical poison.

The Governor automatically synchronizes with the `LemGendaryModels` repository,
saving `_latest.pth` and `_best.pth` directly to the Hub. It uses `SUITE_PAT`
(resolved from `github-primary` in `.secrets.yaml`) for secure, headless
authentication on Kaggle deployment matrices.

Additionally, the suite's job execution telemetry formats all learning rate
metrics with 6-decimal floating-point precision ({v:.6f}) across live console
progress broadcasts. Standard 4-decimal formatting ({v:.4f}) truncated fine-
tuning learning rates (^{-5}$ to ^{-6}$) to zero, obscuring optimizer
dynamics. In multi-task classification pipelines, the loss handler enforces
safe unlabelled target detection: batches without valid targets evaluate to
pred.sum() * 0.0 to preserve gradient graph integrity without throwing NaN
exceptions, accompanied by structured logging diagnostics.

### 5.1. Multi-GPU DataParallel Capabilities (Kaggle Scale)

The training suite natively intercepts execution environments with multiple GPUs
(e.g., Kaggle Tesla T4 x2) and automatically wraps compatible models in
PyTorch's `nn.DataParallel` API.

- **Dynamic Batch Distribution**: Seamlessly splits large high-fidelity pixel
  matrices (e.g., `768px`) across available GPUs, doubling effective throughput.
- **Seamless CPU Checkpointing**: Intelligently intercepts the `.pth` save
  hooks, stripping the `module.` prefix injected by `DataParallel` before saving
  to disk. This guarantees that Kaggle Multi-GPU checkpoints can be effortlessly
  downloaded and evaluated natively on standalone Windows environments or CPU
  deployments without manual layer re-mapping.
- **Single-GPU Affinity Governance**: Lightweight parameter and tabular
  predictors (`upn_v2`, `forex_predictor`) enforce `preferred_parallel: single`
  on a single Tesla T4, avoiding dual-GPU PCIe barrier latency that exceeds
  their ~15ms compute pass while halving Kaggle accelerator quota consumption.
  Furthermore, `upn_v2` scales to batch size 1024 with dedicated model-level
  loader tuning (`loader: num_workers: 4, persistent_workers: true,
  prefetch_factor: 4`) under automated governor VRAM clamping to prevent OOM
  across spatial ladder elevations.
- **SOTA Multi-Variation Auto-Sync**: Whenever an epoch achieves a new SOTA
  best checkpoint (`is_best=True`), `KaggleHubManager.sync` invokes
  `publisher.push_model(..., variation=ALL_VARIATIONS)` to export and upload all
  four production variations (`pytorch/default`, `pytorch/fp32`, `onnx/fp16`,
  `onnx/fp32`) to Kaggle Model Hub immediately.

### 5.2. Universal Hardware Inference

All inference notebooks and training engines natively fall back to **DirectML**
on local machines, providing zero-config GPU acceleration for AMD and Intel
graphics cards on Windows.

### 5.3. Hybrid Cloud Synchronization & Tiered Lifecycle

The training suite implements an atomic, zero-drift synchronization architecture
unifying Kaggle Models and Google Drive (`142G7B9ONfUkXAhVkPeN4NeJ3YXU0UmJX`):

- **Startup Discovery**: Checkpoints are resolved exclusively from attached
  Kaggle Models (`/kaggle/input/models/...`), sorting version directories in
  descending numerical order to bind to the latest release without manual
  version pinning.
- **Mid-Epoch Preemption Resilience**: Intra-epoch iterations, optimizer
  momentum, and dynamic governor states are committed to local progress
  checkpoints (`_progress.pth`). If preempted or interrupted, an emergency
  signal hook commits the progress checkpoint solely to the Kaggle model
  artifact.
- **Epoch Completion Gating**: The trained model manifold is pushed to Google
  Drive strictly after an epoch has completed and `kagglehub.model_upload()`
  confirms successful creation of a new Kaggle model version.

### 5.4. Multi-Account Kaggle Cloud Telemetry & Live Monitor

The suite integrates a multi-account cloud monitoring and execution engine
(`kaggle_monitor.py`) accessible via Option 3 ("Kaggle Cloud Engine"):

- **Registry Authentication**: Reads user credentials directly from
  `.kaggle_users`, supporting seamless runtime profile switching across saved
  accounts or on-demand registration of new user accounts and API tokens.
- **Headless GPU Orchestration Submenu**:
  - **1. Train on Kaggle**: Prompts operator for user credential selection,
    queries user notebooks (or deploys registered local model manifolds),
    launches headless GPU execution on Kaggle, streams live runtime telemetry to
    the local console, and automatically pulls updated weights and checkpoints
    to `LemGendaryModels/<model_name>/` after each completed epoch.
  - **2. Monitor Active Cloud Jobs**: Concurrently discovers active kernels and
    streams live stdout and stderr telemetry in monitor-only mode with zero
    artifact pulling.
  - **3. Pull & Save Checkpoints**: Synchronizes latest checkpoints and metrics
    to local storage.
  - **4. Setup / Verify Credentials**: Configures and validates API
    authentication keys.
- **Concurrent Kernel Discovery**: Queries user kernel manifolds via
  multi-threaded workers (`ThreadPoolExecutor`), checking execution states
  (`RUNNING`, `QUEUED`, `COMPLETE`, `ERROR`) with near-sub-millisecond latency.
- **Incremental Telemetry Stream**: Streams stdout and stderr logs incrementally
  via Kaggle API midtier endpoints, rendering live progress lines and status
  notifications in real time with non-destructive detachment (`Ctrl+C`).

### 5.5. Kaggle Cloud TPU v5e-8 & PyTorch/XLA Backend

- **Per-Model Accelerator Resolution (`kernel_bundle.py`)**: `bundle_spec()`
  and `checked_accelerator()` resolve each model's `kaggle_accelerator` field
  from `unified_models_v2.yaml` (e.g., `tpu-v5e8` / `TpuV5E8` for
  `ai_helper_lemgend`) when no explicit override is supplied, and
  `kaggle_launcher.py` preserves `enable_tpu: true` and `enable_gpu: false`.
- **TPU-Aware Notebook Cells (`training/notebooks/cells/`)**: `env.py`,
  `deps.py`, and `sync.py` detect `PJRT_DEVICE=TPU` / `torch_xla` cores,
  preserve Kaggle's matched `torch` + `torch_xla` stack without overwriting it
  with CPU wheels, and dispatch TPU training cleanly.
- **XLA Discovery, Autocast & Parallel Strategy**:
  - `training/hardware/discovery.py` (`_xla_device_info`) probes `torch_xla`
    TPU cores and HBM capacity (`DeviceInfo.is_xla`).
  - `training/hardware/policy.py` and `training/training/amp.py` enable native
    `torch.amp.autocast("xla", dtype=torch.bfloat16)` without `GradScaler`.
  - `training/parallel/xla.py` (`XlaParallelStrategy`) and
    `training/training/epoch.py` synchronize lazy XLA graphs via
    `xm.optimizer_step(optimizer, barrier=True)` at update boundaries and
    `xm.mark_step()` on intermediate accumulation steps.

---

## 6. Distributed Edge Training: LemGendary Cloud Link

The suite integrates a multi-node, collision-resistant **LemGendary Cloud Link**
designed to crowdsource training loops across decentralized consumer-grade GPU
networks.

### 6.1. Federated Gradient Accumulation (Average-Sync)

- **WAN Payload Bypass**: Instead of syncing multi-gigabyte weight tensors
  across the network, the `CloudSyncManager` pushes lightweight, compressed
  gradient chunks to a centralized WebSockets Coordinator Hub (port 8765).
- **Consensus Broadcasting**: The coordinator tracks epoch syncs, learning rate
  recoils, and node parameters. Once a quorum is met, the hub broadcasts a
  unified federated average-sync gradient vector to all active edge nodes.

### 6.2. Memory-Sentinel WebGPU Zero-Copy Export

- **Opset 17 Hardening**: The exporter is rigidly configured to ONNX
  `opset_version=17` and dynamic axes are intentionally stripped (locked to a
  `512x512` spatial tile). This permanently prevents standard WebGPU "Slice"
  operator crashes during browser inference.
- **Crowdsourced Browser Nodes**: SOTA manifolds exported via this pipeline
  enable crowdsourced, zero-copy training and inference directly within any
  user's mobile or desktop NPU-enabled web browser.

---

## 7. Universal Instruction-Tuned Causal LLM Fine-Tuning & Dynamic Dataset Ingestion

The LemGendary Model Training Suite (v16.9.19) integrates a universal
fine-tuning backbone (`GenericCausalLLM` in `models/generic_causal_llm.py`)
capable of ingesting arbitrary HuggingFace causal language models, executing
memory-efficient quantized Low-Rank Adaptation (QLoRA), dynamically resolving
dataset paths from unified manifests, and exporting tri-format deployment
binaries.

### 7.1. GenericCausalLLM Architecture & Dynamic HuggingFace Backbone Wrapping

The `GenericCausalLLM` neural wrapper eliminates bespoke model definitions by
wrapping any open-weights causal architecture specified via
`base_foundation_model` (e.g. Qwen2.5-Coder, Llama-3, Mistral, Gemma, DeepSeek):

- **Dynamic HF Backbone Instantiation**: Instantiates the underlying transformer
  backbone and tokenizer dynamically via `AutoModelForCausalLM` and
  `AutoTokenizer` using `trust_remote_code=True` and `padding_side="right"`.
- **Automatic 4-bit Quantization Shielding**: Leverages `BitsAndBytesConfig`
  (`load_in_4bit=True`, `bnb_4bit_quant_type="nf4"`,
  `bnb_4bit_compute_dtype=torch.bfloat16`, `bnb_4bit_use_double_quant=True`) to
  compress base model weights from 16-bit to 4-bit NormalFloat representations,
  drastically reducing VRAM footprint to allow fine-tuning on consumer GPUs.
- **Lightweight Mock Verification Pathway**: Implements a native mock pathway
  (`self.embed` + `self.lm_head`) activated automatically during headless smoke
  tests or environments without CUDA hardware, ensuring 100% deterministic unit
  test execution across CI/CD pipelines.
- **Backward-Compatible Inheritance**: The legacy assistant model class
  `AIHelperLemGend` directly subclasses `GenericCausalLLM`, ensuring backward
  compatibility across existing registry queries and checkpoint vaults.

### 7.2. QLoRA Parameterization via unified_models_v2.yaml & PEFT Injection

All fine-tuning hyperparameters are declared authoritatively in
`unified_models_v2.yaml` under the model specification:

```yaml
test_llm:
  name: "LemGendizedTestLLM"
  base_foundation_model: "Qwen/Qwen2.5-Coder-1.5B-Instruct"
  category: "Language Modeling"
  dataset: "LemGendizedTestLLM"
  target_hardware: "CUDA_RTX"
  use_lora: true
  lora_r: 16
  lora_alpha: 32
  lora_dropout: 0.05
  load_in_4bit: true
  target_modules:
    - "q_proj"
    - "k_proj"
    - "v_proj"
    - "o_proj"
    - "gate_proj"
    - "up_proj"
    - "down_proj"
```

The model factory invokes `peft.prepare_model_for_kbit_training()` followed by
`peft.get_peft_model()`, freezing the base weights while injecting trainable
low-rank decomposition matrices ($A$ and $B$) into all attention projections and
MLP feed-forward gates:

$$
W = W_0 + \frac{\alpha}{r} (B \times A)
$$

### 7.3. Dynamic Dataset Discovery for Arbitrary LLM Manifolds

The training engine (`training/engine.py`) decouples dataset ingestion from
hardcoded repository paths:

- **Manifest-Driven Path Resolution**: Reads `model_info.dataset` from
  `unified_models_v2.yaml`, dynamically resolving the manifold directory
  `../LemGendaryDatasets/{dataset_folder}/data/`.
- **Automatic Shard Discovery**: Automatically detects `{key}_train.jsonl` and
  `{key}_val.jsonl` shards within the `data/` subfolder.
- **Zero-Copy Streaming**: Iterates over JSONL instruction turns with
  deterministic batch collation (`collate_fn`), eliminating memory spikes when
  processing extensive text corpuses.

### 7.4. Multi-Turn ChatML Loss Formulation & Assistant-Only Prompt Masking

During instruction tuning, computing loss across system prompts and user inputs
severely impairs model generalization by penalizing the model for memorizing
input tokens. The training engine enforces strict assistant-only supervised loss
masking:

1. **ChatML Serialization**: Formats multi-turn conversations into standard
   ChatML sequences:

   ```text
   <|im_start|>system
   {system_prompt}<|im_end|>
   <|im_start|>user
   {user_message}<|im_end|>
   <|im_start|>assistant
   {assistant_response}<|im_end|>
   ```

2. **Label Masking with -100 Ignored Index**: Token targets corresponding to
   <|im_start|>system...<|im_end|> and <|im_start|>user...<|im_end|> are
   assigned label -100. Only token targets within
   <|im_start|>assistant...<|im_end|> retain their token IDs:

   $$
   L_i = \begin{cases} -100 & \text{if token } i \in \text{Prompt (System/User)}
   \\ y_i & \text{if token } i \in \text{Assistant Response} \end{cases}
   $$

3. **CrossEntropy Loss & Perplexity Tracking**: PyTorch's
   `nn.CrossEntropyLoss(ignore_index=-100)` ignores masked prompt tokens during
   gradient backward passes. Real-time validation loss
   ($\mathcal{L}_{\text{CE}}$) is converted to validation Perplexity:

   $$
   \text{PPL} = \exp(\mathcal{L}_{\text{CE}})
   $$

### 7.5. Tri-Format Deployment Export: PyTorch, ONNX FP32/FP16 & Edge Quantization

Upon achieving validation convergence, the export subsystem (`training/export/`)
compiles universal deployment artifacts across three formats:

- **QLoRA Adapter Weights**: Standalone PEFT adapter checkpoint
  (`adapter_model.safetensors` and `adapter_config.json`) enabling zero-copy
  weight hot-swapping on shared inference servers.
- **Merged FP16 Safetensors**: Full-rank merged weights (`model.safetensors`)
  synthesized by fusing LoRA matrices into base weights ($W_0 + \Delta W$),
  optimized for native vLLM and HuggingFace pipelines.
- **GGUF / ONNX / WebGPU Quantization**: Exported ONNX compute graphs
  (`model_fp32.onnx`, `model_fp16.onnx`) and quantized GGUF binaries
  (`q4_k_m.gguf`) for real-time edge inference on consumer CPUs, NPUs, and
  desktop runtimes.

### 7.6. Edge Hardware Optimization Profile (4GB VRAM Containment)

To execute fine-tuning of 1.5B+ parameter causal language models on consumer
workstations constrained to 4 GB VRAM (e.g. NVIDIA GeForce GTX 1650), the
training suite deploys a multi-tier memory containment profile:

- **NF4 Quantization**: Encodes frozen base model parameters into 4-bit
  NormalFloat tensors, slashing baseline memory footprints to ~900 MB.
- **Activation Gradient Checkpointing**: Recomputes intermediate layer states on
  the backward pass via `gradient_checkpointing_enable(use_reentrant=False)`,
  preventing activation VRAM blowouts.
- **SDPA Execution**: Adopts native C++ Scaled Dot-Product Attention
  (`attn_implementation="sdpa"`), eliminating memory overhead from quadratic
  dense attention matrices.
- **Paged 8-bit AdamW Optimization**: Integrates
  `bitsandbytes.optim.PagedAdamW8bit`, automatically paging optimizer momentum
  and variance states across CUDA unified memory when VRAM boundaries approach
  saturation.
- **Curriculum Context Clamping**: Constrains sequence lengths to 512
  tokens with micro-batch size 1 and 16 accumulation steps for edge training.

---

### 7.6 Registry & Config Studio Control Plane, 7-Point Compatibility & Meta Dry-Run

The Model Training Suite exposes `/api/gui/registry/*`
(`training/server/routes/gui_registry.py`) for structured management of
`unified_models_v2.yaml`, `config.yaml`
(`training/config/suite_config_schema.py`),
and `presets.yaml` (`training/config/presets_schema.py`):

- **7-Point Model-Dataset Compatibility & Zero-VRAM Dry-Run
  (`training/services/registry_validator.py`)**: Validates Draft 2020-12 JSON
  Schema compliance, `class_names` lockstep, `validation_suite.primary_metric`
  membership, cross-registry task compatibility (including Forex pair and
  timeframe subsets), dataclass `kwargs` introspection (`NAFNetConfig`), and
  instantiates PyTorch architectures under `with torch.device("meta"):` to
  compute exact `parameters_m` and FP32 weight footprints with zero VRAM and
  zero pretrained weight downloads.
- **Comment-Preserving Patching & Registry-Only Deletion
  (`training/config/yaml_patcher.py`)**: Updates `unified_models_v2.yaml`
  (synchronizing `_registry_metadata.models_count`), `config.yaml` scalar
  leaves, and `presets.yaml` atomically with `.bak` backups. Deleting a model
  never touches `LemGendaryModels/` checkpoints on disk and is blocked with
  `409 Conflict` while a training job is active.

## 8. Conclusion

The LemGendary Model Training Suite provides the critical nuclear-hardened
infrastructure necessary to orchestrate, audit, and deploy high-fidelity
generative models. By integrating dynamic memory management, SOTA verification
gates, and multi-GPU distributed orchestration natively, LemGendary AI ensures
maximum hardware efficiency and an unbroken trajectory toward optimal perceptual
performance.

### 8.1. Implementation Status

- **Active**: pair-rule Monotonic Ratchet with the `RatchetViolation` guard
  (Section 2.25); bounded epoch budget with an honoured early stop (Section
  2.26); 4-pillar completion on the pre-audit governor state (Section 2.3.1);
  FID with `feature=2048` and chunks of at most two (Section 2.28); Pareto Model
  Soup service for CLI and API (Section 2.27); origin guard, closed CORS and the
  OpenAPI contract test (Section 2.29); ecosystem facts from `ecosystem.json`
  and the required GUI training verdict (Section 2.30); manifold task from
  `task_type` (Section 2.31); Stochastic Weight Averaging, off by default
  (Section 2.32); the FID re-evaluation tool (Section 2.33); omni-metric
  deficit engine and
  rank-boost escalation (Section 2.7); Soft-Spearman loss with the rank memory
  bank (Section 2.9); container targets for both shard layouts and
  deterministic mid-epoch resume (Section 2.36); byte-offset shard reads with
  the offset cache and the 16-handle pool (Section 2.37); the single quality
  score, four optimizer groups and the exact-divisor batch rule (Section
  2.38); the single task-type resolver (Section 2.39); shard-window locality
  sampling and block-wise curriculum fractions (`data.locality`,
  `window_shards: 4`, `fraction_block_size: 256`, Sections 2.37 and 2.41); the
  shipped shard offset index with the build lock and the threaded scan (Section
  2.46).
- **Known issue in past runs**: Kaggle runs before v16.9.216 saw every
  sample twice per epoch through alias paths of one manifold; fixed by the
  real-path manifold dedupe (Section 2.47).
- **Present but not active** (code exists, never invoked by the training loop):
  `SentinelGuard` (`training/hardware/sentinel.py`); `RollbackState` fields in
  `training/governance/sota.py`; the `trigger_mini_swa` flag; the hardware
  resolution caps in `config.yaml`.
- **Not implemented**: Mini-SWA with its `update_bn` rollback guard and
  Metric-Specific SWA (MS-SWA) over the per-metric vaults; the absolute
  patience limit; validation sharding.
- **Needs the owner's GPU**: the FID re-measurement of the four models with
  unverified FID history (Section 2.33).
- **Causal LLM Cross-Backend & Low-VRAM Governance (2026-12-02):**
  `GenericCausalLLM` (`models/generic_causal_llm.py`) and
  `training/context_resume.py` now enforce cross-backend LoRA checkpoint
  portability (4-bit CUDA <-> BF16 TPU via `load_state_dict` key-shape
  filtering), `use_kernels=False` fallback when `triton` is absent,
  `activation_checkpointing_enable`, and automatic `ce_chunk_size=128` /
  `rec_res=384` capping on `<= 6 GiB` GPUs.
- **Epoch CSV Union-Merging & Post-Training Hardening (2026-12-03):**
  `training/telemetry/csv_merge.py` now union-merges `metrics.csv` and
  `history.csv` by column name and integer `Epoch` across schema migrations
  (`engine.py`), cloud pulls (`model_pull.py`), pre-push Hub syncs
  (`kaggle_model_sync.py`), and notebook recovery (`cells/model.py` with
  `KAGGLE_DISABLE_CACHE=true`). `core_loop.py` and `model_card.py` resolve
  `unified_models` YAML paths cleanly, `config.yaml` enables bounded
  extensions (`max_extension_epochs: 100`), `governor_setup.py` /
  `epoch_signals.py` use scale-aware `parameter_prediction` turbulence
  thresholds, and `target_audit.py` gates the production-ready verdict on
  `status == "completed"`.
- **DDP Validation Sharding, Post-Validation LR Scheduling & Forex Hardening
  (2026-12-15)**: `validate_one_epoch()` and `merge_ddp_accumulators()` now
  shard validation (including Forex) across DDP ranks and reduce scalar totals,
  10-bin calibration histograms, and strided trade series; `epoch.py` and
  `engine.py` defer `ReduceLROnPlateau.step()` until after validation;
  `run_settings/capture.py` merges `model_info.lr_schedule`; and `variations.py`
  / `train_forex_curriculum.py` persist `checkpoints/curriculum_state.json`
  and auto-reconcile completed walk-forward folds from `metrics.csv`.
- **Micro-Batch `BatchNorm` Stabilization (`epoch.py`, 2026-12-15)**:
  `_sync_batchnorm_momentum()` scales `BatchNorm1d`/`BatchNorm2d`/`BatchNorm3d`
  momentum inversely with `accumulation_steps` and freezes `BatchNorm` layers
  in `.eval()` mode whenever physical `batch_size < 64` (re-synced on
  `relieve_oom()`), preventing local 4 GB micro-batches from corrupting running
  statistics.

---

## Practical "How Do I Use" Q&A Examples

**Q: How do I train a model locally vs. on Kaggle cloud GPUs?**
A: Select any model card in **LemGendary AI Studio GUI -> Model Training** and
click **Local Training** for local GPU execution or **Cloud Training** to push
the generated Kaggle notebook (`kaggle_training/<model>_kaggle_training.ipynb`).
The `SmartTrainingGovernor` manages curriculum fraction, resolution ladder,
VRAM OOM throttling, and automatic KaggleHub checkpoint recovery.

**Q: How do I export a trained model (including INT8 ONNX for LLMs) and publish
it to Kaggle Models Hub?**
A: Click **Export Binaries** on the model card (or run `lem-train export --model
<key>`). Vision/Forex models export PyTorch `.pt`, ONNX FP32, and ONNX FP16;
LLM models (`category: llm`) also build a native KV-cache `onnxruntime-genai`
INT8 CPU bundle under `dist/kaggle/onnx_genai/` via
`lemgendary-ai-helper\.venv`.
Click **Push Model** to stage and upload all variations to Kaggle Models Hub.

**Q: How do I resume a Kaggle training run after hitting the 12-hour session
limit?**
A: Start a fresh Kaggle session and re-run the generated notebook. Recovery
automatically probes Kaggle Models Hub (`lemtreursi/<slug>/pytorch/default`),
restores `latest.pth` / `best.pth` (or `progress.pth` if mid-epoch), and resumes
from the exact epoch and governor state.

**Q: Why did the governor reduce my batch size or lock the resolution ladder?**
A: On VRAM OOM, the governor halves physical batch size and doubles gradient
accumulation to preserve the effective batch size, locking spatial resolution
jumps for 5 epochs until stability recovers. Resolution advances automatically
once SOTA targets are met or `plateau_patience` expires.

**Q: How do I update `ai_helper_lemgend` after editing my documentation?**
A: Re-generate the updated ChatML dataset (containing both unchanged docs and
new/edited docs) and continue fine-tuning from `best.pth` for 1-3 epochs with a
low learning rate. Training only on new docs causes catastrophic forgetting.

**Q: How do I regenerate Kaggle and Colab notebooks after updating training
code?**
A: Run `python -m training.notebook_generator --all` inside
`lemgendary-training-suite` (or click **Training Notebook** / **Usage Notebook**
on a model card) to synchronize all 23 model notebooks across the workspace.

**Q: What prevents `apply_due_settings` from overriding a `[RESUME CLAMP]` batch
size on 4 GB GPUs?**
A: `_resolve_rebuilt_batch` in `training/training/engine.py` caps any CLI/GUI
`batch_size` override against the governor's hardware-clamped `current_batch`,
and `_unpack_batch` (`to_device`) in `training/training/epoch.py` executes
inside the OOM `try/except` block so host-to-GPU transfer OOMs are intercepted
by `run.relieve_oom` rather than crashing the training worker.

**Q: How does the suite accelerate high-resolution LPIPS training and DDP
resumes on Kaggle T4x2 nodes?**
A: `MultiTaskLoss._perceptual_loss` in `training/losses.py` bilinear-downsamples
tensors above `256px` to `256x256` before VGG16 LPIPS (cutting LPIPS FLOPs by
4x at `512px` while keeping validation LPIPS at full resolution), both
`losses.py` and `val_metrics.py` serialize VGG16 downloads with a DDP rank-0
`torch.distributed.barrier()`, and `context_resume.py` allows `mirnet_exposure`
to scale a clamped checkpoint batch up to `min(batch_size, hw_safe_batch)`.

**Q: How are `.data` directory shards, YOLO progress checkpoints, and Kaggle
Hub 404 pulls hardened?**
A: `ensure_unpacked_directory_dataset()` in `training/data/directory_shards.py`
unpacks `.data` shards in parallel using native `tar -xf` on Linux/Kaggle (with
a single-pass streaming `tarfile` fallback and cached `mkdir`). In
`training/governance/yolo_callbacks.py`, `make_progress_checkpoint_hook()`
guards `trainer.metrics is None` during epoch 1 and advances the interval timer
before `save_model()` so failures back off cleanly. `kaggle_model_sync.py` and
`job_kaggle_sync.py` fail fast on HTTP 404 unpublished variations instead of
retrying 3x, and `forex_predictor.evaluation.min_confidence` is set to `0.35`
in `unified_models_v2.yaml` so Fold 5 directional logits emit trade metrics.

**Q: How do universal resume flags, per-head `head_metrics.csv` diagnostics,
and superset CSV merges work?**
A: `training/checkpoint/recovery.py` exposes `is_resume_from_best()`
(`LEM_RESUME_FROM_BEST=1`) and `is_fresh_start()` (`LEM_FRESH_START=1`) across
every model family (Vision, Restoration, Forex, LLM, YOLOv8n, and
ShooterAgentGRU). Multi-headed models log per-head diagnostics to
`head_metrics.csv` and auto-nudge lagging heads (`ShooterRLGovernor` adjusts
`move_ent_scale`/`move_lr_mult`/`fire_ent_scale`/`dash_ent_scale`/`aim_norm_reg`
and `MultiTaskRestorer` raises `router_balance_temp = 2.0` when
`ActiveHeads < 6` or `RouterEntropy < 1.2`). `csv_merge._resolve_headers()`
adopts superset donor headers so `kaggle_pull` preserves newly added columns.

**Q: How does the Two-Phase Delayed Perceptual (LPIPS) Training Gate work?**
A: `CombinedLoss.perceptual_active` (`training/losses.py`) and
`update_perceptual_gate()` govern all models with LPIPS and FID targets.
During Phase 1 (early/mid curriculum rungs), `CombinedLoss` skips instantiating
the `138M`-param VGG16/LPIPS engine altogether (saving boot download time,
VRAM, and `~2.0x-2.5x` epoch wall-time while validation still measures LPIPS
and FID every epoch). Phase 2 lazily loads VGG16 via
`ensure_perceptual_engine()` once `gov.curriculum.res_ladder` reaches the top
resolution rung (`>= 75%` data) or `>= 90%` of its PSNR SOTA target.

**Q: How does the YOLO Governor guard against forgetting and overfitting?**
A: `RungAdvanceMonitor._check_forgetting()`
(`training/governance/yolo_callbacks.py`) tracks per-class best `AP50` and
dampens optimizer LR by `0.7x` (3-epoch cooldown) if any strong class
(`>= 0.50`) drops `>= 0.06`. On the final 100% data stage,
`_check_overfitting()` dampens LR by `0.5x` instead of aborting, and
`_apply_map50_boost()` (`yolo_run.py`) raises `cls=0.85` and
`weight_decay=0.00075` when Precision lags SOTA by `>= 0.04`.

**Q: How are `shooter_agent_gru` and `lemnet_admiral` wired into the GUI and
governors?**
A: `ShooterRLGovernor` (`training/rl/shooter_governor.py`) defaults to the S2
profile (`lr=1e-4`, `min_lr=1e-5`, `target_kl=0.03`, `n_envs=12`,
`rollout_steps=1536`, `use_per_role_adv_norm=True`), supports optional
`stage5_wingmen` (`--include-wingmen`), and enforces `record_eval_dod()` /
`all_dod_met()`. `AdmiralRLGovernor` (`training/rl/admiral_governor.py`) runs
a 4-stage curriculum for `lemnet_admiral` (`0.5575M` total: Buyer `0.1648M` +
Commander `0.3927M`). Both are registered in `models/factory.py` and
`unified_models_v2.yaml`, dispatched via `TrainingService`, and surfaced in
`gui_model_stats.py` (`damage_per_round`, `budget_saved_pct`, `BuyerEntropy`,
`CommanderEntropy`, wingmen and Admiral role readiness).
