---
language:
  - en
license: cc-by-4.0
pretty_name: FEETECH STS3215 & SO-101 Cross-Regime Offline Actuator Benchmark
tags:
  - robotics
  - physical-knowledge
  - actuator
  - sts3215
  - so101
  - mujoco
  - sim2real
  - bam
  - phynectra
size_categories:
  - n<1K
configs:
  - config_name: v2_so101_whole_arm
    default: true
    data_files:
      - split: test
        path: data/so101_v2_whole_arm_benchmark.csv
  - config_name: v1_pendulum_holdout
    data_files:
      - split: test
        path: data/sts3215_v1_pendulum_benchmark.csv
  - config_name: pr29_profile_6unit
    data_files:
      - split: test
        path: data/sts3215_pr29_profile_benchmark.csv
  - config_name: v3_robo9_crosscheck
    data_files:
      - split: test
        path: data/sts3215_v3_robo9_crosscheck.csv
---

# FEETECH STS3215 — Cross-Regime Offline Actuator Benchmark & Integration Guide

- **Phynectra Canonical Entity**: https://phynectra.com/en/entities/feetech-sts3215 (`phynectra:entity:feetech:sts3215@OP-W02-K01`)
- **Connected Robot**: [The Robot Studio SO-101](https://phynectra.com/en/entities/the-robot-studio-so-101?version=1) (`phynectra:entity:the-robot-studio:so101-follower@1`)
- **Machine Discovery**: https://phynectra.com/.well-known/phynectra.json · [OpenAPI](https://phynectra.com/openapi.json)
- **License**: `CC-BY-4.0` (derived offline benchmark summary tables & metadata; upstream model/data links retain their original licenses)

> **Evidence Boundary**: All metrics in this package are **independent offline replays of third-party public datasets** (`MuJoCo 4.1.0` & `Rhoban/bam` ODE), **not** proprietary physical hardware measurements by Phynectra.

## Key Finding: No One-Size-Fits-All STS3215 Model

Actuator accuracy depends strongly on **supply voltage (`7.4 V` vs `12 V`)**, **gear-ratio suffix (`1:345` vs `1:191`/`1:147`)**, and **firmware acceleration profile registers (`reg 41/85/86`)**:

1. **SO-101 Whole-Arm Open-Loop Replay (`data/so101_v2_whole_arm_benchmark.csv`)** — 10 independent public Hugging Face SO-101 datasets (100 episodes, LeRobot default `P=16, Acc=254, Max_Torque=500`, 9 at 30 fps ±33.3 ms & 1 at 20 fps ±50 ms; CC-BY-NC excluded):
   - **`BAM 12V M6 (P=16) + PR #29 (reg 254/254)`**: **9.90 mm** moving tip RMS (**0.425×** stock `24.44 mm`), **1.661°** joint RMSE, **10/10** better than stock (zero whole-arm tuning).
   - **`BAM 12V M6 (P=16, mainline profile-disabled, fixed init)`**: **10.71 mm** / **2.016°** (10/10).
   - **`vssinghh/so101-mjlab` (pure MJCF)**: **11.13 mm** (**0.488×** stock) / **2.127°** (10/10).
   - **`mujoco_menagerie#368` (pure MJCF PID)**: **11.26 mm** (**0.508×** stock) / **1.924°** (10/10).
2. **12 V Profile-Disabled Single-Joint Holdout (`data/sts3215_v1_pendulum_benchmark.csv`)** — `Rhoban/bam` PR #20 (`kp=8`, 24 held-out trials, `reg 85=0/41=0`):
   - `BAM 12V M6` achieves **10.48 mrad (0.601°)** MAE (`MuJoCo CPU: 10.67 mrad`).
   - `BAM 7.4V M6` degrades **13.8×** (`144.92 mrad`), confirming 7.4 V parameters do not transfer to 12 V.
3. **6-Servo Cross-Unit Generalization (`data/sts3215_pr29_profile_benchmark.csv`)** — `Rhoban/bam` PR #29 (`97450efe`, 200 out-of-sample logs):
   - F1 5-load mean MAE drops **21.04 → 7.89 mrad (2.67×)** with profile enabled; across 6 independent servos (`F1–F6` at `0.19 N·m`), MAE clusters tightly at **4.95–5.49 mrad** (total spread `0.54 mrad`).
4. **Static Backlash & Torque Limit Crosscheck (`data/sts3215_v3_robo9_crosscheck.csv`)** — Robo9 (Zenodo `19261714`, `CC-BY-4.0`):
   - Measured `0.87°` backlash on STS3215-C018 (~74% above `<=0.5°` datasheet claim) and `~1.47 N·m` dynamic torque (matching LeRobot's 50% `Max_Torque_Limit=500` and `vssinghh` `forcerange=±1.47 N·m`).

## Two Critical Simulator Integration Pitfalls

1. **MuJoCo `kv` vs. `dof_damping`**: Placing `damping=1.34` into passive joint `dof_damping` instead of actuator velocity feedback `kv` (`biasprm[2]=-1.34`, bounded by `forcerange=±1.47 N·m`) inflated SO-101 median moving tip RMS from **11.13 mm** to **43.90 mm (~3.9×, range 20–80 mm)**.
2. **`Rhoban/bam` `MujocoController.__init__`**: Line 82 of `bam/mujoco.py` calls `mujoco.mj_setConst(m, d)`, silently resetting `d.qpos` back to `qpos0`. Construct `MujocoController` **before** setting non-zero initial `d.qpos` + `mj_forward` + `reset()`.

## Programmatic Access via Phynectra V2 API

```bash
curl -sS "https://phynectra.com/.well-known/phynectra.json"
curl -sS "https://phynectra.com/api/v1/catalog/entities/feetech-sts3215?version=OP-W02-K01"
```
