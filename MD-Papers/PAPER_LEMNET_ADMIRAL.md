# LemNet Admiral: Dual-GRU Strategic Commander Architecture Specification

**Category:** Category 10 REINFORCEMENT LEARNING | Architecture of LemGendary AI
**Author:** Lem Treursic
**Version:** `v16.9.351-STABLE`
**Target Hardware:** NVIDIA GeForce GTX 1650 / T4 / Browser WebAssembly (ONNX)

---

## Table of Contents

- [1. Abstract](#1-abstract)
- [2. Dual-Role Observation & Action Manifold](#2-dual-role-observation--action-manifold)
- [3. Neural Architecture & Strict Action Masking](#3-neural-architecture--strict-action-masking)
- [4. Decoupled PPO & AdmiralRLGovernor Curriculum](#4-decoupled-ppo--admiralrlgovernor-curriculum)
- [5. Operational Boundaries & Limitations](#5-operational-boundaries--limitations)
- [6. SOTA Targets & Deployment Matrix](#6-sota-targets--deployment-matrix)

---

## 1. Abstract

The **LemGendary LemNet Admiral** (`lemnet_admiral`, `0.5575M` total
parameters) is a dedicated dual-GRU reinforcement learning model engineered to
control the enemy Admiral role (`role="lemnet"`) in `StarEaterRetro`. Unlike
the legacy frozen `admiral` row (`6`) inside `shooter_agent_gru`,
`lemnet_admiral` separates strategic economy purchasing (**Buyer GRU**,
`0.1648M` parameters, hidden size `128`) from tactical wave placement and boss
attack execution (**Commander GRU**, `0.3927M` parameters, hidden size `192`).

Both networks train through decoupled PPO updates against `StarEaterRetro`'s
`scripts/training-bridge.ts` (`describe.admiral`), governed by the 4-stage
`AdmiralRLGovernor` curriculum and exported as standalone ONNX artifacts
(`admiral_buyer.onnx` and `admiral_commander.onnx`).

## 2. Dual-Role Observation & Action Manifold

Live bridge inspection (`describe.admiral`) confirms `7` strategies, `38`
purchasable goods, `16` boss attacks, `unitRows=15`, and `unitCols=17`.

### 2.1 Buyer Observation & Action Space

- **Inputs**: `state[31]`, `basket[38]`, `mask[7|39]`, and `track[16x12]`
  encoded through `TrackEncoder`.
- **Action**: strategy selection (`7`-way) and masked goods/basket decisions
  (`39`-way) respecting current budget and legality masks.

### 2.2 Commander Observation & Action Space

- **Inputs**: `state[34]`, `units[15x17]`, `unit_mask[15]`, and
  `attack_mask[15x17]`.
- **Action**: formatted via `format_commander_action()`, selecting valid unit
  actions, target coordinates, and boss attacks while masking illegal rows.

### 2.3 Reserved Evaluation Seeds

- Validation seeds: `70001..70050`.
- Held-out evaluation seeds: `71001..71020`.

## 3. Neural Architecture & Strict Action Masking

`models/admiral_agent.py` defines the complete dual-network stack:

1. **`TrackEncoder`**: compresses the `16x12` attack/track matrix into a
   compact embedding fed into `AdmiralBuyerGRU`.
2. **`AdmiralBuyerGRU` (`h=128`, `0.1648M` params)**: recurrent policy/value
   head optimizing budget allocation and economy strategy across rounds.
3. **`AdmiralCommanderGRU` (`h=192`, `0.3927M` params)**: recurrent
   policy/value head controlling unit placement, hold/advance orders, and boss
   attacks.
4. **Strict Structural Masking**: ship rows ignore `attack` logits, and boss
   rows ignore `hold` logits, preventing illegal bridge commands.

## 4. Decoupled PPO & AdmiralRLGovernor Curriculum

`training/rl/admiral_ppo.py` implements decoupled `ppo_update_buyer()` and
`ppo_update_commander()` updates with masked log-probabilities and GAE:

$$
\mathcal{L}^{\text{CLIP}}_k(\theta_k) = \mathbb{E}_t \left[
\min\left(
  r_{k,t}(\theta_k)\hat{A}_{k,t},
  \text{clip}(r_{k,t}(\theta_k), 1-\epsilon, 1+\epsilon)\hat{A}_{k,t}
\right)
\right], \quad k \in \{\text{buyer}, \text{commander}\}
$$

`AdmiralRLGovernor` (`training/rl/admiral_governor.py`) uses a typed
`@dataclass AdmiralStageSpec` (zero `# type: ignore`) to schedule four
progressive stages:

1. `commander_vs_rules_buyer`
2. `buyer_vs_rules_commander`
3. `joint_mid`
4. `joint_late`

The governor manages decoupled learning rates, entropy scales, `xy_std`
annealing, entropy shields, stagnation nudges, and DoD gating.
`training/rl/train_admiral.py` emits GUI-compatible `metrics.csv`,
`head_metrics.csv`, `run_meta.json`, `checkpoints/{best,latest}.pth`, and
`dist/onnx_fp32/admiral_{buyer,commander}.onnx`.

## 5. Operational Boundaries & Limitations

- **Registry Status (`DATASET_READY`)**: `lemnet_admiral` is wired into
  `unified_models_v2.yaml`, `models/factory.py`, `TrainingService`, and
  `gui_model_stats.py`, and smoke-tested live against `training-bridge.ts`,
  but full production PPO training runs have not yet been executed.
- **No In-Game ONNX Loader Yet**: exported `admiral_buyer.onnx` and
  `admiral_commander.onnx` graphs are not yet wired into `StarEaterRetro`'s
  browser runtime.
- **Single-Step Rules-vs-Rules Reset**: when both Buyer and Commander use
  `pilot="rules"`, `env.reset()` can finish the episode immediately with
  `turn == "over"`; `eval_admiral()` explicitly reads `reset()`'s final
  `rewards` and `info` to avoid logging `0.0`.
- **Legacy Frozen Row**: row `6` (`admiral`) in `shooter_agent_gru` remains
  frozen and is not replaced or retrained by this stack.

## 6. SOTA Targets & Deployment Matrix

| Metric | Component | Status |
| :--- | :--- | :--- |
| **`parameters_m`** | `0.5575M` (`0.1648M` Buyer + `0.3927M` Cmd) | Verified |
| **`damage_per_round`** | Primary Admiral combat metric | Registered |
| **`budget_saved_pct`** | Primary Buyer economy metric | Registered |
| **GUI Readiness** | `BuyerEntropy`, `CommanderEntropy`, roles | Wired |
| **ONNX Export** | `admiral_buyer.onnx`, `admiral_commander.onnx` | Verified |

### Model RL Performance

Live bridge smoke verification (`tests/test_admiral.py` and
`tests/unit/test_rl_governors.py`) confirms valid observation parsing, strict
masking, decoupled PPO updates, and `describe.admiral` parity against
`StarEaterRetro/scripts/training-bridge.ts`. Real-game RL win-rate and
`damage_per_round` benchmarks will be populated once the first governed
4-stage PPO run completes.
