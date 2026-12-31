# ShooterAgentGRU: Recurrent Actor-Critic Architecture Specification

**Category:** Category 10 REINFORCEMENT LEARNING | Architecture of LemGendary AI
**Author:** Lem Treursic
**Version:** `v16.9.351-STABLE`
**Target Hardware:** NVIDIA GeForce GTX 1650 / T4 / Browser WebAssembly (ONNX)

---

## Table of Contents

- [1. Abstract](#1-abstract)
- [2. Observation & Action Manifold](#2-observation--action-manifold)
- [3. Neural Architecture & Temporal Memory][s3]
- [4. Training Pipeline: BC Warm-Start & Recurrent PPO][s4]
- [5. Recurrent PPO Pathologies & Best Practices][s5]
- [6. SOTA Targets, Part 2 & Wingmen Results][s6]

[s3]: #3-neural-architecture--temporal-memory
[s4]: #4-training-pipeline-bc-warm-start--recurrent-ppo
[s5]: #5-recurrent-ppo-pathologies--best-practices
[s6]: #6-sota-targets-part-2--wingmen-results

---

## 1. Abstract

The **LemGendary ShooterAgentGRU** (`shooter_agent_gru`, `0.4905M` parameters)
is a lightweight, recurrent actor-critic reinforcement learning architecture
engineered for real-time top-down arcade shooter control in `StarEaterRetro`.
Rather than consuming raw screen pixels, the agent ingests a
permutation-invariant structured entity set alongside ego-centric ship
telemetry, compresses temporal context through a single-layer Gated Recurrent
Unit (GRU), and outputs multi-head discrete and continuous controls at
sub-millisecond latency in `onnxruntime-web`.

This revision documents the v2 real-bridge architecture (`training-bridge.ts`),
the 10-role expansion (campaign/survival roles `0..6` with frozen `admiral` row
`6`, plus wingmen roles `7..9`: `berserker`, `sentinel`, `pirate`), S2
`ShooterRLGovernor` defaults, sequence-unrolled behavioral cloning (BC) with
cooldown-preserving fire masking, Part 2 (`v0.130.1`) campaign evaluation, and
Stage 2 multi-role PPO results.

## 2. Observation & Action Manifold

### 2.1 Ego-Centric, Status, Role & Entity-Set Inputs

At each simulation step $t$, `StarEaterRetro`'s `scripts/training-bridge.ts`
emits structured tensors:

- **Ego Vector** $e_t$: normalized ship position, velocity, heading
  $(\cos\theta, \sin\theta)$, hull/shield integrity, cooldown timers (including
  weapon cooldown `ego[8]` and Berserker recharge flag `ego[9]`), wave index,
  and entity counts.
- **Status Vector** $s_t \in \mathbb{R}^{21}$: live status effects and tactical
  state flags emitted by the v2 bridge.
- **Role ID** $r_t \in \{0, \dots, 9\}$: learned embedding selector for the 10
  roles (`campaign`, `autopilot`, `shepherd`, `ant`, `hunter`, `assassin`,
  `admiral`, `berserker`, `sentinel`, `pirate`).
- **Entity Matrix** $X_t \in \mathbb{R}^{32 \times 8}$: the 32 nearest
  entities (enemies, projectiles, collectables) encoded in player-relative
  coordinates.
- **Entity Mask** $m_t \in \{0, 1\}^{32}$: binary validity mask preventing
  padded slots from polluting pooled scene features.

### 2.2 Multi-Head Action Space

The policy produces six synchronized action heads plus a scalar state-value
critic $V_\phi(s_t, h_t)$:

- **Movement (`move_logits`)**: 9-way categorical distribution (idle + 8
  compass directions).
- **Aim (`aim_xy`)**: bounded continuous 2D unit aim vector via $\tanh$.
- **Fire (`fire_logit`)**: Bernoulli trigger for the StarBlaster.
- **Dash / Shield (`dash_logit`)**: Bernoulli trigger for evasive impulse.
- **Ion (`ion_logit`)**: Bernoulli trigger for wingman/ship ion ability.
- **Beam (`beam_logit`)**: Bernoulli trigger for wingman/ship beam ability.

When `ego[9] == 1` (Berserker recharging), `aim_xy` remains unmasked so the
nose still turns, while `fire`, `ion`, and `beam` are masked to `0`.

## 3. Neural Architecture & Temporal Memory

1. **Role-Conditioned Ego Encoder**: 10-role learned embedding (dim 16; row
   `6` `admiral` kept frozen/untrained for the dedicated `lemnet_admiral`
   model) concatenated with `ego` and `status[21]` into a `LayerNorm + SiLU`
   MLP.
2. **Gated Soft-Attention Entity-Set Encoder**: shared per-entity MLP
   aggregated via masked soft-attention pooling so imminent projectiles and
   priority collectables receive higher weight:
   $$
   \alpha_i = \text{softmax}_i\left(w_a^\top f_\theta(X_{t,i}) + \log m_{t,i}\right),
   \quad z_{\text{ent}} = \sum_{i=1}^{32} \alpha_i f_\theta(X_{t,i})
   $$
3. **Temporal Backbone**: 1-layer GRU tracking off-screen threats, projectile
   trajectories, and cooldowns. Episode-boundary `done` flags zero the hidden
   state $h_{t-1}$ cleanly to prevent cross-episode leakage.
4. **Stateless ONNX Wrapper**: exports explicit `(ego, status, role_id,
   entities, entity_mask, h_in)` to `(move_logits, aim_xy, fire_logit,
   dash_logit, ion_logit, beam_logit, value, h_out)` with `10` role rows so
   the merged game can dispatch wingmen (`7..9`) safely.

## 4. Training Pipeline: BC Warm-Start & Recurrent PPO

### 4.1 Sequence-Unrolled Wingmen BC (`wingmen_pipeline.py`)

Stage 1 behavioral cloning warm-starts wingmen roles `7..9` from `pilot="rules"`
demonstrations mixed with ~25% campaign self-distillation steps from the Part 2
checkpoint. Three safeguards prevent closed-loop collapse:

1. **Truncated-BPTT Unrolling (`seq_len=64`)**: episodes are unrolled in
   contiguous chunks carrying `h_out.detach()`, eliminating the hidden-state
   drift caused by `T=1, h_in=0` training.
2. **Cooldown-Preserving Fire Mask (`_compute_bc_fire_mask`)**: excludes
   `ego[8] <= 1e-6` cooldown-drop suppression so `87-99%` of positive `fire=1`
   labels are preserved.
3. **Bounded Per-Role BCE `pos_weight`**: caps positive-class weighting at
   `max_weight=4.0` to prevent logit overshoot.

### 4.2 Recurrent PPO with S2 Governor Defaults

`training/rl/shooter_ppo.py` optimizes the clipped surrogate objective with
GAE($\gamma = 0.99$, $\lambda = 0.95$), gradient clipping (`0.5`), and KL early
stopping (`target_kl = 0.03`):

$$
\mathcal{L}^{\text{CLIP}}(\theta) = \mathbb{E}_t \left[
\min\left(
  r_t(\theta)\hat{A}_t,
  \text{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon)\hat{A}_t
\right)
\right]
$$

`ShooterRLGovernor` (`training/rl/shooter_governor.py`) now defaults to the
Part 2 winning S2 profile (`lr=1e-4`, `min_lr=1e-5`, `target_kl=0.03`,
`n_envs=12`, `rollout_steps=1536`, `use_per_role_adv_norm=True`), optional
`stage5_wingmen` (`--include-wingmen` / `include_wingmen=True`), and explicit
`record_eval_dod()` / `all_dod_met()` gates.

## 5. Recurrent PPO Pathologies & Best Practices

1. **Orthogonal Initialization (`gain=0.01` on policy heads)**: prevents early
   logit saturation and deterministic corner-lock.
2. **Stored Rollout Hidden States + Contiguous TBPTT**: avoids mid-episode
   `h_0 = 0` hidden-state drift.
3. **Value-Function Clipping**: shields the shared GRU backbone from
   reward-spike shocks.
4. **KL-Divergence Early Stopping (`target_kl = 0.03`)**: aborts PPO epochs
   when approximate KL exceeds the trust region.
5. **Campaign Forgetting Floor**: paired 300-run evaluation (`10001..10020` x
   `L1..L15`) requires the lower end of the 95% bootstrap CI to stay at or
   above `-0.05` relative to the Part 2 baseline before promoting wingmen.
6. **Wingmen Separation Boundary**: wingmen roles `7..9` use different
   observations and controls than the player ship. A future player-ship
   autopilot (`berserker`, `sentinel`, `pirate` styles) requires expanding the
   model from `10` to `13` roles (`player_berserker=10`,
   `player_sentinel=11`, `player_pirate=12`).

## 6. SOTA Targets, Part 2 & Wingmen Results

| Metric | Target | Enforcement |
| :--- | :--- | :--- |
| **Win Rate** | `>= 0.75` | `unified_models_v2.yaml` |
| **Mean Episode Reward** | `>= 18.0` | Monotonic Ratchet (per 512 steps) |
| **Policy Entropy** | `>= 0.15` | `ShooterRLGovernor` + Entropy Shield |
| **ONNX Parity Error** | `< 1e-4` | `test_shooter_agent.py` |
| **Campaign Forgetting** | `CI_low >= -0.05` | 300 runs (`10001..10020`) |

### 6.1 Measured Part 2 Campaign Results (`v0.130.1`, `8b352b30`)

Six 750k-step runs (`A/B/C` x seeds `43/44`) evaluated on 300 held-out runs
(`10001..10020` x `L1..L15`, `sample_t05`, `max_steps=10800`):

- **Baseline `START`**: star levels `0.1833` (`med_items=6.0`), mini bosses
  (`L7, L11`) `30.0%` beaten (`55.4%` HP removed), big boss (`L15`) `0.0%`
  beaten (`9.0%` HP removed).
- **Winning Recipe A (`gamma=0.99`, `extra_life_penalty=0.0`)**: star levels
  `0.4250 / 0.4750`, mini bosses `80-85%` beaten, big boss `5-10%` beaten.
  Neither `B` (`gamma=0.997`) nor `C` (`extra_life_penalty=-1.65`) beat `A`.

### 6.2 Measured Stage 2 Multi-Role PPO Results (`1,201,152` steps)

Evaluated from `stage2_latest.pth` on `c0c84423` / `59e19967`:

- **Campaign L1-L15 (`300` runs vs `A_s43_latest`)**: star levels improved
  `0.4417 -> 0.5875` (`med_items 9.0 -> 10.0`, paired CI
  `+0.1458 [+0.0500, +0.2417]`, `PASS=True`), mini bosses `85.0% -> 97.5%`
  beaten (`97.7%` HP removed), big boss L15 `10.0% -> 35.0%` beaten (`77.7%`
  HP removed).
- **Wingmen (`30001..30100`, 100 calls/role vs `rules`)**:
  - `berserker`: mean reward `5.090` vs `12.611` (`dmg=58.88`, `dest=1.0%` vs
    `2.0%`).
  - `sentinel`: mean reward `-0.510` vs `9.396` (`blk=0.37`, `dest=12.0%` vs
    `28.0%`).
  - `pirate`: mean reward `50.338` (median `55.054` vs `54.026`,
    `col=21.66` vs `21.50`, `dest=30.0%` vs `4.0%`, failing the `+10 pp`
    destroyed margin).

### 6.3 Model RL Performance

In live `StarEaterRetro` gameplay, `stage2_latest.pth` significantly advances
Campaign L1-L15 star clearing, mini-boss defeat rate, and L15 boss damage.
Among wingmen roles, `pirate` already exceeds the `rules` baseline on median
reward and items collected but requires survival hardening to bring
`destroyed%` inside the `rules + 10 pp` margin; `berserker` and `sentinel`
remain below `rules` and are scheduled for continued governed PPO training.
<!-- AUTO-CHARTS-START -->
## Training Curves & Model RL Performance

### Telemetry Charts & Analysis (`shooter_agent_gru`)

#### Metrics Curve

![shooter_agent_gru metrics](../assets/charts/shooter_agent_gru/metrics_curves.png)

Across 8694 recorded legacy v1 rows (up to Epoch 8694), telemetry reports
`Train_Loss=-0.0972`, `Val_Loss=-0.0972`, `LR=0.0001`, `WinRate=0.0000`,
`MeanEpisodeReward=-5.6986`, `PolicyEntropy=-0.6870` against SOTA targets.
Current v2 Part 2 and Stage 2 PPO checkpoints live in scratch artifacts until
promoted into `LemGendaryModels/shooter_agent_gru/`.

#### History Curve

![shooter_agent_gru history](../assets/charts/shooter_agent_gru/history_curves.png)

The epoch-level history log (8694 rows) tracks checkpoint progression,
learning-rate annealing, and loss stability across the full v1 run.

#### Multi-Head Diagnostics

![shooter_agent_gru head metrics](../assets/charts/shooter_agent_gru/head_metrics_curves.png)

Per-head telemetry tracks individual policy heads separately against canonical
Head Readiness gates so lagging or collapsed heads are detected and nudged.

#### Model RL Performance

In `StarEaterRetro`, `stage2_latest.pth` reaches `0.5875` star-level clearing,
`97.5%` mini-boss clears, and `35.0%` L15 big-boss clears. Wingmen `pirate`
beats `rules` on median reward (`55.054` vs `54.026`) while remaining above the
`destroyed%` margin (`30.0%` vs `4.0%`).
<!-- AUTO-CHARTS-END -->
