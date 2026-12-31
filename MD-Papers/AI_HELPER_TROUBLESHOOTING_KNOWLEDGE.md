# LemGendary AI Studio GUI: AI Helper Troubleshooting Knowledge Base

## Category 02 GUIDE | LemGendary AI Documentation Hub

> Structured diagnostics, historical failure modes, root-cause analyses, and
> mitigation playbooks for the LemGendary AI ecosystem.

**Version**: `v16.9.231-STABLE` · **Runtime Baseline**: `v16.9.254-STABLE` ·
**Last Reviewed / Verified**: 2026-11-26 · **Status**: Canonical

---

## Table of Contents

- [1. Diagnostic Schema & Epistemic Standards](#1-diagnostic-schema--epistemic-standards)
- [2. AI-Helper Knowledge Contract & Conflict Resolution Protocol](#2-ai-helper-knowledge-contract--conflict-resolution-protocol)
  - [2.1 Authority Hierarchy & Resolution Protocol](#21-authority-hierarchy--resolution-protocol)
  - [2.2 Mandatory Citation Policy](#22-mandatory-citation-policy)
  - [2.3 3-Stage Diagnostic Intake Protocol](#23-3-stage-diagnostic-intake-protocol)
  - [2.4 Explicit Admission Bound](#24-explicit-admission-bound)
- [3. Core Diagnostic Scenarios](#3-core-diagnostic-scenarios)
  - [Scenario 01: Low GPU Utilization and Dataloader Starvation `[PROBABLE]`](#scenario-01-low-gpu-utilization-and-dataloader-starvation-probable)
  - [Scenario 02: NaN Instability in Mixed Precision (AMP FP16) `[CONFIRMED]`](#scenario-02-nan-instability-in-mixed-precision-amp-fp16-confirmed)
  - [Scenario 03: Scheduler Double-Stepping & Premature LR Decay `[PROBABLE]`](#scenario-03-scheduler-double-stepping--premature-lr-decay-probable)
  - [Scenario 04: Sentinel and Scheduler Desynchronization `[PROBABLE]`](#scenario-04-sentinel-and-scheduler-desynchronization-probable)
  - [Scenario 05: Infinite Plateau Loop in Validation Governor `[PROBABLE]`](#scenario-05-infinite-plateau-loop-in-validation-governor-probable)
  - [Scenario 06: Pearson & Spearman Matrix Singularities `[CONFIRMED]`](#scenario-06-pearson--spearman-matrix-singularities-confirmed)
  - [Scenario 07: Power-Loss Checkpoint Recovery `[CONFIRMED]`](#scenario-07-power-loss-checkpoint-recovery-confirmed)
  - [Scenario 08: Runway Bloat in Escalation `[PROBABLE]`](#scenario-08-runway-bloat-during-spatial-resolution-escalation-probable)
  - [Scenario 09: Hardlink vs. Perceptual Deduplication Conflicts `[PROBABLE]`](#scenario-09-hardlink-vs-perceptual-deduplication-conflicts-probable)
  - [Scenario 10: Raw vs Compiled Path Confusion `[CONFIRMED]`](#scenario-10-raw-dataset-vs-compiled-manifold-path-confusion-confirmed)
  - [Scenario 11: Loss Plateau Stagnation `[ILLUSTRATIVE]`](#scenario-11-ambiguous-loss-plateau--validation-stagnation-illustrative)
  - [Scenario 12: Pipeline Step 7 Visual Hang in `RUNNING` State `[CONFIRMED]`](#scenario-12-pipeline-step-7-visual-hang-in-running-state-confirmed)
  - [Scenario 13: OpenCV Collision & Health False Alarms `[CONFIRMED]`](#scenario-13-opencv-collision--health-false-alarms-confirmed)
  - [Scenario 14: `streaming` Cloud SDK Locks `[CONFIRMED]`](#scenario-14-mosaicml-streaming-cloud-sdk-dependency-locks-confirmed)
  - [Scenario 15: MDS Manifold Migration & Queue Source Status `[CONFIRMED]`](#scenario-15-mds-manifold-migration--queue-source-status-confirmed)
  - [Scenario 16: Docs Suite Drift & Workspace Root [CONFIRMED]](#scenario-16-docs-suite-drift--workspace-root-confirmed)
  - [Scenario 17: Screen Capture Desktop Leakage Guard [CONFIRMED]](#scenario-17-screen-capture-desktop-leakage-guard-confirmed)
  - [Scenario 18: SOTA Chart Scale Distortion [CONFIRMED]](#scenario-18-multi-metric-sota-training-chart-scale-distortion-confirmed)
  - [Scenario 19: Slim Virtual Environments Lacking Pip [CONFIRMED]](#scenario-19-slim-virtual-environments-lacking-pip-confirmed)
  - [Scenario 20: LitData S3 Unpinned boto3 Dependency Deadlock [CONFIRMED]](#scenario-20-litdata-s3-unpinned-boto3-dependency-deadlock-confirmed)
  - [Scenario 21: Ultralytics Contrib OpenCV Failure [CONFIRMED]](#scenario-21-ultralytics-metadata-check-failure-with-contrib-opencv-confirmed)
  - [Scenario 22: MediaPipe NumPy 2.x Corruption [CONFIRMED]](#scenario-22-mediapipe-non-contiguous-numpy-2x-memory-slice-corruption-confirmed)
  - [Scenario 23: Python 3.14 forkserver Deadlocks `[CONFIRMED]`](#scenario-23-python-314-forkserver-multiprocessing-signal-deadlocks-confirmed)
  - [Scenario 24: `FrozenSettingsChanged` & Port 8150 Drift
    `[CONFIRMED]`](#scenario-24-frozensettingschanged--port-8150-drift-confirmed)

---

## 1. Diagnostic Schema & Epistemic Standards

Every troubleshooting scenario in this knowledge base conforms strictly to the
canonical 3-stage diagnostic structure and 6-attribute diagnostic schema:

- **`symptom`**: The observable failure state, error message, or telemetry
  anomaly.
- **`context`**: Operational environment, active model architecture, dataset
  container, hardware footprint, and active resolution rung.
- **`Stage 1: Initial Triage (Safe Checks)`**: Safe, non-destructive checks
  based strictly on observable symptoms without modifying runtime configuration.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**: Mechanistic
  hypotheses ranked by likelihood, accompanied by explicit requests for the
  missing telemetry needed to discriminate between candidate root causes.
- **`Stage 3: Bounded Remediation (Prerequisite-Checked Fixes)`**: Concrete,
  deterministic mitigations recommended only when telemetry evidence and
  prerequisite validation checks confirm the root cause.
- **`epistemic_status`**: Standardized certainty qualification: `[CONFIRMED]`
  (deterministic proof), `[PROBABLE]` (strongly supported by telemetry), or
  `[ILLUSTRATIVE]` (hypothesis requiring further empirical evidence).

---

## 2. AI-Helper Knowledge Contract & Conflict Resolution Protocol

To guarantee reliable assistant behavior, source attribution, and deterministic
failure resolution, the AI Helper operates under four strict operational
contracts:

### 2.1 Authority Hierarchy & Resolution Protocol

When resolving ambiguous or conflicting instructions, the AI Helper evaluates
sources strictly in descending order of precedence:

1. **Tier 1 (Supreme Ground Truth)**: Active in-process code manifests
   (`unified_models_v2.yaml`, `unified_data.yaml`) and sidecar OpenAPI
   specifications (`http://127.0.0.1:8000/openapi.json`,
   `http://127.0.0.1:8150/openapi.json`, `http://127.0.0.1:8200/openapi.json`).
2. **Tier 2 (Operational Manuals)**: Master API Reference
   ([`MANUAL_API.md`](./MANUAL_API.md)), Master CLI Manual
   ([`MANUAL_CLI.md`](./MANUAL_CLI.md)), Desktop GUI Operator Manual
   ([`MANUAL_AI_STUDIO_GUI.md`](./MANUAL_AI_STUDIO_GUI.md)), and Ecosystem
   Architecture ([`ECOSYSTEM_ARCHITECTURE.md`](./ECOSYSTEM_ARCHITECTURE.md)).
3. **Tier 3 (Architectural Whitepapers)**: Model whitepapers
   (`PAPER_LEMGENDARY_*.md`, `PAPER_NIMA_*.md`).
4. **Tier 4 (Diagnostic Playbooks)**: Troubleshooting knowledge base
   (`AI_HELPER_TROUBLESHOOTING_KNOWLEDGE.md`).

### 2.2 Mandatory Citation Policy

The AI Helper must explicitly cite the authoritative document, section title,
and specific file path for every technical recommendation or procedural claim.

### 2.3 3-Stage Diagnostic Intake Protocol

Before formulating targeted diagnostic hypotheses, the AI Helper must enforce
the 3-stage protocol and request or verify the four mandatory telemetry points
from the operator:

1. **Stage 1: Initial Triage**: Offer immediate, non-destructive safety checks
   (inspecting log files, reviewing process status, verifying filesystem paths)
   without modifying training configurations.
2. **Stage 2: Targeted Diagnosis**: Verify or request the missing telemetry
   points necessary to discriminate between candidate root causes:
   - **Model & Pipeline Context**: Active model key, spatial ladder stage, and
     dataset container format.
   - **Telemetry Logs**: Traces from `metrics.csv` or `telemetry.csv` (loss
     curves, gradient norms, dataloader wait times).
   - **VRAM Allocation**: Physical VRAM allocation metrics from
     `torch.cuda.mem_get_info()` or GUI telemetry stream.
   - **Invocation Parameters**: Exact CLI command line arguments or active GUI
     configuration toggles.
3. **Stage 3: Bounded Remediation**: Recommend concrete parameter, flag, or
   structural modifications only after evidence and prerequisites justify the
   change. All diagnoses must carry an epistemic tag: `[CONFIRMED]`,
   `[PROBABLE]`, or `[ILLUSTRATIVE]`.

### 2.4 Explicit Admission Bound

If a requested behavior, obscure failure state, or ungrounded option is not
established by Tier 1-4 documentation, the AI Helper must explicitly respond:
`"UNVERIFIED IN PUBLISHED HUB: The current documentation does not establish a
single authoritative resolution for this state."` and prescribe running
`lem-env audit` or querying active REST sidecars.

---

## 3. Core Diagnostic Scenarios

### Scenario 01: Low GPU Utilization and Dataloader Starvation `[PROBABLE]`

- **`symptom`**: GPU compute utilization fluctuates wildly between 10% and 35%
  with periodic zero-utilization troughs during restoration training.
- **`context`**:
  - Model: NAFNet Deblurring / MPRNet Restoration
  - Dataset: Sharded WebDataset (.tar archives containing WebP tiles)
  - Hardware: NVIDIA GeForce GTX 1650 (4GB VRAM), SATA SSD / HDD storage
  - Active Resolution: 384px or 512px
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Verify GPU temperature and clock throttling via nvidia-smi (confirm GPU is
     not thermal throttling below 55°C).
  2. Check whether the training process is currently active or stalled on
     background file operations.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Check metrics.csv dataloader wait column and Host
    Task Manager Disk Queue depth.
  - **Ranked Candidate Causes**:
    1. Compressed WebP image decoding overhead in Python PIL workers (dataloader
       wait time > 250ms).
    2. Insufficient worker count (num_workers: 0 on disk-backed datasets).
    3. Disk I/O latency bottleneck caused by reading archives from rotational
       media.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Dataloader wait time confirmed > 200ms per iteration in
    metrics.csv.
  1. Set num_workers: 4 and enable pin_memory: true in dataloader configuration.
  2. Increase prefetch buffer factor to prefetch_factor: 2 in PyTorch
     DataLoader.
  3. If reading WebDataset from HDD, pre-compile shards onto NVMe SSD
     (--also-format webdataset).

---

### Scenario 02: NaN Instability in Mixed Precision (AMP FP16) `[CONFIRMED]`

- **`symptom`**: Training loss suddenly spikes to NaN or Inf within the first 50
  iterations; GradScaler scale collapses to zero.
- **`context`**:
  - Model: NIMA Mobile (Aesthetic) / NIMA Technical
  - Loss Function: Earth Mover's Distance (EMD) Loss with CDF integration
  - Hardware: NVIDIA Turing Architecture (GTX 1650)
  - Precision: Automatic Mixed Precision (AMP) enabled (amp=True)
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Inspect last 5 lines of metrics.csv to confirm exact step where loss
     transitioned to NaN.
  2. Confirm whether weights in the last saved checkpoint remain valid or have
     been overwritten with NaNs.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Check GradScaler scale factor history and confirm
    accelerator architecture (GTX 1650 TU117 lacks Tensor Cores).
  - **Ranked Candidate Causes**:
    1. Turing GTX 1650 FP16 half-precision underflows during Earth Mover's
       Distance cumulative distribution function (CDF) sums, causing square root
       of zero gradients to yield NaN.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: GTX 1650 hardware confirmed with EMD loss active.
  1. Set amp: false (force FP32 mode) for all Turing GTX 1650 configurations in
     unified_models_v2.yaml.
  2. Apply logit numerical clamping: torch.clamp(logits, min=-15.0, max=15.0)
     before computing softmax.
  3. Ensure emd_epsilon: 1e-4 is added inside the square root of the distance
     metric in losses/emd.py.

---

### Scenario 03: Scheduler Double-Stepping & Premature LR Decay `[PROBABLE]`

- **`symptom`**: Learning rate drops to minimum floor (eta_min) within 5 epochs
  despite a 100-epoch schedule.
- **`context`**:
  - Model: UltraZoom Super-Resolution / Hybrid UPN v2
  - Training Suite: Multi-stage curriculum with intra-fraction progression
  - Scheduler: CosineAnnealingLR combined with custom SawtoothGovernor
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Plot learning rate column in metrics.csv against epoch index.
  2. Inspect trainer logs to identify if scheduler.step() logs appear per batch
     or per epoch.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Codebase inspection of trainer.py for invocation
    frequency of scheduler.step().
  - **Ranked Candidate Causes**:
    1. scheduler.step() called inside the inner batch loop instead of the outer
       epoch boundary.
    2. SawtoothGovernor advancing scheduler epoch counter prematurely during
       intra-fraction adjustments.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Confirm whether scheduler is epoch-based (CosineAnnealingLR)
    or step-based (OneCycleLR).
  1. Restrict scheduler.step() invocation strictly to epoch boundary for
     CosineAnnealingLR.
  2. Ensure SawtoothGovernor modifies learning rate multiplier directly without
     advancing the internal scheduler epoch counter.

---

### Scenario 04: Sentinel and Scheduler Desynchronization `[PROBABLE]`

- **`symptom`**: The Sawtooth Memory Sentinel reduces batch size during an OOM
  warning, but the learning rate remains scaled for the higher batch size,
  destabilizing gradients.
- **`context`**:
  - Model: YOLOv8n Object Detection / Forex Predictor
  - Feature: Dynamic Sawtooth Governor VRAM auto-scaling
  - Hardware: GTX 1650 (4GB VRAM) approaching 95% memory allocation
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Check telemetry.csv for sudden batch size cut events (e.g. 16 -> 8).
  2. Verify gradient norm behavior immediately following the batch size change.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Inspect telemetry.csv for effective_batch_size vs
    learning_rate ratio and gradient accumulation steps.
  - **Ranked Candidate Causes**:
    1. Absence of linear learning rate scaling rule or failure to double
       gradient accumulation steps when physical batch size is halved.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Dynamic batch reduction event observed in telemetry.
  1. Implement automatic gradient accumulation doubling: when batch size is cut
     in half (16 -> 8), double gradient accumulation steps (1 -> 2).
  2. Maintain constant effective batch size: B_effective = B_physical * S_accum
     = constant.
  3. Flush CUDA cache immediately following down-scaling:
     torch.cuda.empty_cache().

---

### Scenario 05: Infinite Plateau Loop in Validation Governor `[PROBABLE]`

- **`symptom`**: Training enters an infinite loop where the learning rate decays
  to zero, early stopping triggers, but the governor endlessly restarts the
  epoch without checkpoint saving.
- **`context`**:
  - Model: NIMA Aesthetic Scorer (Mobile / EfficientNet)
  - Metric: Spearman Rank Correlation Coefficient (SRCC)
  - Feature: SOTA Adaptation Governor with Plateau Patience
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Check metrics.csv to verify if validation SRCC metric stagnates while
     epochs continue cycling.
  2. Confirm whether training is deadlocked or endlessly triggering jolt
     multipliers.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Check optimization.plateau_patience and
    optimization.absolute_patience in unified_models_v2.yaml.
  - **Ranked Candidate Causes**:
    1. Lack of an absolute patience breaker (`absolute_patience`) or plateau
       patience configured without a hard epoch termination bound.
    2. Metric delta threshold (`min_delta: 0.001`) too small relative to
       statistical metric noise on small validation sets.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Verify `plateau_patience` is configured without an active
    `absolute_patience` guard in `unified_models_v2.yaml`.
  1. Enforce hard dead-man switch `absolute_patience: 15` in
     `unified_models_v2.yaml`. The Training Governor automatically halts
     execution and preserves the authoritative `best.pth` checkpoint if global
     SOTA is not surpassed within 15 consecutive epochs.
  2. Maintain validation set size for rank correlation metrics (SRCC/PLCC) at >=
     500 samples as an empirical heuristic to prevent stochastic validation
     jitter from resetting patience counters.
  3. Implement learning rate jolt multiplier: `LR <- LR * 1.5` up to 2 times,
     followed by mandatory governor loop termination.

---

### Scenario 06: Pearson & Spearman Matrix Singularities `[CONFIRMED]`

- **`symptom`**: Correlation metric returns NaN during validation or loss
  backpropagation, halting the training process.
- **`context`**:
  - Model: NIMA Quality Assessment Suite
  - Loss / Metric: Differentiable Soft Spearman Rank or Pearson Linear
    Correlation (PLCC)
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Calculate standard deviation of model output batch: torch.std(predictions).
  2. Check if predictions collapsed to a uniform constant across the batch.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Inspect prediction variance across samples in batch.
  - **Ranked Candidate Causes**:
    1. Mode collapse during early training iterations causing standard deviation
       sigma(y) = 0 and Pearson denominator sigma(y_pred) * sigma(y_true) = 0.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Output batch variance confirmed near zero.
  1. Add numerical safety epsilon to standard deviation: sigma_safe =
     sqrt(Var(x) + 1e-8).
  2. In Soft Spearman loss, add tie-breaking noise during rank matrix inversion:
     predictions = predictions + 1e-6 * torch.randn_like(predictions).
  3. Pre-train with pure Earth Mover's Distance (EMD) loss for 5 epochs before
     introducing rank correlation objectives.

---

### Scenario 07: Power-Loss Checkpoint Recovery `[CONFIRMED]`

- **`symptom`**: System crashes or loses power during training; subsequent run
  crashes on launch with EOFError: Ran out of input or RuntimeError:
  PytorchStreamReader failed reading zip archive.
- **`context`**:
  - Model: Any of the 22 LemGendary architectures
  - File: best.pth or latest.pth
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Inspect file sizes of progress.pth, latest.pth, and best.pth in
     checkpoints/.
  2. Test checkpoint load in an isolated python shell: torch.load(path,
     map_location='cpu').
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Verify file integrity of primary and fallback
    checkpoints.
  - **Ranked Candidate Causes**:
    1. Non-atomic file write interrupted by power disruption, leaving a 0 KB or
       incomplete archive.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: latest.pth confirmed corrupted while progress.pth or
    best.pth is intact.
  1. Restore training from uncorrupted progress.pth (intra-epoch rolling
     checkpoint) or immutable best.pth.
  2. Enforce atomic write protocol: write to checkpoint.tmp.pth, flush and sync,
     then rename atomically to latest.pth (using resilient replacement with
     exponential backoff retry to prevent transient Windows OS Defender / Search
     Indexer file locks).

---

### Scenario 08: Runway Bloat During Spatial Resolution Escalation `[PROBABLE]`

- **`symptom`**: GPU runs out of memory (CUDA OOM) immediately when escalating
  from 320px to 480px or 640px along the resolution ladder.
- **`context`**:
  - Model: YOLOv8n / NAFNet / UltraZoom
  - Feature: Autonomous Spatial Resolution Ladder progression
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Confirm the exact rung boundary where OOM occurred (e.g. 320px -> 640px).
  2. Check torch.cuda.max_memory_allocated() before and after the ladder jump.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Measure peak activation memory vs available VRAM at
    the new resolution.
  - **Ranked Candidate Causes**:
    1. PyTorch CUDA caching allocator fragmentation retaining unreleased
       activation buffers from the lower resolution rung, coupled with unscaled
       batch size.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Transition to higher spatial ladder rung confirmed.
  1. Explicitly downscale batch size according to first principles: B_r =
     floor(B_0 * (R_0 / R)^2).
  2. Execute explicit garbage collection and cache emptying at the rung
     transition: del optimizer_states, activation_cache; gc.collect();
     torch.cuda.empty_cache().
  3. Re-initialize gradient scaler and data loader with new resolution tensors.

---

### Scenario 09: Hardlink vs. Perceptual Deduplication Conflicts `[PROBABLE]`

- **`symptom`**: Dataset compilation claims 0 duplicate images removed, but
  visual inspection shows hundreds of duplicate photos with minor JPEG
  re-compression.
- **`context`**:
  - Tool: LemGendary Dataset Compiler Suite
  - Module: Deduplication Engine
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Review Dataset Compiler execution command flags used during compilation in
     compiler.log.
  2. Inspect raw source images to check if metadata or byte headers differ
     across visually identical images.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Verify if --no-hash flag was passed or if hardlink
    deduplication was selected instead of perceptual hashing.
  - **Ranked Candidate Causes**:
    1. Hardlink deduplication checks byte-for-byte SHA-256 hashes on the same
       volume; re-compressed images possess different quantization tables and
       fail byte-level deduplication.
- **`Stage 3: Bounded Remediation [PROBABLE]`**:
  - *Prerequisite*: Dataset sourced from web crawl or multiple compressed
    archives.
  1. Re-compile manifold with default perceptual deduplication enabled (do NOT
     pass --no-hash).
  2. Reserve Hardlink Deduplication exclusively for local repository
     multi-directory caching where identical files reside on the same NTFS/ext4
     volume.

---

### Scenario 10: Raw Dataset vs. Compiled Manifold Path Confusion `[CONFIRMED]`

- **`symptom`**: Training script aborts with FileNotFoundError: Manifest
  'manifest.json' not found in path.
- **`context`**:
  - Tool: Training Suite CLI / GUI
  - Input: User specified raw download directory (e.g. raw_images/) as
    --dataset-path.
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Run ls or dir on the path provided to --dataset-path.
  2. Confirm whether manifest.json, shards/, or splits.json exist in that
     directory.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Verify directory layout against LemGendary Manifold
    Specification.
  - **Ranked Candidate Causes**:
    1. User provided an uncompiled raw image directory directly to the training
       suite. The training suite strictly requires a compiled manifold
       containing manifest.json and pre-split shards.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Directory lacks manifest.json.
  1. Execute Dataset Compiler first: python cli.py compile --model <model_key>
     --preset webdataset in lemgendary-datasets.
  2. Pass the compiled manifold directory path containing manifest.json to the
     training suite.

---

### Scenario 11: Ambiguous Loss Plateau & Validation Stagnation `[ILLUSTRATIVE]`

- **`symptom`**: Validation loss plateaus for 8 consecutive epochs without
  triggering early stopping or achieving target SOTA threshold.
- **`context`**:
  - Model: Hybrid MultiTask Restoration / NIMA Aesthetic
  - Epoch: Epoch 42 of 100
  - Observed Metric: Loss fluctuates within +/- 0.002 range
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Review metrics.csv without modifying parameters or stopping the run.
  2. Confirm whether training loss is also plateauing or continuing to decrease
     (check for overfitting divergence).
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Do NOT prematurely alter learning rate or change
    optimizer settings. Request gradient L2 norms from the last 50 iterations,
    current spatial ladder rung, and validation sample size.
  - **Ranked Candidate Causes**:
    1. Evidence gathering is mandatory before selecting a remediation path:
       vanishing gradients vs overfitting vs validation subset noise.
- **`Stage 3: Bounded Remediation [ILLUSTRATIVE]`**:
  - *Prerequisite*: Action is conditioned on telemetry gathered in Stage 2.
  1. If gradient norm < 1e-4: Gradient vanishing diagnosed; adjust residual
     scaling or learning rate multiplier.
  2. If training loss is dropping while validation loss creeps up: Overfitting
     diagnosed; trigger Overfitting Rescue Protocol (force-expand dataset
     fraction by +15%).
  3. If validation subset is noisy: Auto-expand validation shard to 100% full
     dataset evaluation before declaring a false plateau.

---

### Scenario 12: Pipeline Step 7 Visual Hang in `RUNNING` State `[CONFIRMED]`

- **`symptom`**: Step 7 ("Health Matrix") card in desktop GUI displays `RUNNING`
  badge indefinitely with active telemetry progress bar, even after sidecar logs
  indicate pipeline completion.
- **`context`**:
  - Tool: LemGendary AI Studio GUI (`lemgendary-ai-studio-gui`)
  - Component: Pipeline Execution View (`App.tsx`, `PipelineStepCards.tsx`)
  - Precondition: Pipeline completes with warnings (`status="warning"`) or
    errors (`status="error"`).
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Inspect terminal and sidecar logs at
     `http://127.0.0.1:8000/api/pipeline/status` to confirm backend execution
     has halted.
  2. Check browser developer console for unhandled WebSocket event exceptions.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Query `GET /api/pipeline/status` to confirm
    `is_running: false` and verify whether the last WebSocket event payload had
    `status="warning"` or `status="error"`.
  - **Ranked Candidate Causes**:
    1. Frontend WebSocket handler only triggered pipeline cleanup (`loadData()`,
       `setIsRunningPipeline(false)`) when `status === "success"`. When health
       checks emitted a warning or error, cleanup never executed and
       `isRunningPipeline` remained `true`.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Backend reports `is_running: false` while GUI card displays
    `RUNNING`.
  1. Intercept all terminal statuses (`"success"`, `"warning"`, `"error"`) in
     `src/App.tsx` WebSocket listener.
  2. Guard `isStepRunning` evaluation in `src/components/PipelineStepCards.tsx`
     with `isLatestCompleted` check.
  3. Enforce a 1,500 ms safety polling reconciliation via
     `GET /api/pipeline/status` to guarantee recovery from missed WebSocket
     frames.

---

### Scenario 13: OpenCV Collision & Health False Alarms `[CONFIRMED]`

- **`symptom`**: Pipeline Step 7 reports `Ecosystem healthy status: False` and
  lists `opencv-python` as a missing package for `lemgendary-datasets`, even
  though `opencv-contrib-python` is installed.
- **`context`**:
  - Tool: LemGendary Environment Manager (`lemgendary-env-manager`)
  - Subsystem: Health Checker (`env_manager/health_checker.py`)
  - Trigger: Step 4 package normalization uninstalls redundant OpenCV variants.
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Run `python -m pip list` in the affected virtual environment
     (`lemgendary-datasets/.venv`).
  2. Check if `opencv-contrib-python` or `opencv-python` is present in the
     installed package list.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Inspect `requirements-datasets.txt` and
    `health_checker.py` audit output.
  - **Ranked Candidate Causes**:
    1. Dual declaration: `requirements-datasets.txt` declared both
       `opencv-contrib-python` and `opencv-python`. Normalization removed
       `opencv-python` to prevent `cv2` binary collision, causing
       `health_checker.py` exact-match comparison to report
       `missing_packages: ['opencv-python']`.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Virtual environment has `opencv-contrib-python` installed.
  1. Remove redundant `opencv-python` declaration from all `requirements*.txt`
     files, retaining `opencv-contrib-python` as the single canonical OpenCV
     distribution.
  2. Implement `_OPENCV_VARIANTS_NORMALIZED` equivalence set in
     `health_checker.py` so any installed OpenCV variant satisfies requirements
     for any other variant.

---

### Scenario 14: `mosaicml-streaming` Cloud SDK Dependency Locks `[CONFIRMED]`

- **`symptom`**: Pip audit reports 7+ blocked package updates in
  `lemgendary-datasets`, locking `numpy<2.2.0`, `transformers<5.0.0`,
  `google-cloud-storage<3.3.0`, `paramiko<4`, and `xxhash<4`.
- **`context`**:
  - Tool: LemGendary Environment Manager & Dataset Compiler
  - Component: Dependency Resolver (`env_manager/dependency_resolver.py`)
  - Root Package: `mosaicml-streaming` v0.13.0
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Run `pip show streaming` to inspect metadata constraints.
  2. Review `install_requires` in `streaming` wheel for hardcoded upper bounds.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Verify whether active manifolds strictly require MDS
    format or can read native WebDataset / LitData containers.
  - **Ranked Candidate Causes**:
    1. `mosaicml-streaming` bundles legacy cloud SDKs (`oci`,
       `azure-storage-blob`, `google-cloud-storage`) into its mandatory
       dependencies, imposing ecosystem-wide version locks on NumPy and
       Transformers.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Datasets can be served via WebDataset or LitData streaming
    engines.
  1. Uninstall `mosaicml-streaming` and remove it from all `requirements*.txt`
     manifests.
  2. Standardize on **Lightning AI LitData** (`litdata>=0.2.0`) and
     **WebDataset** (`webdataset==1.0.2`) as canonical streaming primitives.
  3. Re-run dependency audit (`lem-env audit`) to confirm blocked package count
     drops.

---

### Scenario 15: MDS Manifold Migration & Queue Source Status `[CONFIRMED]`

- **`symptom`**: `python tools/modernization_queue.py --list` reports
  `MISSING SOURCE` for manifolds whose source data exists exclusively in legacy
  `.mds.zstd` shards (`mds/train/`, `mds/val/`).
- **`context`**:
  - Tool: LemGendary Dataset Compiler Suite Modernization Queue
    (`tools/modernization_queue.py`)
  - Target Manifolds: `LemGendizedClassificationMaster`,
    `LemGendizedMultitaskRestorationPro`
  - Format Transition: MDS (`.mds.zstd`) to WebDataset (`.data`)
- **`Stage 1: Initial Triage (Safe Checks)`**:
  1. Check disk contents of target manifold folder with `dir /s /b mds` or
     `ls -l mds/`.
  2. Confirm presence of `index.json` and `shard.*.mds.zstd` files in split
     directories.
- **`Stage 2: Targeted Diagnosis (Telemetry Verification)`**:
  - **Required Telemetry**: Verify whether `shards/` or raw image folders exist
    alongside `mds/`.
  - **Ranked Candidate Causes**:
    1. `modernization_queue.py` only inspected raw directories (`images/`) and
       zip archives (`*.zip`) when evaluating source availability. Manifolds
       containing only `mds/` were flagged as `MISSING SOURCE` despite
       containing valid shard assets.
- **`Stage 3: Bounded Remediation [CONFIRMED]`**:
  - *Prerequisite*: Manifold directory contains `mds/` with valid `index.json`.
  1. Extend `load_queue_manifest()` in `modernization_queue.py` to identify
     `has_mds_flag` and designate status as `MDS MIGRATION READY`.
  2. Implement `transcode_mds_to_webdataset()` using streaming `zstandard`
     decompression to slice row records into WebDataset `.data` archives.
  3. Validate output shard sample count against `index.json` before purging
     legacy `mds/` files.

### Scenario 16: Docs Suite Drift & Workspace Root [CONFIRMED]

- **`symptom`**: lem-env docs-audit fails with missing sibling manifests.
- **`context`**: lemgendary-env-manager docs_audit subsystem.
- **`remediation`**: Ensure dynamic workspace root discovery and run
  `lem-env docs-audit --root lemgendary-docs`.

### Scenario 17: Screen Capture Desktop Leakage Guard [CONFIRMED]

- **`symptom`**: Full desktop or background monitors accidentally captured.
- **`context`**: `lemgendary-env-manager` screen_capture module.
- **`remediation`**: Enforce HWND clamping using Win32 `PrintWindow`.

### Scenario 18: Multi-Metric SOTA Training Chart Scale Distortion [CONFIRMED]

- **`symptom`**: Large metrics compress small metrics, or opposing polarities.
- **`context`**: `lemgendary-env-manager` chart_builder module.
- **`remediation`**: Split subplots by metric optimization polarity with
  SOTA target reference lines.

### Scenario 19: Slim Virtual Environments Lacking Pip [CONFIRMED]

- **`symptom`**: `python -m pip` fails or raises `No module named pip` in slim
  virtual environments created via `uv venv`.
- **`context`**: `lemgendary-env-manager` environment management pipeline.
- **`remediation`**: Execute package operations via native `uv pip` directly
  (`uv pip <args> --python <path_to_interpreter>`), removing any hard
  requirement for `pip` or `ensurepip` inside target virtual environments.

### Scenario 20: LitData S3 Unpinned boto3 Dependency Deadlock [CONFIRMED]

- **`symptom`**: Package resolution backtracks to 2014 `boto3==0.0.3` and
  `botocore==0.76.0`, locking ancient `six==1.7.3` and `bcdoc==0.12.2`.
- **`context`**: `lemgendary-datasets` and `lemgendary-training-suite`
  manifests.
- **`remediation`**: Explicitly pin modern AWS SDK dependencies
  (`boto3==1.44.11`, `botocore==1.44.11`, `jmespath==1.1.0`, and
  `six==1.17.0`) in all requirements manifests and uninstall legacy `bcdoc`.

### Scenario 21: Ultralytics Metadata Check Failure with Contrib OpenCV [CONFIRMED]

- **`symptom`**: `pip check` fails with `ultralytics requires opencv-python,
  which is not installed` when only `opencv-contrib-python` is present.
- **`context`**: `lemgendary-datasets` package installation and verification.
- **`remediation`**: Install `opencv-python==5.1.0.95` alongside
  `opencv-contrib-python==5.1.0.95` so that both `ultralytics` metadata checks
  pass and MediaPipe contrib modules remain available.

### Scenario 22: MediaPipe Non-Contiguous NumPy 2.x Memory Slice Corruption [CONFIRMED]

- **`symptom`**: MediaPipe facial landmark or face detection produces random
  ctypes memory corruption or segmentation faults under NumPy 2.x.
- **`context`**: `lemgendary-datasets/models/detection.py` image loading.
- **`remediation`**: Wrap loaded image arrays in `np.ascontiguousarray(...)`
  before passing tensor buffers to MediaPipe ctypes bindings.

### Scenario 23: Python 3.14 forkserver Multiprocessing Signal Deadlocks [CONFIRMED]

- **`symptom`**: DataLoader worker processes hang indefinitely or deadlock on
  `SemLock` cross-context pickling upon training interruption.
- **`context`**: `lemgendary-training-suite` `training/data/workers.py`.
- **`remediation`**: Configure deterministic `forkserver` on POSIX and `spawn`
  on Windows, setting `signal.SIG_IGN` on `SIGINT` (leaving teardown to the
  parent loop) and `signal.SIG_DFL` on `SIGTERM`.

### Scenario 24: `FrozenSettingsChanged` & Port 8150 Drift [CONFIRMED]

- **`symptom`**: Resuming a local or Kaggle training run fails immediately with
  `FrozenSettingsChanged`, displaying the `train-frozen-refusal` panel in AI
  Studio GUI (`v2.10.82`), or Dataset Compiler health probes fail against a
  stale port `8100` instead of `8150`.
- **`context`**: `lemgendary-training-suite` frozen run-settings guard,
  `lemgendary-ai-studio-gui` (`tab-training`, `tab-cloud`), and
  `lemgendary-env-manager/ecosystem/ecosystem.json` port SSOT (`8000`
  Environment Manager, `8150` Dataset Compiler Suite, `8200` Model Training
  Suite).
- **`remediation`**:
  1. For `FrozenSettingsChanged`: Inspect `train-frozen-refusal-changes` to
     compare old vs. new canonical JSON values. Either revert the modified
     training setting or explicitly enable
     `train-input-override-frozen-{model_key}`
     (local) / `kaggle-override-frozen-checkbox` (Kaggle) before relaunching,
     then dismiss via `train-btn-frozen-refusal-dismiss`.
  2. For port `8150` drift: Run `lem-env probe` and `lem-env validate` to verify
     the Dataset Compiler sidecar is bound to `127.0.0.1:8150`, and update any
     stale client or script references from `8100` to `8150`.

### 3.16 Registry & Config Studio Validation, Probing & Delete Conflicts

- **`scenario_id`**: `REGISTRY_STUDIO_CONFLICT_OR_MISMATCH`
- **`symptoms`**:
  - `409 Conflict` when deleting a dataset, model, or preset in `#tab-registry`.
  - `auth_missing` or `forbidden` badge on **Check All Source Links** (`POST
    /api/gui/registry/probe-sources`).
  - Compatibility error on **Dry-Run & Validate Compatibility** (e.g.,
    `NIMA_Model` paired with a `restoration` dataset).
  - `404 Not Found` when requesting `requirements-*.txt` or `runtime_env.yaml`
    from `/api/manifests/*`.
- **`remediation`**:
  1. For `409 Conflict` on delete: Remove the dataset reference from dependent
     models in `unified_models_v2.yaml`, wait for active compile/training jobs
     to finish, or switch `default_preset` before deleting a preset.
  2. For source probe `auth_missing` / `forbidden`: Save valid credentials in
     **Config & Secrets** (`sidebar-btn-config`) and accept Kaggle dataset
     competition/terms if required.
  3. For model-dataset task mismatch: Select a dataset whose `task` matches the
     architecture's compatible task family (or update Forex `pairs` and
     `timeframe_rungs` to be subsets of the dataset).
  4. For `requirements*` / `runtime_env.yaml` `404`: Manage dependency and
     runtime manifests via `lem-env sync` / `lem-env update` in the CLI.

### Scenario 25: Recurrent PPO Negative Loss, Entropy Floor & Horizon Scaling `[CONFIRMED]`

- **`symptom`**: Operator observes negative `Loss` (`-1.1` to `+1.9`),
  negative `MeanReward` on `stage4_skynet:admiral`, or asks why `PolicyEntropy`
  is `>= 0.15` while untrained entropy starts at `2.885` and `MeanEpisodeReward`
  target is calibrated to `18.0` per 512 steps.
- **`context`**: `lemgendary-training-suite` `training/rl/shooter_ppo.py`,
  `training/rl/shooter_governor.py`, `training/rl/train_shooter.py`.
- **`remediation`**:
  1. **Negative PPO Loss is normal**: PPO minimizes
     `-policy_surrogate + value_loss - entropy_bonus`, so negative values occur
     whenever the policy improves or entropy bonus exceeds value loss.
  2. **Policy Entropy is a collapse floor**: `2.89` (`ln(9)+ln(2)`) is maximum
     random entropy; entropy naturally decreases toward `0.5-1.5` as the agent
     learns, and `>= 0.15` guards against deterministic corner-lock collapse.
  3. **Horizon Normalization**: `ShooterRLGovernor` scales rollouts across
     `optimization.horizon_ladder` (`512 -> 1024 -> 2048` steps) and normalizes
     `MeanEpisodeReward` to reward per 512 steps so the `18.0` SOTA bar stays
     comparable across horizons.
  4. **Per-Stage Mastery**: `stage_bests` ensures `stage2_defensive` and
     `stage3_endless` reach mastery before unlocking `stage4_skynet:admiral`
     (whose inverted rewards naturally start negative and climb as it adapts).

### Scenario 26: Forex Expanding Walk-Forward Fold Skipping & Fold 5 OOM `[CONFIRMED]`

- **`symptom`**: Kaggle `forex_predictor` jumps through Folds 1-4 after 1-2
  epochs each or hits SIGKILL host RAM OOM on Fold 5 (`20.7M` samples).
- **`context`**: `lemgendary-training-suite`
  `training/train_forex_curriculum.py`, `training/data/loaders.py`,
  `training/data/forex_cv.py`.
- **`remediation`**:
  1. Expanding walk-forward Fold 5 already includes 100% of Folds 1-4 data
     (2019-2023), so training on Fold 5 does not lose prior years.
  2. `_reset_cross_fold_plateau()` resets carried-over `best_val_loss` and
     plateau counters on fold transitions, and `_execute_fold()` enforces a
     5-epoch minimum floor before marking a fold `completed: true`.
  3. `_guard_host_ram_workers()` clamps Forex `DataLoader` workers to `0` when
     `per_rank_gb < 32.0`, and `PurgedWalkForwardCV` uses zero-copy `range()`.

### Scenario 27: YOLOv8n Multi-GPU DDP NCCL Deadlock on Kaggle `[CONFIRMED]`

- **`symptom`**: Kaggle 2x T4 `yolov8n` run finishes scanning 135k labels after
  ~1h45m, then hangs with `CPU: 2%`, `GPU 0: 0%`, `GPU 1: 100% (245 MiB)`.
- **`context`**: `lemgendary-training-suite` `training/governance/yolo_run.py`.
- **`remediation`**: Set `TORCH_NCCL_HEARTBEAT_TIMEOUT_SEC=10800`,
  `NCCL_TIMEOUT=10800`, `TORCH_NCCL_ASYNC_ERROR_HANDLING=1`, and
  `TORCH_NCCL_ENABLE_MONITORING=0` before multi-GPU `model.train()` so Rank 1
  never times out or spin-locks during Rank 0's read-only label scan.

### Scenario 28: YOLOv8n FP32 `multi_scale` OOM & Ignored `lr0` `[CONFIRMED]`

- **`symptom`**: Kaggle 2x T4 FP32 `yolov8n` run OOMs at `Size 1120` with
  `batch=32`, and Ultralytics logs `optimizer=auto found, ignoring lr0=0.0015`.
- **`context`**: `lemgendary-training-suite` `training/governance/yolo_run.py`.
- **`remediation`**: Guard `multi_scale=True` behind `amp=True` or
  `vram_gb >= 24.0`, and explicitly set `optimizer="SGD"` whenever
  `[MAP50 BOOST]` sets `lr0=0.0015`.

### Scenario 29: `kaggle_pull` CSV Columns & `ema` Epoch `[CONFIRMED]`

- **`symptom`**: `kaggle_pull` logs `Cannot read the epoch of best.pth` on
  Ultralytics checkpoints, or drops newly added `metrics.csv` columns
  (`Precision`, `Recall`, `F1`, `Tightness`) during merge.
- **`context`**: `training/utils/model_payload.py`,
  `training/telemetry/csv_merge.py`.
- **`remediation`**: Check both `"model"` and `"ema"` (preserving `raw=obj`)
  in `model_payload_of()`, and adopt superset donor headers in
  `csv_merge._resolve_headers()`.

### Scenario 30: Stage 1 Wingmen BC Closed-Loop Collapse `[CONFIRMED]`

- **`symptom`**: Wingmen behavioral cloning reaches low offline loss but
  collapses to passive or non-firing behavior in closed-loop evaluation.
- **`context`**: `training/rl/wingmen_pipeline.py`.
- **`remediation`**: Unroll episodes with truncated-BPTT (`seq_len=64`)
  carrying `h_out.detach()` instead of `T=1, h_in=0`, and use
  `_compute_bc_fire_mask()` so `ego[8] <= 1e-6` cooldown frames do not drop
  `87-99%` of positive `fire=1` labels. Cap per-role BCE `pos_weight` at
  `max_weight=4.0`.

### Scenario 31: `lemnet_admiral` Registry Schema Rejection `[CONFIRMED]`

- **`symptom`**: `test_model_registry.py` fails JSON schema validation on
  `unified_models_v2.yaml` when `lemnet_admiral.status` is `INITIALIZING`.
- **`context`**: `lemgendary-training-suite/unified_models_v2.yaml`.
- **`remediation`**: Use canonical enum status `DATASET_READY` for wired,
  smoke-tested models awaiting their first full production training run.

### Scenario 32: Admiral `eval_admiral()` Zero Rewards on Rules-vs-Rules `[CONFIRMED]`

- **`symptom`**: `eval_admiral()` logs `0.0` rewards when both Buyer and
  Commander use `pilot="rules"`.
- **`context`**: `training/rl/admiral_ppo.py`.
- **`remediation`**: When `env.reset()` returns `turn == "over"`, read the
  terminal `rewards` and `info` directly from `reset()` before exiting.
