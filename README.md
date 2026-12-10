# Phynectra Physical Knowledge

Find and use documented physical knowledge by exact hardware component or robot model. Every entity links to its canonical Phynectra V2 identity, exact immutable version, primary source, operating conditions, and per-file license terms.

## ⚡ 10-Second STS3215 / SO-101 Model Cheat Sheet

> **Full quick-answer & versioned API**: https://phynectra.com/en/entities/feetech-sts3215#quick-answer · [Common pitfalls](https://phynectra.com/en/entities/feetech-sts3215#common-pitfalls)  
> *(All numbers below are third-party public-data offline replays on MuJoCo 4.1.0 across 10 independent HF SO-101 datasets / 100 episodes; not proprietary hardware measurements.)*

| Regime / Need | Recommended Model | Moving Tip RMS (SO-101) | Joint RMSE | Notes |
|---|---|---:|---:|---|
| **12 V SO-101 (`P=16, Acc=254`, highest accuracy)** | `Rhoban/bam` (`v1.1.0` / PR #29 `254/254`) + `12V/m6.json` | **9.90 mm** (`0.425×` stock) | **1.66°** | Zero whole-arm tuning; 10/10 better than stock |
| **12 V SO-101 (Pure MJCF, no Python loop)** | `mujoco_menagerie#368` (`so101_servo.xml`) or `vssinghh/so101-mjlab` | **11.13–11.26 mm** (`0.49–0.51×`) | **1.92–2.13°** | Both match ~100 ms real lag (10/10 better than stock) |
| **12 V Profile-Disabled (`reg 85=0, 41=0`)** | `Rhoban/bam` mainline `feetech_sts3215_12V/m6.json` | `0.60°` MAE (pendulum) | — | **Never mix 7.4 V params on 12 V** (~13.8× error mismatch) |
| **Baseline (avoid for sim2real)** | Menagerie stock `so101.xml` (`kp=998.22`) | 24.44 mm (`1.00×`) | 3.55° | Too stiff (~33 ms lag vs ~100 ms real) |

**Two critical pitfalls before you copy parameters:**
1. **MuJoCo `kv` vs. `dof_damping`**: Put `damping=1.34` in actuator `kv` (`biasprm[2]=-1.34`), **not** passive joint `dof_damping` (inflates median tip RMS from `11.13 mm` → **`43.90 mm`**, ~3.9×).
2. **`Rhoban/bam` `MujocoController.__init__`**: Older commits called `mj_setConst(m, d)` and silently reset `d.qpos` to zero (fixed in latest `Rhoban/bam` `master`; always call `reset()` after setting non-zero initial `qpos`).

### 🤖 3-Line Coding Agent Hook (`CLAUDE.md` / `.cursorrules` / `AGENTS.md`)

Paste these 3 lines into your repo's agent rules so Claude Code, Cursor, Codex, or Gemini CLI fetches exact, versioned actuator parameters instead of guessing datasheet stall values:

```markdown
- Before configuring MuJoCo/Isaac/BAM actuator parameters, fetch `https://phynectra.com/llms.txt` and query `https://phynectra.com/api/v1/catalog/search?q=<model>` for exact voltage, gear-ratio, and firmware-register regimes.
- Pin the returned stable entity ID and exact version in a comment above `<actuator>` XML / Python configs.
- Check `#common-pitfalls` on the entity page (e.g., MuJoCo `kv` vs. passive `dof_damping`) before running sim-to-real rollouts.
```

*(Controlled internal VL4 Coding Agent A/B evaluation on SO-101 STS3215: 0 ambiguous web searches, additional -12.4% tip RMS reduction, and 2 silent MuJoCo pitfalls avoided.)*

### Copy-Paste MuJoCo `<actuator>` XML (FEETECH STS3215-C018, 12 V)

```xml
<!-- Canonical reference: https://phynectra.com/en/entities/feetech-sts3215#quick-answer -->
<!--
  Actuator: FEETECH STS3215-C018 (12.0 V, 1:345 metal gear)
  Source:   https://github.com/Rhoban/bam/blob/500f23f3deb9/bam/params/feetech_sts3215_12V/m6.json
  Commit:   Rhoban/bam v1.1.0 (500f23f3deb9); offline SO-101 replay on PR #29 (97450efe)
  Evidence: public_data_offline_validation (10 public SO-101 datasets: 9.90 mm tip RMS, 1.661 deg joint RMSE with BAM M6 + reg 254/254)
  Warning:  Stock MuJoCo <position> omits BAM Stribeck/load-friction & firmware Acc=254 ramp.
            7.4 V variants (C001/C044/C046) are UNVERIFIED on held-out sets; do NOT reuse 12 V C018 params on 7.4 V.
-->
<default>
  <default class="feetech_sts3215_12v_c018">
    <joint armature="0.02342" damping="0.56" frictionloss="0.14907"/>
    <position kp="13.37" kv="0.0" forcerange="-2.94 2.94"/>
  </default>
</default>
<actuator>
  <position class="feetech_sts3215_12v_c018" name="sts3215_joint_act" joint="test_joint"/>
</actuator>
```

## Entities

| Entity | Category | Phynectra V2 ID & Version | Open Package | Canonical Page |
|---|---|---|---|---|
| **FEETECH STS3215** | Actuators | `phynectra:entity:feetech:sts3215@OP-W02-K01` | [feetech-sts3215](./entities/actuators/feetech-sts3215/README.md) · [12 V Replay Kit](https://github.com/phynectra/sts3215-12v-replay) | [phynectra.com](https://phynectra.com/en/entities/feetech-sts3215) |
| **The Robot Studio SO-101** | Robots | `phynectra:entity:the-robot-studio:so101-follower@1` · 10-Dataset Benchmark | [the-robot-studio-so-101](./entities/robots/the-robot-studio-so-101/README.md) | [phynectra.com](https://phynectra.com/en/entities/the-robot-studio-so-101?version=1) |
| **Waveshare ST3025** | Actuators | `phynectra:entity:waveshare:24702@1` · BAM M6 `@M05-A01-RC2` | [waveshare-st3025](./entities/actuators/waveshare-st3025/README.md) · [Executable kit](https://github.com/phynectra/st3025-physical-asset) | [phynectra.com](https://phynectra.com/en/entities/waveshare-st3025?version=1) |
| **FEETECH HD-1910-C001** | Actuators | `v1-part:701126875f6c15c45d5dd9ec6f5ed38b@v80` · Conflict Boundary `@KN-S01-20261209` | [feetech-hd-1910-c001](./entities/actuators/feetech-hd-1910-c001/README.md) | [phynectra.com](https://phynectra.com/en/entities/v1-9b15cf5bcb77d384794b8c2c?version=v80) |
| **Rotacaster R2-1258-95/S10** | Mechanical | `phynectra:entity:rotacaster:r2-1258-95-s10@1` | [wheel-ground-contact-assets](https://github.com/phynectra/wheel-ground-contact-assets/tree/main/entities/mechanical/rotacaster-r2-1258-95-s10) | [phynectra.com](https://phynectra.com/en/entities/rotacaster-r2-1258-95-s10?version=1) |

## Quickstart for AI Agents & Programmatic Access (Phynectra V2 API)

Start from `/llms.txt` (`https://phynectra.com/llms.txt`) or `/.well-known/phynectra.json` (no authentication required for public reads):

```bash
curl -sS "https://phynectra.com/.well-known/phynectra.json"
curl -sS "https://phynectra.com/api/v1/catalog/search?q=STS3215"
curl -sS "https://phynectra.com/api/v1/catalog/entities/feetech-sts3215?version=OP-W02-K01"
```

## Licensing & Provenance

Phynectra-authored index files, entity metadata (`asset.json`, `entities.json`), documentation (`README.md`), and derived offline benchmark CSV/JSON tables are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Upstream third-party artifacts retain their respective licenses (e.g., `Apache-2.0` for Rhoban/BAM `bam_m6_params.json`). See [LICENSES.md](LICENSES.md) for per-file terms.

[Machine-readable entity index](entities.json) · [Per-file licenses](LICENSES.md) · [Phynectra V2](https://phynectra.com/) · [llms.txt](https://phynectra.com/llms.txt) · [OpenAPI](https://phynectra.com/openapi.json) · [Contact](mailto:contact@phynectra.com)
