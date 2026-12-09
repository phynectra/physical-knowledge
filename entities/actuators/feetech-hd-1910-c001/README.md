# FEETECH HD-1910-C001 — Specification Fact Card & Dual-Source BAM Parameter Conflict Boundary

- **Phynectra Entity ID**: `v1-part:701126875f6c15c45d5dd9ec6f5ed38b` (`version: v80`)
- **Conflict Boundary Record**: `phynectra:kns01:conflict:kns01-KN-S01-B01-held-1` (`version: KN-S01-20261209`)
- **Canonical Page**: https://phynectra.com/en/entities/v1-9b15cf5bcb77d384794b8c2c?version=v80
- **Machine Discovery**: https://phynectra.com/.well-known/phynectra.json

## Manufacturer Specifications (`v80`)

| Property | Value | Evidence Role |
|---|---|---|
| Voltage | `5–8.4 V` | Manufacturer specification |
| Torque | `≈0.98 N·m @ 6 V (10 kgf·cm)` | Manufacturer specification |
| Speed | `110 rpm (0.09 s/60°)` | Manufacturer specification |
| Dimensions | `34 × 20 × 23 mm` | Manufacturer specification |
| Mass | `22.5 ± 2 g` | Manufacturer specification |
| Interface | `TTL serial bus` | Manufacturer specification |

## Open Dynamics Modeling Conflict (Unresolved — Raw Logs Needed)

Two public BAM parameter sets exist for the HD-1910 (`7.4 V`):
1. **FEETECH Official BAM M1–M6 JSONs** (`phynectra:kns01:asset:asset_ftservo_hd1910_m1_m6@KN-S01-20261209`, external pointer)
2. **LuwuDynamics `1910_m6.json`** (`phynectra:kns01:asset:asset_luwu_hd1910_m6@KN-S01-20261209`, external pointer)

**Conflict Boundary**: These two parameter sets disagree significantly on **`R`**, **`command_delay`**, **`friction_viscous`**, and **`load_friction_motor`**. **Neither source publishes raw pendulum logs**, so independent offline arbitration is not yet possible without open raw bench trajectories or new physical bench testing.

## Boundaries & Rights

- **Source**: FEETECH official wiki (`https://github.com/ftservo/ftservo-wiki/blob/main/docs/en/products/models/hd-1910-c001/main.md`, retrieved `2026-12-07T19:18:45.012Z`).
- **Files**: No third-party PDF, CAD, image, or unverified-license parameter files are redistributed here. Factual metadata and conflict boundaries are licensed under `CC-BY-4.0`.

## Fetch Exact Versions via Phynectra V2 API

```bash
curl -sS "https://phynectra.com/api/v1/catalog/entities/v1-part:701126875f6c15c45d5dd9ec6f5ed38b?version=v80"
curl -sS "https://phynectra.com/api/v1/catalog/knowledge/kns01-kn-s01-b01-held-1?version=KN-S01-20261209"
```
