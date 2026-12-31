# LemGendary Ecosystem: Master Configuration Files Reference Manual

## Category 03 MANUALS | LemGendary AI Documentation Hub

**Author**: Lem Treursic · **Version**: `v16.9.254-STABLE` · **Last audited**:
2026-11-29 · **Status**: Canonical

---

## Table of Contents

- [1. Executive Overview & Governance Rules](#1-executive-overview--governance-rules)
- [2. Architectural Configuration Hierarchy](#2-architectural-configuration-hierarchy)
- [3. Global Training Suite Configuration (config.yaml)](#3-global-training-suite-configuration-configyaml)
  - [3.1 Identity & Global Pointers](#31-identity--global-pointers)
  - [3.2 Hardware Profiles & Allocation (hardware)](#32-hardware-profiles--allocation-hardware)
  - [3.3 Sawtooth VRAM Governor & Dynamic Manifold (governor)](#33-sawtooth-vram-governor--dynamic-manifold-governor)
  - [3.4 Cloud Session & Deadline Management (kaggle_session)](#34-cloud-session--deadline-management-kaggle_session)
  - [3.5 Fleet Synchronization & Distributed Backup (fleet)](#35-fleet-synchronization--distributed-backup-fleet)
  - [3.6 Path Governance (paths)](#36-path-governance-paths)
  - [3.7 Runtime Fallbacks (defaults)](#37-runtime-fallbacks-defaults)
  - [3.8 Epoch Budget Governance (training_budget)](#38-epoch-budget-governance-training_budget)
  - [3.9 Stochastic Weight Averaging (swa)](#39-stochastic-weight-averaging-swa)
  - [3.10 Shard Locality & Streaming Sampler (data.locality)](#310-shard-locality--streaming-sampler-datalocality)
  - [3.11 Execution Matrix & Suffix Routing (execution)](#311-execution-matrix--suffix-routing-execution)
- [4. Model Architecture Registry (unified_models_v2.yaml)](#4-model-architecture-registry-unified_models_v2yaml)
  - [4.1 Model Identity & Metadata](#41-model-identity--metadata)
  - [4.2 Factory Architecture & Constructor kwargs](#42-factory-architecture--constructor-kwargs)
  - [4.3 Dataset Binding & Task Compatibility](#43-dataset-binding--task-compatibility)
  - [4.4 Optimizer, Scheduler & Precision Policies](#44-optimizer-scheduler--precision-policies)
  - [4.5 Benchmark Targets (sota_targets) & Ratchet Metrics](#45-benchmark-targets-sota_targets--ratchet-metrics)
  - [4.6 Compilation Export & Checkpoint Policies](#46-compilation-export--checkpoint-policies)
  - [4.7 Cloud Hub & Kaggle Accelerator Metadata](#47-cloud-hub--kaggle-accelerator-metadata)
- [5. Dataset Compilation Registry (unified_data.yaml)](#5-dataset-compilation-registry-unified_datayaml)
  - [5.1 Dataset Identity, Metadata & Provenance](#51-dataset-identity-metadata--provenance)
  - [5.2 Acquisition Modes & Upstream References (refs)](#52-acquisition-modes--upstream-references-refs)
  - [5.3 Container Formats, Sharding & Modernization](#53-container-formats-sharding--modernization)
  - [5.4 Labeling, Vetting & Degradation Pipelines](#54-labeling-vetting--degradation-pipelines)
  - [5.5 Domain-Specific Configurations (Forex, LLM, Vision)](#55-domain-specific-configurations-forex-llm-vision)
- [6. GUI Registry Studio Integration](#6-gui-registry-studio-integration)
- [7. Audit, Verification & Invariant Enforcement](#7-audit-verification--invariant-enforcement)
- [8. Version History & Changelog](#8-version-history--changelog)

---

## 1. Executive Overview & Governance Rules

The LemGendary AI Ecosystem utilizes three canonical YAML configuration
artifacts to govern all aspects of data compilation, neural architecture
instantiations, hardware acceleration, and training lifecycle governance:

1. `config.yaml` located at `lemgendary-training-suite/config.yaml`: The runtime
   governor specifying hardware capabilities, VRAM limits, Sawtooth Governor
   dynamics, cloud session limits, epoch budgets, and SWA scheduling.
2. `unified_models_v2.yaml` located at
   `lemgendary-training-suite/unified_models_v2.yaml`: The architecture
   registry defining every registered model, its factory constructor, loss
   functions, optimizers, learning rate schedules, and empirical SOTA target
   thresholds.
3. `unified_data.yaml` located at `lemgendary-datasets/unified_data.yaml`: The
   dataset registry specifying source acquisitions, container formats
   (WebDataset, Parquet, JSONL), synthetic degradation regimes, and validation
   splits.

### Governance Invariants

- **No Emojis Anywhere**: Prohibited in all comments, keys, descriptions, or
  documentation.
- **Path Governance**: Absolute paths are forbidden. All paths must resolve
  relative to repository roots.
- **Round-Trip Fidelity**: YAML files must be parsed and serialized with
  comments preserved (using `ruamel.yaml` in Python and canonical AST
  representation).
- **Audit Consistency**: All models must declare empirical `sota_targets` for
  post-training auditing and ratchet progression.

---

## 2. Architectural Configuration Hierarchy

The following ASCII diagram illustrates the operational hierarchy between
configuration files, compilation engines, the Training Suite runtime, and the
GUI Studio:

```text
+-----------------------------------------------------------------------------+
|                     LemGendary AI Studio GUI (v2.10.82)                     |
|        Registry Studio: Models Registry | Datasets Registry | Suite Config   |
+-----------------------------------------------------------------------------+
         |                                   |                       |
         v                                   v                       v
+---------------------+             +-----------------+     +-----------------+
|unified_models_v2    |             |unified_data.yaml|     |   config.yaml   |
|   (24 Models SOTA)  |             |(21 Datasets)    |     |(Hardware, Gov)  |
+---------------------+             +-----------------+     +-----------------+
         |                                   |                       |
         v                                   v                       v
+---------------------+             +-----------------+              |
| models/factory.py   |             | WebDataset      |              |
| PyTorch Arcs        |             | Shard Containers|              |
+---------------------+             +-----------------+              |
         \                                   /                       |
          \                                 /                        |
           v                               v                         v
+-----------------------------------------------------------------------------+
|                    lemgendary-training-suite (lemtrain)                     |
|          Core Training Loop, Sawtooth Governor & Monotonic Ratchet          |
+-----------------------------------------------------------------------------+
```

---

## 3. Global Training Suite Configuration (config.yaml)

### 3.1 Identity & Global Pointers

- `unified_models` (string): Specifies the model registry file relative to the
  suite root. Default: `unified_models_v2.yaml`.

### 3.2 Hardware Profiles & Allocation (hardware)

- `target_device` (string): Primary accelerator backend. Allowed values:
  `cuda`, `directml`, `cpu`, `mps`, `xla`.
- `enable_expandable_segments` (boolean): Configures PyTorch CUDA memory
  allocator
  (`torch.cuda.memory._set_allocator_settings('expandable_segments:True')`)
  to combat VRAM fragmentation during large batch runs.
- `num_workers` (string or integer): Number of DataLoader worker threads.
  Accepts `auto` (managed dynamically by platform: 0 on Windows to avoid IPC
  stalls, 4 on Linux/Kaggle/Colab).
- `val_num_workers` (string or integer): DataLoader workers allocated strictly
  to validation pipelines. Accepts `auto` (0 on Windows, 1-2 on Linux).
- `pin_memory` (boolean): Pins page-locked CPU memory during tensor staging,
  accelerating host-to-device transfers over PCIe.
- `use_fp16` (boolean): Master switch enabling Automatic Mixed Precision (AMP)
  when supported by architecture and GPU compute tier.

### 3.3 Sawtooth VRAM Governor & Dynamic Manifold (governor)

- `manifold.resolution_stride` (integer): Universal spatial rung increment in
  pixels (e.g. 128px) applied during dynamic resolution progression.
- `manifold.max_resolution` (integer): Hard ceiling for spatial resolution
  during curriculum scaling (e.g. 1024px).
- `manifold.initial_fraction` (float): Fraction of dataset samples exposed at
  the initial resolution rung (typical default: 0.15).
- `manifold.fraction_increment` (float): Dataset variety expansion step size
  upon reaching plateau stability (e.g. 0.20).
- `manifold.maturity_soak` (integer): Mandatory minimum epochs spent at a
  resolution rung before evaluating advancement criteria (default: 5).
- `manifold.plateau_patience` (integer): Consecutive non-improving epochs
  triggering next curriculum advancement (default: 6).
- `emergency_breakout_threshold` (float): Relative quality degradation ratio
  (e.g. 0.10 for 10% drop) that shatters governor locks and triggers rollback to
  last checkpoint.
- `jolt_cooldown_epochs` (integer): Cooldown period preventing repeated
  disturbance jolts following an emergency breakout (default: 5).
- `sharpening_cooling_rate` (float): Exponential decay factor applied to edge
  and frequency loss scalers (default: 0.98).
- `stabilization_lock_epochs` (integer): Number of epochs to freeze learning
  rate and batch sizes after recovering from instability (default: 3).
- `logit_clamp` (float): Absolute ceiling for classification and attention
  logits to avoid floating-point overflow under FP16 (default: 10.0).
- `quality_anchor_recalibration.above` (float): Threshold above which legacy
  quality metric scores are identified as artificial artifacts.
- `quality_anchor_recalibration.reset_to` (float): Value to which anomalous
  legacy anchors are clamped upon resuming training.

### 3.4 Cloud Session & Deadline Management (kaggle_session)

- `limit_hours` (float): Total wall-clock runtime allowance before session
  termination (e.g. 12.0 for Kaggle GPU quotas).
- `margin_minutes` (integer): Safety lead time in minutes before `limit_hours`
  to trigger graceful checkpointing, progress synchronization, and clean
  shutdown
  (default: 30).
- `auto_resume` (boolean): Enables the background daemon to queue and push a
  follow-up kernel run upon reaching a session deadline.
- `max_resumes` (integer): Maximum number of sequential cloud auto-resumptions
  permitted (default: 3).

### 3.5 Fleet Synchronization & Distributed Backup (fleet)

- `auto_sync` (boolean): Toggles automatic cloud and model hub synchronization.
- `kaggle_sync_every_epochs` (integer): Cadence for uploading `pytorch/default`
  payloads to Kaggle Model Hub (0: disable periodic sync).
- `kaggle_sync_on_best` (boolean): Forces an immediate model upload whenever a
  new monotonic ratchet best checkpoint is saved.
- `force_kaggle_sync` (boolean): Triggers remote sync even when executing on a
  local workstation.
- `retry_attempts` (integer): Retry quota for network transfer interruptions
  (default: 3).
- `model_hub_repo` (string): Git or HTTPS URL for the remote model hub
  repository.
- `failure_log` (string): Relative path to the JSON file logging sync errors
  (`fleet_failure_report.json`).
- `google_drive_folder_id` (string): Target Google Drive directory identifier
  for backup archives.
- `google_drive_folder_url` (string): Browser link to the Google Drive storage
  repository.
- `google_drive_sync` (boolean): Enables background upload of training vaults to
  Google Drive.
- `google_drive_token_file` (string): Relative path to authenticated OAuth
  credentials token file.
- `sync_exit_timeout_sec` (integer): Maximum seconds to wait at process exit for
  background upload threads to complete (default: 300).

### 3.6 Path Governance (paths)

- `datasets_root` (string): Relative filesystem path from the training suite
  root to compiled datasets. Default: `../LemGendaryDatasets`.

### 3.7 Runtime Fallbacks (defaults)

- `img_size` (string or integer): Default spatial resolution for training
  pipelines when unspecified in model config (`auto` or integer px).
- `batch_size` (string or integer): Fallback micro-batch size. Default: `auto`
  (managed by dynamic hardware VRAM probe).
- `lr` (float): Default initial learning rate when unspecified. Default:
  0.00025.
- `epochs` (integer): Default total epoch training budget. Default: 300.
- `patience` (integer): Maximum non-improving validation epochs before early
  termination. Default: 100.

### 3.8 Epoch Budget Governance (training_budget)

- `extension_epochs` (integer): Number of additional epochs granted when
  training budget expires while the governor indicates continued positive loss
  convergence.
- `max_extension_epochs` (integer): Absolute cap on cumulative auto-extensions.
  Set to 0 to disable automatic budget expansion.

### 3.9 Stochastic Weight Averaging (swa)

- `enabled` (boolean): Activates PyTorch SWA weight averaging during final
  training stages.
- `start_epoch` (integer or null): Explicit epoch to begin accumulating SWA
  weights (takes precedence over `start_fraction`).
- `start_fraction` (float): Fraction of total epoch budget after which SWA
  begins (default: 0.75).
- `swa_lr` (float or null): Dedicated learning rate for SWA steps (null retains
  primary scheduler).
- `anneal_epochs` (integer): Number of epochs to anneal LR down to `swa_lr`
  (default: 5).
- `anneal_strategy` (string): Annealing function: `cos` or `linear`.
- `update_every` (integer): Epoch frequency for collecting model weight
  snapshots (default: 1).
- `eval_every` (integer): Epoch frequency for validating the SWA model (0
  evaluates only at run completion).
- `bn_update_batches` (integer or null): Number of training batches used to
  recompute BatchNorm running statistics before SWA evaluation.

### 3.10 Shard Locality & Streaming Sampler (data.locality)

- `window_shards` (integer): Number of WebDataset tar shards prefetched into
  host
  memory window cache to optimize sequential reads (default: 4).
- `fraction_block_size` (integer): Contiguous sample block size read from each
  shard under partial curriculum regimes (default: 256).

### 3.11 Execution Matrix & Suffix Routing (execution)

- `mode` (string): Active runtime execution mode. Allowed choices: `training`,
  `single_epoch_test`, `vetting`.
- `suffixes` (dictionary): Defines name suffixes appended to experiment tags for
  each execution mode (e.g. `training: Large`, `single_epoch_test: Large`).

---

## 4. Model Architecture Registry (unified_models_v2.yaml)

### 4.1 Model Identity & Metadata

- `name` (string): Canonical human-readable display name.
- `status` (string): Lifecycle state: `ACTIVE`, `TRAINING`, `EVALUATING`,
  `PRODUCTION`, `FROZEN`, `DEPRECATED`, `VALIDATED`, `DATASET_READY`.
- `category` (string): Functional task family (e.g. `restoration`, `forex`,
  `detection`, `face_detection`, `classification`, `llm`).
- `architecture_type` (string): Descriptive backbone classification (e.g.
  `NAFNet-Width32`, `MobileNetV3-Small-SSD`).
- `description` (string): Detailed technical summary of architectural purpose
  and structural design.
- `academic_reference` (string): Primary arXiv ID, DOI, or publication
  reference.
- `version` (string): Model specification version identifier.

### 4.2 Factory Architecture & Constructor kwargs

- `class_name` (string): Python class registered in `models/factory.py` (e.g.
  `NAFNet`, `RetinaFace`, `NIMA`, `YOLOv8n`).
- `kwargs` (dictionary): Parameters passed directly to the model constructor
  class.
- `input_size` (list of integers): Tensor input dimensions in `[channels,
  height, width]` format (e.g. `[3, 256, 256]`).
- `output_names` (list of strings): Symbolic names for network output heads.
- `num_classes` (integer): Target prediction class count for classification and
  detection heads.

### 4.3 Dataset Binding & Task Compatibility

- `dataset_type` (string): Expected domain dataset structure: `vision`, `forex`,
  `llm`, `paired_images`.
- `canonical_format` (string): Ingestion container: `webdataset`, `parquet`,
  `jsonl`, `directory`.
- `datasets` (list of strings): Modernized dataset folder names or registry
  keys from `unified_data.yaml` attached to this model.
- `val_resolution` (integer or null): Validation image resolution override (px).

### 4.4 Optimizer, Scheduler & Precision Policies

- `optimizer.type` (string): Optimization algorithm: `adamw`, `adam`, `sgd`,
  `lion`.
- `optimizer.lr` (float): Base optimizer learning rate.
- `optimizer.weight_decay` (float): L2 regularization factor.
- `lr_schedule.type` (string): Learning rate schedule: `cosine`, `plateau`,
  `linear`, `constant`.
- `lr_schedule.warmup_epochs` (integer): Linear learning rate warmup duration.
- `lr_schedule.min_lr` (float): Minimum learning rate floor after decay.
- `loss_fn` (string): Registered loss objective function (e.g.
  `l1_charbonnier`, `emd`, `focal_loss`, `cross_entropy`).
- `precision` (string): Numeric execution precision: `amp_fp16`, `amp_bf16`,
  `fp32`, `int8`.
- `batch_size` (string or integer): Per-step batch size (`auto` invokes Sawtooth
  dynamic scaling).
- `seed` (integer): PRNG seed ensuring reproducible data splits and parameter
  initializations.

### 4.5 Benchmark Targets (sota_targets) & Ratchet Metrics

- `sota_targets` (dictionary): Key-value map specifying the quantitative metric
  thresholds required for SOTA status (e.g. `{psnr: 34.50, ssim: 0.945}`).
- `sota_targets_note` (string): Notes explaining benchmark provenance and
  validation protocol.
- `sota_targets_provisional` (boolean): Flag indicating whether targets are
  initial hypotheses pending empirical validation.
- `validation_suite.primary_metric` (string): The single primary metric
  monitored by the monotonic ratchet.
- `validation_suite.metrics` (list of strings): All metrics computed during
  periodic evaluation runs.
- `checkpoint_policy.metric` (string): Checkpoint selection metric
  (synchronized with `primary_metric`).
- `checkpoint_policy.mode` (string): Optimization direction: `max` (higher is
  better, e.g. PSNR, AP50) or `min` (lower is better, e.g. MAE, LPIPS).

### 4.6 Compilation Export & Checkpoint Policies

- `export_targets` (list of strings): Target compilation formats:
  `pytorch_fp32`, `onnx_fp32`, `onnx_fp16`, `openvino_fp16`, `coreml`,
  `tensorrt`.
- `checkpoint_policy.save_best` (boolean): Automatically preserve weights when
  primary metric achieves an all-time record.
- `checkpoint_policy.save_last` (boolean): Always maintain the latest epoch
  weights for seamless resume.

### 4.7 Cloud Hub & Kaggle Accelerator Metadata

- `kaggle_accelerator` (string): Designated hardware accelerator for Kaggle
  execution (e.g. `GPU T4 x2`, `GPU P100`).
- `kaggle_metadata` (dictionary): Remote repository IDs, kernel slugs, and cloud
  tags.

---

## 5. Dataset Compilation Registry (unified_data.yaml)

### 5.1 Dataset Identity, Metadata & Provenance

- `title` (string): Formal academic or public dataset name.
- `subtitle` (string): One-line summary of content scope.
- `name` (string): Short identifier used for filenames and folder derivations.
- `author` (string): Organization, laboratory, or author responsible for dataset
  creation.
- `license` (string): Licensing terms (e.g. `CC-BY-4.0`, `MIT`, `Academic
  Research Only`).
- `storage_size_approx` (string): Estimated disk footprint when compiled into
  containers.
- `keywords` (list of strings): Search tags and taxonomy classifications.
- `citations` (list of strings): Bibliographic citations for publications
  utilizing the dataset.
- `is_private` (boolean): Flag denoting whether access is restricted to internal
  environments.

### 5.2 Acquisition Modes & Upstream References (refs)

- `acquisition_mode` (string): Ingestion protocol: `kaggle`, `url`,
  `local_directory`, `huggingface`.
- `kaggle_ref` (string): Kaggle dataset URI (e.g.
  `kaggle://username/dataset-slug`).
- `refs` (list of objects): Direct source links with tag attributes:
  - `ref` (string): Direct HTTP/HTTPS download link, cloud bucket URI, or
    relative path.
  - `tag` (string): Content filtering classification (`sfw`, `nsfw`).

### 5.3 Container Formats, Sharding & Modernization

- `canonical_format` (string): Preferred container: `webdataset`, `parquet`,
  `jsonl`.
- `container.primary` (string): Container packaging type.
- `modernized_folder` (string): Compiled output directory under
  `LemGendaryDatasets/` (e.g. `LemGendizedDIV2K`).
- `val_split` (float): Proportion of samples reserved for validation (typical:
  0.10 to 0.15).

### 5.4 Labeling, Vetting & Degradation Pipelines

- `labeling` (boolean): Enables automatic labeling models during shard creation.
- `vetting` (boolean): Enables automated quality filtering for corrupted or
  out-of-distribution items.
- `degradation_regime` (string): Synthetic degradation profile for
  super-resolution and restoration pairs (e.g. `bicubic_downsample`,
  `motion_blur`, `low_light_noise`).

### 5.5 Domain-Specific Configurations (Forex, LLM, Vision)

- **Forex**:
  - `pairs` (list of strings): Currency ticker symbols included in the dataset
    (e.g. `EURUSD`, `GBPUSD`).
  - `timeframe_rungs` (list of integers): Minute bar frequencies for feature
    calculation (e.g. `[5, 15, 60, 240]`).
  - `lookback_bars` (integer): Historical sequence window length for recurrent
    inputs.
- **LLM Instruction Tuning**:
  - `llm_pipeline` (dictionary): Tokenizer parameters, max sequence length,
    prompt formatting masks.

---

## 6. GUI Registry Studio Integration

The LemGendary AI Studio GUI (v2.10.82) provides three visual subtabs inside the
**Registry Studio** panel (`src/components/registry/`) that reflect every
parameter documented in this manual:

1. **Models Registry (`ModelsRegistryTab.tsx`)**:
   - Visual inspection and editing of all 24 registered architectures in
     `unified_models_v2.yaml`.
   - Comprehensive **Benchmark Targets (`sota_targets`) & Ratchet Metrics**
     table allowing adding, modifying, and deleting SOTA target thresholds.
   - One-click primary ratchet metric assignment button.
   - Direct controls for canonical format, Kaggle accelerators, validation
     resolutions, export targets, and academic citations.
2. **Datasets Registry (`DatasetsRegistryTab.tsx`)**:
   - Complete visual management for all datasets in `unified_data.yaml`.
   - Source reference checking via live URL probe requests.
   - Detailed metadata inputs: Title, Subtitle, Author, License, Storage Size,
     Keywords, and Citations.
   - Forex and Vision specialized parameter editors.
3. **Training Suite Config (`SuiteConfigTab.tsx`)**:
   - Live editor for `config.yaml` with syntax validation and inline comment
     preservation.
   - Visual controls for Hardware, Dynamic Manifold, Kaggle Session, Fleet Sync,
     Budget Extensions, SWA, Locality Sharding, and Execution Matrix.

---

## 7. Audit, Verification & Invariant Enforcement

To prevent configuration drift, the ecosystem employs automated pre-flight
audit routines:

- `python cli.py audit` executes meta-device shape checks against all declared
  models.
- Monotonic ratchet validation asserts that checkpoint metric improvements
  satisfy declared `sota_targets`.
- Round-trip YAML parsers ensure no comments or formatting are dropped during
  GUI mutations.

---

## 8. Version History & Changelog

- **v16.9.351-STABLE** (2026-12-31):
  - Added `lemnet_admiral` (`status: DATASET_READY`, `parameters_m: 0.5575`,
    `sota_targets`, `kaggle_metadata`) and updated `shooter_agent_gru`
    (`parameters_m: 0.4905`, `learning_rate: 0.0001`, `kaggle_metadata`) in
    `unified_models_v2.yaml`.
- **v16.9.254-STABLE** (2026-11-29):
  - Initial canonical publication of Master Configurations Reference Manual.
  - Full parameter coverage across `config.yaml`, `unified_models_v2.yaml`, and
    `unified_data.yaml`.
  - Synchronized with GUI Registry Studio SOTA targets editor.
