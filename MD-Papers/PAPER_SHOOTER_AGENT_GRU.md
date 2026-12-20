# ShooterAgentGRU: Recurrent Actor-Critic Architecture Specification

**Category:** Category 10 REINFORCEMENT LEARNING | Architecture of LemGendary AI
**Author:** Lem Treursic
**Version:** `v16.9.279-STABLE`
**Target Hardware:** NVIDIA GeForce GTX 1650 / T4 / Browser WebAssembly (ONNX)

---

## Table of Contents

- [1. Abstract](#1-abstract)
- [2. Observation & Action Manifold](#2-observation--action-manifold)
- [3. Neural Architecture & Temporal Memory][s3]
- [4. Training Pipeline: BC Warm-Start & Recurrent PPO][s4]
- [5. SOTA Targets & Deployment Matrix](#5-sota-targets--deployment-matrix)

[s3]: #3-neural-architecture--temporal-memory
[s4]: #4-training-pipeline-bc-warm-start--recurrent-ppo

---

## 1. Abstract

The **LemGendary ShooterAgentGRU** (`shooter_agent_gru`) is a lightweight,
recurrent actor-critic reinforcement learning architecture engineered for
real-time top-down arcade shooter control in `StarEaterRetro`. Rather than
consuming raw screen pixels, the agent ingests a permutation-invariant
structured entity set alongside ego-centric ship telemetry, compresses temporal
context through a single-layer Gated Recurrent Unit (GRU), and outputs
multi-head discrete and continuous controls at sub-millisecond latency in
`onnxruntime-web`.

## 2. Observation & Action Manifold

### 2.1 Ego-Centric & Entity-Set Inputs

At each simulation step $t$, the environment emits three tensors:

- **Ego Vector** $e_t \in \mathbb{R}^{16}$: normalized ship position, velocity,
  heading $(\cos\theta, \sin\theta)$, hull/shield integrity, cooldown timers,
  invulnerability, wave index, and entity counts.
- **Entity Matrix** $X_t \in \mathbb{R}^{32 \times 8}$: the 32 nearest
  entities (enemies, enemy projectiles, and collectable stars) encoded in
  player-relative coordinates $(\Delta x, \Delta y, v_x, v_y, \text{type},$
  $\text{hp}, \text{cd})$.
- **Entity Mask** $m_t \in \{0, 1\}^{32}$: binary validity mask preventing
  padded slots from polluting the pooled scene representation.

### 2.2 Multi-Head Action Space

The policy produces four synchronized action heads plus a scalar state-value
critic $V_\phi(s_t, h_t)$:

- **Movement (`move_logits`)**: 9-way categorical distribution (idle + 8
  compass directions).
- **Aim (`aim_xy`)**: bounded continuous 2D unit aim vector via $\tanh$.
- **Fire (`fire_logit`)**: Bernoulli trigger for the StarBlaster.
- **Dash / Shield (`dash_logit`)**: Bernoulli trigger for evasive impulse.
- **Admiral Orders (`admiral_logits`)**: 6-way categorical tactical head for
  SkyNet enemy-formation control.

## 3. Neural Architecture & Temporal Memory

1. **Role-Conditioned Ego Encoder**: 7-role learned embedding
   (`campaign`, `autopilot`, `shepherd`, `ant`, `hunter`, `assassin`,
   `admiral`, dim 16) concatenated with `ego[16]` into a 2-layer MLP
   (`32 -> 128`, `LayerNorm`, `SiLU`).
2. **Entity-Set Encoder**: shared per-entity MLP (`8 -> 64 -> 64`) aggregated
   via masked mean pooling:
   $$
   z_{\text{ent}} =
   \frac{\sum_{i=1}^{32} m_{t,i} f_\theta(X_{t,i})}
   {\max\left(1, \sum_{i=1}^{32} m_{t,i}\right)}
   $$
3. **Temporal Backbone**: 1-layer GRU (`128 -> 128`) tracking off-screen
   threats, projectile trajectories, and weapon cooldowns. Episode-boundary
   `done` flags zero the hidden state $h_{t-1}$ cleanly to prevent cross-episode
   leakage.
4. **Stateless ONNX Wrapper**: `ShooterAgentOnnxWrapper` exposes explicit
   `(ego, entities, entity_mask, h_in)` to
   `(move_logits, aim_xy, fire_logit, dash_logit, value, h_out)`
   I/O verified to `< 1e-4` parity against PyTorch in `onnxruntime`.

## 4. Training Pipeline: BC Warm-Start & Recurrent PPO

### 4.1 Behavioral Cloning (BC) Trajectory Compiler

Human gameplay captured in-browser via `StarEaterBcRecorder` (`F8` toggle) is
validated and split into `train.jsonl` / `val.jsonl` by
`lemgendary-datasets/tools/compile_shooter_trajectories.py`.

### 4.2 Recurrent PPO with Generalized Advantage Estimation

`training/rl/shooter_ppo.py` optimizes the clipped surrogate objective with
GAE($\gamma = 0.99$, $\lambda = 0.95$), gradient clipping (`0.5`), and an
entropy-collapse guard (`min_entropy = 0.15`):

$$
\mathcal{L}^{\text{CLIP}}(\theta) = \mathbb{E}_t \left[
\min\left(
  r_t(\theta)\hat{A}_t,
  \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_t
\right)
\right]
$$

Training executes directly against `StarEaterRetro`'s deterministic Node.js
physics bridge (`scripts/headless_bridge.mjs`), importing the exact
`shared/ship-flight-physics.js` module for zero sim-to-real drift. A 4-stage
progressive curriculum (`--curriculum`) advances automatically through
`stage1_campaign` (`campaign`), `stage2_defensive` (`autopilot`, `shepherd`),
`stage3_endless` (`ant`, `hunter`, `assassin`), and `stage4_skynet`
(`admiral`).

## 5. SOTA Targets & Deployment Matrix

| Metric | Target | Enforcement |
| :--- | :--- | :--- |
| **Win Rate** | `>= 0.75` | `unified_models_v2.yaml` |
| **Mean Episode Reward** | `>= 50.0` | `metrics.csv` Monotonic Ratchet |
| **Policy Entropy** | `>= 0.15` | PPO Entropy-Collapse Guard |
| **ONNX Parity Error** | `< 1e-4` | `test_shooter_agent.py` |

Live browser deployment runs `shooter_agent_gru.onnx` via `StarEaterOnnxBot`
(`F9` autopilot toggle in `StarEaterRetro`), maintaining the 128-dim GRU hidden
state across frames.
