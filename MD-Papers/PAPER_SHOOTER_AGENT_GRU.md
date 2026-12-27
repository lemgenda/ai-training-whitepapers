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
- [5. Recurrent PPO Pathologies & Best Practices][s5]
- [6. SOTA Targets & Deployment Matrix](#6-sota-targets--deployment-matrix)

[s3]: #3-neural-architecture--temporal-memory
[s4]: #4-training-pipeline-bc-warm-start--recurrent-ppo
[s5]: #5-recurrent-ppo-pathologies--best-practices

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
2. **Gated Soft-Attention Entity-Set Encoder**: shared per-entity MLP
   (`8 -> 128 -> 128`) aggregated via masked soft-attention pooling so
   imminent projectiles receive exponentially higher weight than distant
   entities:
   $$
   \alpha_i = \text{softmax}_i\left(w_a^\top f_\theta(X_{t,i}) + \log m_{t,i}\right),
   \quad z_{\text{ent}} = \sum_{i=1}^{32} \alpha_i f_\theta(X_{t,i})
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

## 5. Recurrent PPO Pathologies & Best Practices

Recurrent PPO (GRU + Actor-Critic) is sensitive to code-level implementation
details documented in *The 37 Implementation Details of PPO* and POMDP TBPTT
literature. The LemGendary RL pipeline enforces six mandatory safeguards:

1. **Orthogonal Initialization (`gain=0.01` on policy heads)**: Prevents early
   logit saturation and deterministic corner-lock at epoch 1.
2. **Stored Rollout Hidden States + Contiguous TBPTT ($L = 32$)**: Re-zeroing
   $h_0 = 0$ mid-episode causes severe hidden-state drift. Rollouts store
   $h_{\text{start}}$ at every step and optimize contiguous $L = 32$ chunks.
3. **Value-Function Clipping**: Clips critic predictions around $V_{\text{old}}$
   to protect the shared GRU backbone from reward-spike shocks.
4. **KL-Divergence Early Stopping (`target_kl = 0.03`)**: Aborts remaining PPO
   epochs when approximate KL exceeds the trust region.
5. **Reward-Gated Curriculum & Dense Shaping**: Locks training on
   `stage1_campaign` until mastery (`>= 50%` of SOTA) and pairs wall-hugging
   penalties (`-0.05/tick`) with dense star-approach shaping.
6. **Field Lessons (`StarEaterRetro`)**: Action-key schema mismatches silently
   zeroed movement during early runs; strict protocol alignment, self-contained
   ONNX export (`external_data=False`), and optional human BC warm-start (`F8`)
   resolved both training stagnation and browser WASM deployment.

## 6. SOTA Targets & Deployment Matrix

| Metric | Target | Enforcement |
| :--- | :--- | :--- |
| **Win Rate** | `>= 0.75` | `unified_models_v2.yaml` |
| **Mean Episode Reward** | `>= 18.0` | Monotonic Ratchet (512-step rollout) |
| **Policy Entropy** | `>= 0.15` | `ShooterRLGovernor` + PPO Entropy Shield |
| **ONNX Parity Error** | `< 1e-4` | `test_shooter_agent.py` |

`ShooterRLGovernor` (`training/rl/shooter_governor.py`) manages progress-based
LR/entropy/aim-noise annealing (`3e-4 -> 5e-5`, `0.01 -> 0.001`,
`aim_std: 0.25 -> 0.08`), stagnation exploration
nudges, 20% anti-forgetting curriculum replay (every 5th epoch on stages 2-4
revisits an earlier mastered stage), a progressive rollout horizon ladder
(`512 -> 1024 -> 2048` steps read dynamically from `unified_models_v2.yaml`
with per-512-step reward normalization), and SOTA-gated unlimited auto-extend.
In `training/rl/shooter_ppo.py`, `ppo_update()` trains all 4 policy heads
(`move_logits`, `fire_logit`, `dash_logit`, `aim_xy`) with full 5-component
actions (`move_dir`, `aim_x`, `aim_y`, `fire`, `dash`), shuffles TBPTT chunk
order per PPO epoch, and uses Smooth-L1 (`F.smooth_l1_loss`) for the clipped
critic objective. `collect_batched_rollout()` steps `n_envs` (default 4)
parallel environments — auto-discovering
`StarEaterRetro/scripts/headless_bridge.mjs` when `node` is available — with a
single batched GRU forward pass. `OpponentLeaguePool`
(`training/rl/opponent_pool.py`) provides active self-play opponent steering
on `stage4_skynet` (50% latest self, 30% historical, 20% scripted bot),
`ShooterGymEnv` enforces 1:1 observation feature-index parity with
`headless_bridge.mjs` (which spawns `rusher`, `sniper`, `standard`, and
every-5th-wave `boss` archetypes, typed priority collectables — `powerup`
`2.0`, `bonus_star` `1.5`, `star` `1.0` in `entities[:, 6]` — and
speed-weighted `shipTier` 1-5 upgrade bonuses that reward rushing ship
upgrades early) plus domain randomization and PBRS. `RunningMeanStd`
normalizes ego observations live in `collect_batched_rollout()`, persists to
`checkpoints/obs_rms.pt` on resume, and is baked directly into the exported
FP32/FP16 ONNX graphs via `_NormalizedShooterOnnxWrapper` so `StarEaterOnnxBot`
receives identical
normalization in the browser. `train_shooter.py` wires parallel bridges,
periodic league snapshots, `stage_bests.json` resume persistence (with
`0.50 * sota_target` mastery scaling and `5e-5` LR cap for adversarial
`stage4_skynet`, freezing ship-pilot heads on `admiral` epochs to prevent
catastrophic forgetting), universal `LEM_RESUME_FROM_BEST=1` /
`LEM_FRESH_START=1` flags, per-head epoch diagnostics (`MoveEntropy`,
`MoveTop1`, `AimNorm`, `FireRate`, `DashRate`, `ValueLoss`) in
`head_metrics.csv`, and automatic per-head governor nudging (`move_ent_scale`,
`move_lr_mult`, `fire_ent_scale`, `dash_ent_scale`, `aim_norm_reg`).

### 6.1 Per-Role Definition of Done & DoD-Driven Governor

To prevent single-epoch or single-role flukes from declaring SOTA complete,
`ShooterRLGovernor` enforces a strict 5-role Definition of Done across
`campaign`, `shepherd`, `autopilot`, `assassin`, and `admiral`:

| Gate | Target | Scope |
| :--- | :--- | :--- |
| **Move Entropy** | `0.25 - 1.20` | All 5 roles (`_heads_pass`) |
| **Move Top-1** | `>= 0.55` | All 5 roles (`_heads_pass`) |
| **Aim Norm** | `0.75 - 1.38` | All 5 roles (`_heads_pass`) |
| **Fire Rate** | `0.15 - 0.80` | All 5 roles (`_heads_pass`) |
| **Dash Rate** | `0.08 - 0.70` | All 5 roles (`_heads_pass`) |
| **Value Loss** | `<= 0.35` | All 5 roles (`_heads_pass`) |
| **Pilot Rew/WR** | `>= 18.0` / `>= 0.75` | Rolling 3-ep mean (pilots) |
| **Admiral Rew/WR** | `>= 10.0` / `>= 0.55` | Rolling 3-ep (`skynet`) |

Once all 4 curriculum stages are unlocked, `select_stage()` applies
`_weakest_role()` priority scheduling (60% of epochs target the role furthest
from DoD, prioritizing roles failing `heads_ready()`; 40% rotate all 5 roles
for anti-forgetting). All per-head nudges (`move_ent_scale` down to `0.0` with
anti-collapse boost `1.5` below `MoveEntropy < 0.35`, and `move_lr_mult` up to
`2.5x`) are computed from `self.role_heads[next_role]` to eliminate cross-role
bleed, while `stage4_skynet` uses a `1.5e-4` LR ceiling while `admiral` reward
is negative (tightening to `5e-5` once positive), receives a 1-in-20 epoch
anti-forgetting check-in during pilot stages, and applies `aim_norm_reg = 0.03`
whenever `AimNorm > 1.35`. By Epoch `6026`, `assassin` (`MoveTop1 0.84`,
`MoveEntropy 0.63`), `admiral` (`0.71`, `0.97`), and `shepherd` (`0.67`,
`1.07`) all achieved `6 / 6` Head Readiness; by Epoch `8297`, all four pilot
roles crossed into positive reward and active wins (`autopilot` `+6.66` /
`37.8%` WR, `shepherd` `+5.31` / `31.3%` WR, `assassin` `+1.46` avg5,
`campaign` `+1.14` / `6.3%` WR, `ValueLoss 0.025-0.128`), with live readiness
surfaced on Desktop GUI model cards via the pinnable `Head Readiness` popover.
Live browser deployment runs `shooter_agent_gru.onnx` via `StarEaterOnnxBot`
(`F9` autopilot toggle in `StarEaterRetro`), maintaining the 256-dim GRU
hidden state across frames.

<!-- AUTO-CHARTS-START -->
## Training Curves & Model RL Performance

### Telemetry Charts & Analysis (`shooter_agent_gru`)

#### Metrics Curve

![shooter_agent_gru metrics](../assets/charts/shooter_agent_gru/metrics_curves.png)

Across 8694 recorded rows (up to Epoch 8694), the latest telemetry reports
`Train_Loss=-0.0972`, `Val_Loss=-0.0972`, `LR=0.0001`, `WinRate=0.0000`,
`MeanEpisodeReward=-5.6986`, `PolicyEntropy=-0.6870` against SOTA targets
(`win_rate: 0.75`, `mean_episode_reward: 18.0`, `policy_entropy: 0.15`). Dashed
horizontal lines mark each target with [PASS] or [PENDING] status in the
legend.

#### History Curve

![shooter_agent_gru history](../assets/charts/shooter_agent_gru/history_curves.png)

The epoch-level history log (8694 rows) tracks checkpoint progression,
learning-rate annealing, and loss stability across the full run, confirming
whether improvements are sustained rather than single-epoch variance.

#### Multi-Head Diagnostics

![shooter_agent_gru head metrics](../assets/charts/shooter_agent_gru/head_metrics_curves.png)

Per-head telemetry tracks individual policy/routing heads separately against
canonical Head Readiness gates so lagging or collapsed heads are detected and
nudged by the governor.

#### Model RL Performance

In live StarEaterRetro RL gameplay, autopilot and shepherd roles deliver
positive rolling rewards and active wave wins, while campaign, assassin, and
admiral continue sharpening movement decisiveness and combat survival toward
the 5-role Definition of Done.
<!-- AUTO-CHARTS-END -->
