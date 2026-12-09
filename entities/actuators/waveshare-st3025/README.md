---
language:
  - en
license: apache-2.0
pretty_name: Waveshare ST3025 BAM M6 Dynamics Parameters & MuJoCo Replay Metrics
tags:
  - robotics
  - physical-knowledge
  - actuator
  - mujoco
  - sim2real
  - bam
  - st3025
  - phynectra
size_categories:
  - n<1K
---

# Waveshare ST3025 — BAM M6 Dynamics Parameters & Holdout Replay Metrics

- **Phynectra Entity ID**: `phynectra:entity:waveshare:24702` (`version: 1`)
- **BAM M6 Asset ID**: `phynectra:robotics:waveshare-st3025-m6` (`version: M05-A01-RC2`)
- **Canonical Page**: https://phynectra.com/en/entities/waveshare-st3025?version=1
- **Machine Discovery**: https://phynectra.com/.well-known/phynectra.json

## Included Files & Per-File Licenses

| File | SHA-256 | License | Role |
|---|---|---|---|
| `data/bam_m6_params.json` | `3517ebbede635a0b9e4f17f002cfd59ca9f40de4222278c03c3cbfdf7de9a4ed` | `Apache-2.0` | Upstream Rhoban/BAM M6 actuator parameters (commit `279c4828c466e7e19b631c45203b0e3582be9869`) |
| `data/replay_verification.json` | `98b564cdc7863acad45d0112833666d130fc3c171c403cb818a90f5aa5b84aca` | `CC-BY-4.0` | Phynectra 35-trial MuJoCo 3.3.7 software replay comparison (`m1` mean MAE `1.5302°` vs. `m6` mean MAE `1.1373°`) |
| `asset.json` & `README.md` | — | `CC-BY-4.0` | Phynectra open-asset metadata and provenance |

> **Restricted Raw Recordings Excluded**: The raw bench recording archive (`waveshare_st3025_raw.zip`, `phynectra:m02:st3025-raw-recordings`) is **not** redistributed here because upstream redistribution rights are unverified. Obtain raw recordings directly from the original author release: https://github.com/i1Cps/duck_mini_pro_headless/releases/tag/st3025-bam-data-v1 .

## Evidence Role & Boundaries

- **Manufacturer specifications** (Waveshare wiki, SKU `24702`): `6–12.6 V` (12 V typ.), `3.92 N·m @ 12 V` stall torque, `85 rpm @ 12 V` no-load speed, TTL serial (`1 Mbps`), `40 × 20 × 40 mm`.
- **Published third-party model fit**: Rhoban BAM M6 (`Apache-2.0`, 16 parameters). JSON values do not encode units and must be interpreted via the pinned BAM runtime.
- **Phynectra software replay**: Derived comparison in `MuJoCo 3.3.7` (`holdout_kp=8`, `step_s=0.005`, 35 single-axis pendulum trials, `11.8–12.2 V`). Not new physical hardware testing.
- **Not verified**: Hardware revision, firmware revision, OEM manufacturing entity (FEETECH relationship unconfirmed on record), thermal derating, multi-gain behavior, and whole-robot closed-loop validation.

## Programmatic Access via Phynectra V2 API

```bash
curl -sS "https://phynectra.com/api/v1/catalog/entities/waveshare-st3025?version=1"
curl -sS "https://phynectra.com/api/v1/catalog/knowledge/st3025-bam-m6?version=M05-A01-RC2"
```
