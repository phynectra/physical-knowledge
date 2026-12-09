# Phynectra Physical Knowledge

Find and use documented physical knowledge by exact hardware component or robot model. Every entity links to its canonical Phynectra V2 identity, exact immutable version, primary source, operating conditions, and per-file license terms.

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
