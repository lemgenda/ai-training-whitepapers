# Large Language Models & Mixture-of-Experts (MoE)

## Category 10 FOUNDATION | Architecture of LemGendary AI

**Author**: Lem Treursic · **Version**: `v16.9.231-STABLE`
**Target Hardware**: NVIDIA GeForce GTX 1650 / Apple Silicon / T4 / TPU v5e-8

---

## Table of Contents

* [1. Abstract](#1-abstract)
* [2. Causal Decoder Architecture](#2-causal-decoder-architecture)
* [3. RoPE & SwiGLU Formulations](#3-rope--swiglu-formulations)
* [4. Sparse Mixture-of-Experts Routing](#4-sparse-mixture-of-experts-routing)
* [5. KV Cache & Inference Throughput](#5-kv-cache--inference-throughput)
* [6. Parameter Specifications & Scaling](#6-parameter-specifications--scaling)
* [7. Dual-Regime Optimization: Kaggle TPU v5e-8 & Local 4 GB VRAM](#7-dual-regime-optimization-kaggle-tpu-v5e-8--local-4-gb-vram)
* [8. Conclusion](#8-conclusion)

---

## 1. Abstract

The **LemGendary Large Language Model (LLM) Suite** implements next-generation
causal autoregressive Transformers incorporating **Rotary Position Embeddings
(RoPE)**, **SwiGLU activation functions**, RMSNorm pre-normalization,
and **Top-2 Sparse Mixture-of-Experts (MoE)** routing. Engineered to drive
system-level automation, natural language dataset queries, and mathematical
reasoning across the ecosystem, these models decouple active parameter compute
from total parameter capacity, executing high-throughput token generation on
consumer and enterprise hardware alike.

---

## 1.1 What Large Language Models Does (In Plain English)

**Large Language Models** is a core component of the LemGendary AI Ecosystem
engineered for deterministic, production-grade execution within its target
domain. It takes structured inputs (such as images, text, telemetry, or
workspace configurations), processes them through a specialized architecture or
pipeline, and produces validated, reproducible outputs ready for downstream
studio workflows, evaluation gates, and local or cloud deployment.

## 2. Causal Decoder Architecture

The network employs a decoder-only architecture where each token attends
strictly to preceding tokens via causal attention masking, preventing future
information leakage during training.

---

## 3. RoPE & SwiGLU Formulations

Positional encoding uses Rotary Position Embeddings (RoPE), rotating query and
key vectors in complex 2D planes to naturally capture relative distance:

$$
R_{\Theta, m}^d = \text{diag}(R_{\theta_1, m}, R_{\theta_2, m}, \dots,
R_{\theta_{d/2}, m})
$$

Feed-Forward networks replace standard GELU with SwiGLU (Swish Gated Linear
Units, Shazeer 2020), projecting inputs through independent gate ($W_1$) and
value ($W_2$) matrices before down-projection ($W_3$):

$$
\text{SwiGLU}(x) = \left( \text{Swish}(x W_1) \odot (x W_2) \right) W_3 = \left(
(x W_1 \cdot \sigma(x W_1)) \odot (x W_2) \right) W_3
$$

---

## 4. Sparse Mixture-of-Experts Routing

In MoE layers, token representations are routed to the top 2 out of 8 expert
FFNs via softmax gating with auxiliary load-balancing loss:

$$
y = \sum_{i \in \text{Top2}} G(x)_i \cdot \text{Expert}_i(x)
$$

$$
\mathcal{L}_{\text{balance}} = \alpha \cdot N \sum_{i=1}^E f_i \cdot P_i
$$

---

## 5. KV Cache & Inference Throughput

Grouped-Query Attention (GQA) combined with PagedAttention non-contiguous block
allocation maximizes continuous batching throughput, significantly mitigating
virtual memory fragmentation during extended context inference.

---

## 6. Parameter Specifications & Scaling

| Model Configuration | Total Parameters | Active Parameters | Context Window |
| :--- | :--- | :--- | :--- |
| LemGendary-LLM-1B (Dense) | 1.1 Billion | 1.1 Billion | 8,192 tokens |
| LemGendary-MoE-8x1B | 7.2 Billion | 1.8 Billion | 32,768 tokens |

### 6.1 QLoRA Parameter-Efficient Fine-Tuning & Dynamic Quantization

For consumer hardware deployment (e.g. NVIDIA GeForce GTX 1650 with 4GB VRAM),
full parameter fine-tuning of 1.5B dense transformers is intractable. The suite
deploys **QLoRA (Quantized Low-Rank Adaptation)** utilizing NF4 (NormalFloat4)
weight quantization with double quantization and 16-bit LoRA adapter matrices
injected across projection layers (`q_proj`, `k_proj`, `v_proj`, `o_proj`,
`gate_proj`, `up_proj`, `down_proj`):

$$
W_{\text{eff}} = W_{\text{NF4}} + \frac{\alpha}{r} (B \cdot A)
$$

where rank $r=16$, $\alpha=32$, and LoRA dropout is $0.05$. NF4 loading is
opt-in: `GenericCausalLLM` quantizes only when `load_in_4bit=True` is passed
(default `False`); otherwise the LoRA adapters sit on a bfloat16 base on CUDA.

### 6.2 Hardware-Aware Dynamic Micro-Batch & Gradient Accumulation Scaling

Memory sentinels probe free VRAM at runtime. To prevent Out-Of-Memory (OOM)
faults while maintaining a stable target effective batch size
($B_{\text{eff}} = 16$), physical micro-batch size ($B_{\text{phys}}$) and
gradient accumulation steps ($K_{\text{accum}}$) are resolved dynamically:

$$
K_{\text{accum}} = \max\left(1, \operatorname{round}\left(
\frac{B_{\text{eff}}}{B_{\text{phys}}} \right)\right)
$$

On 4 GB local GPUs (NVIDIA GeForce GTX 1650), `ai_helper_lemgend` sets
$B_{\text{phys}} = 1$ and $K_{\text{accum}} = 16$ ($B_{\text{eff}} = 16$), while
Cloud TPU v5e-8 (`cloud`) scales to $B_{\text{phys}} = 4$ and
$K_{\text{accum}} = 2$.

### 6.3 Token Accuracy & Autoregressive Validation Formulations

Validation loss ($\mathcal{L}_{\text{val}}$) is complemented by two primary
evaluation metrics:

1. **Perplexity ($\text{PPL}$)**: Evaluates confidence on validation tokens:

   $$
   \text{PPL} = \exp\left( \frac{1}{N} \sum_{i=1}^N \mathcal{L}_i \right)
   $$

2. **Non-Masked Token Accuracy ($\text{Acc}_{\text{token}}$)**: Evaluates
   next-token prediction correctness exclusively over assistant target turns,
   ignoring prompt tokens masked with $-100$:

   $$
   \text{Acc}_{\text{token}} = \frac{\sum_{i=1}^{M} \mathbb{I}\left(
   \hat{y}_i = y_i \right) \cdot \mathbb{I}\left( y_i \ne -100 \right)}
   {\sum_{i=1}^{M} \mathbb{I}\left( y_i \ne -100 \right)} \times 100\%
   $$

### 6.4 Pareto Milestone Vault Checkpointing & Adapter Souping

The `CheckpointLifecycleManager` records isolated milestone weights whenever an
evaluation run sets a new historical best in any SOTA target metric:

* `vault_eval_loss.pth`: Optimized for minimum cross-entropy loss.
* `vault_perplexity.pth`: Optimized for minimum perplexity.
* `vault_token_accuracy.pth`: Optimized for maximum token prediction accuracy.

These adapter checkpoints form a Pareto frontier in parameter space and can be
linearly blended via the Pareto Model Soup (`create_pareto_model_soup` in
`training/export/soup.py`) without retraining to generate an ensembled final
adapter weights binary.

On Kaggle (`on_kaggle()`), `CheckpointLifecycleManager` automatically enables
**Kaggle Best-Only Mode** (`v16.9.278`): it skips `progress.pth`, `latest.pth`,
and `vault_*.pth` writes and persists only `best.pth`, cutting per-epoch LLM
checkpoint footprint and upload volume from ~15 GB down to ~3 GB to prevent
`/kaggle/working` disk exhaustion.

### 6.5 Three-Way Partitioning & Held-Out Test Evaluation

To guarantee generalization without data contamination, instruction manifolds
adhere to Three-Way Partitioning (Train / Val / Test):

* **Deterministic Stratification**: Splits records according to declared ratios
  (`val_split` and `test_split`) across all eight corpus taxonomies (including
  `boundary_and_negative`), preventing epistemic bias and domain skew.
* **Held-Out Test Shard**: Sharded into `ai_helper_test.jsonl` with zero prompt
  or ID leakage into training or validation splits.
* **Post-Training Evaluation**: Evaluates the best milestone checkpoints across
  unseen test splits, recording `test_loss`, `test_perplexity`, and
  `test_token_accuracy` in the final `TrainingSummary`.

### 6.6 Edge Hardware Optimization: 4-Bit NF4 QLoRA, SDPA & Paged AdamW

To execute fine-tuning of 1.5B+ parameter causal language models on consumer
workstations constrained to 4 GB VRAM (e.g. NVIDIA GeForce GTX 1650), the
training suite deploys a multi-tier memory containment profile:

1. **NormalFloat-4 (NF4) Quantization**: Employs `bitsandbytes` 4-bit normal
   quantization with double quantization (`bnb_4bit_use_double_quant=True`),
   compressing FP32/BF16 base foundation weights from 3.1 GB to ~900 MB while
   retaining near-lossless numerical fidelity.
2. **Low-Rank Adaptation (QLoRA)**: Injects rank $r=16$, $\alpha=32$ adapters
   across all projection matrices ($q$, $k$, $v$, $o$, $\text{gate}$,
   $\text{up}$, $\text{down}$), training $<1\%$ of total network weights.
3. **Gradient Checkpointing & SDPA**: Recomputes activations during backward
   passes via `model.gradient_checkpointing_enable(use_reentrant=False)` and
   substitutes manual attention matrices with PyTorch Scaled Dot-Product
   Attention (`attn_implementation="sdpa"`).
4. **Paged 8-bit AdamW**: Leverages `bitsandbytes.optim.PagedAdamW8bit` to
   compress optimizer states to 8 bits and dynamically page optimizer states
   across CUDA unified memory when VRAM boundaries approach saturation.
5. **Aligned Sequence Windowing**: Uses `max_seq_length: 1536` (`batch_size: 1`,
   `accumulation_steps: 16`) on 4 GB local GPUs and `max_seq_length: 2048` on
   Cloud TPU v5e-8 (`cloud`). Combined with the upstream `1,536`-token
   compiler ceiling and `ChunkedCausalLMLoss`, zero copilot completions are
   truncated during ChatML prompt masking while eliminating $O(N^2)$ activation
   spikes.

### 6.7 Tri-Format Export, INT4 ONNX Copilot & Protobuf 2.00 GB Rule

In accordance with the LemGendary universal multi-variation export standard,
`AIHelperLemGend` exports into PyTorch and ONNX graphs supporting dynamic
sequence windows up to `DEFAULT_MAX_SEQ_LENGTH = 2048`
(`training/export/llm_exporter.py`) for desktop Studio **INT4 ONNX** copilot
deployment and cloud inference:

* **PyTorch Standalone (`pytorch/AIHelperLemGend.pt`)**: 1.57 GB merged FP16
  torchscript executable containing base model and LoRA adapter weights.
* **High-Precision FP32 ONNX (`onnx_fp32/AIHelperLemGend_FP32.onnx`)**: 4.26 MB
  ONNX computation graph paired with external 5.75 GB
  `AIHelperLemGend_FP32.onnx.data` binary weights sidecar.
* **Production FP16 ONNX (`onnx_fp16/AIHelperLemGend.onnx`)**: 4.28 MB ONNX
  computation graph paired with external 2.88 GB `AIHelperLemGend.onnx.data`
  binary weights sidecar.
* **Compact INT8 ONNX (`onnx_int8/AIHelperLemGend_INT8.onnx`)**: 1.44 GB
  self-contained per-channel `QInt8` quantized ONNX graph (`quantize_dynamic`,
  embedded weights below the 2.00 GB protobuf limit). Intermediate `ModelProto`
  buffers are freed with `gc.collect()` between FP16/INT8 stages, and
  `.export_staging` is cleaned on Kaggle after export.

> [!NOTE]
> **Protobuf 2.00 GB Serialization Rule**:
> The underlying Google Protocol Buffers engine enforces a strict 2,147,483,648
> byte (2.00 GB) limit on single serialized protobuf containers. Because the
> 1.54B parameter FP16 weights total 2.88 GB (> 2.00 GB), the weights cannot be
> embedded into a single `.onnx` file without triggering an
> `EncodeError: Failed to serialize proto`.
> Both FP32 and FP16 ONNX variations therefore utilize deterministic external
> binary data sidecars (`.onnx.data`), fully verified and supported by
> `StrictIsolationValidator` and the Kaggle Models Hub push pipeline.

---

## 7. Dual-Regime Optimization: Kaggle TPU v5e-8 & Local 4 GB VRAM

To support both cloud-scale **Kaggle TPU v5e-8** (`TpuV5E8`, 8 cores, 128 GB
aggregate HBM2e, native `bfloat16` MXUs) and local **4 GB VRAM** consumer GPUs
without maintaining separate model codebases, `GenericCausalLLM` and
`InstructionDataset` implement a dual-regime execution architecture:

1. **Device-Adaptive Precision & Quantization**:
   * **Kaggle TPU v5e-8**: Automatically disables CUDA-only `bitsandbytes` 4-bit
     quantization (`load_in_4bit = False`) and loads the backbone in native
     `torch.bfloat16` with `lora_r = 32`, `lora_alpha = 64`, and
     rank-stabilized LoRA (`use_rslora = True`, scaling updates by
     $\alpha / \sqrt{r}$).
   * **Local 4 GB GPU**: Enforces 4-bit NormalFloat (`nf4`) double quantization
     with hardware-verified compute dtype (`bfloat16` on Ampere+, `float16` on
     Turing), `lora_r = 16`, `lora_alpha = 32`, `max_seq_length = 1536`, and
     `batch_size = 1` with `accumulation_steps = 16`.
2. **Chunked Linear Cross-Entropy (`ChunkedCausalLMLoss`)**:
   * Standard `AutoModelForCausalLM.forward(labels=...)` materializes the full
     $[B, S, V]$ logit tensor ($V = 151,936$ for Qwen2.5) and upcasts it to
     FP32, consuming $\sim 778\text{ MB}$ at $B=1, S=512$ and $>3\text{ GB}$ at
     $B=2, S=1024$.
   * `ChunkedCausalLMLoss` (`models/llm_chunked_loss.py`) filters active tokens
     (`labels != -100`) and projects `lm_head` in chunks of
     $C \in \{256, 1024\}$ with non-reentrant gradient checkpointing, reducing
     peak output-layer memory by $>94\%$.
   * During validation, `chunked_eval_loss_and_preds()` returns compact 2D
     `pred_ids` ($[B, S]$) instead of $[B, S, V]$ floating-point logits.
3. **Static-Shape Collation for XLA (`pad_to_max_length`)**:
   * On TPU v5e-8, `collate_instruction_batch(..., pad_to_max_length=True)`
     enforces invariant $[B, S]$ tensor shapes so the PyTorch/XLA PJRT compiler
     compiles the HLO graph exactly once per run.
4. **State-Grounded Copilot Curation, Multi-Turn Dynamics & DPO Alignment**:
   * Upstream `LemGendizedAIHelperLemGend` manifolds are compiled by
     `tools/llm_helper/` (`PAPER_DATASET_COMPILER.md` Section 4.10) with
     domain-decoupled `DomainProfileConfig`, `ToolCallingConfig`, and
     `DPOConfig`.
   * Integrates Multi-Persona Evol-Prompt synthesis across Novice, Staff
     Architect, Adversarial Boundary, and Operational Triage personas.
   * Synthesizes 4-to-6 turn stateful diagnostic troubleshooting sessions
     and structured Hermes/Qwen function calling schemas.
   * Generates paired `_dpo_train.jsonl` and `_dpo_val.jsonl` preference splits
     targeting negative strategies (uncalibrated overconfidence, hallucinated
     flags, protocol omission, and verbosity) for post-SFT alignment.
   * Enforces concise 3-part 150-350 token assistant replies (zero emojis,
     epistemic tags), `1,536`-token sequence alignment gates, MinHash + LSH
     deduplication, cross-split decontamination, and deterministic
     `manifest_sha256` lineage.

### 7.3 Empirical Training Curves (`ai_helper_lemgend`, Epochs 1-8)

![AI Helper LemGend Training Curves](../assets/ai_helper_training_v2.png)

* **Peak Quality Score**: `86.7757` (Epoch 4), with Token Accuracy `85.4140%`,
  Val Loss `1.0045`, and Perplexity `2.7306`.
* **Lowest Validation Loss**: `0.7933` (Perplexity `2.2106`) at Epoch 1; Train
  Loss converged from `1.0062` to `0.0050` by Epoch 8.

---

## 8. Conclusion

Sparse MoE decoders deliver unprecedented reasoning and language generation
capabilities while adhering strictly to hardware memory bounds.

## RAG Grounding, Domain Gate & Teacher Distillation (v16.9.273)

* **Workspace RAG Grounding (`lemgendary-ai-helper/rag_utils.py`)**:
  `load_doc_chunks()` indexes `lemgendary-docs/canonical_capabilities.json` and
  `LemGendaryModels/*/README.md` alongside `lemgendary-docs/MD-Papers/*.md`.
* **Domain-Accuracy Evaluation Gate (`eval_domain_gate.py`)**: Evaluates
  `onnxruntime_genai` bundles on representative workspace prompts, checking
  for 4-gram repetition loops, `ast.parse()` Python syntax validity, and
  architectural keyword accuracy.
* **Teacher Distillation (`distill_sft_dataset.py`)**: Generates grounded,
  syntax-checked ChatML SFT records (`distilled_sft.jsonl`) from
  `ai_helper_lemgend` (1.5B) + workspace RAG for `BaseLLMCompiler` ingestion.

## Frequently Asked Questions (FAQ)

### Q1: What is the primary purpose of Large Language Models?

Large Language Models is designed to deliver reliable, reproducible results for
its specialized task within the LemGendary AI Ecosystem, with strict adherence
to workspace invariants and validation gates.

### Q2: What inputs and outputs does Large Language Models use?

It accepts standardized inputs defined by its schema (tensors, images, JSON/YAML
configs, or token sequences) and emits structured, validated outputs compatible
with LemGendary pipelines.

### Q3: How is Large Language Models evaluated and validated?

All updates are verified against deterministic metrics, domain-specific
evaluation gates, and monotonic ratchet checks to prevent regressions.

### Q4: Can Large Language Models run locally on consumer hardware?

Yes. It is engineered for efficient local execution (CPU and low-VRAM GPUs) as
well as scaled training or inference environments.

### Q5: How does Large Language Models integrate with the rest of LemGendary?

It connects directly with LemGendary AI Studio, the capability registry, and
automated documentation and SFT pipelines.

### Q6: Where are the canonical configuration and metrics tracked?

Configuration, model metadata, and training/evaluation metrics are tracked in
the project directory alongside `canonical_capabilities.json` and
`lemgendary-docs`.

<!-- AUTO-CHARTS-START -->
## Training Curves & Model RL Performance

### Telemetry Charts & Analysis (`ai_helper_lemgend`)

#### Metrics Curve

![ai_helper_lemgend metrics](../assets/charts/ai_helper_lemgend/metrics_curves.png)

Across 9 recorded rows (up to Epoch 9), the latest telemetry reports
`Train_Loss=0.5777`, `Val_Loss=0.5586`, `LR=0.0000`, `Eval_Loss=0.5586`,
`Perplexity=1.7482`, `Token_Accuracy=89.7606` against SOTA targets (`eval_loss:
1.15`, `perplexity: 3.15`, `token_accuracy: 72.5`). Dashed horizontal lines
mark each target with [PASS] or [PENDING] status in the legend.

#### History Curve

![ai_helper_lemgend history](../assets/charts/ai_helper_lemgend/history_curves.png)

The epoch-level history log (9 rows) tracks checkpoint progression,
learning-rate annealing, and loss stability across the full run, confirming
whether improvements are sustained rather than single-epoch variance.

#### Model RL Performance

In real-life deployment (up to Epoch 9), `ai_helper_lemgend` provides stable,
deterministic inference aligned with its recorded validation curves; remaining
SOTA gaps reflect ongoing curriculum progression.
<!-- AUTO-CHARTS-END -->
