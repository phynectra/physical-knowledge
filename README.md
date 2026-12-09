# Phynectra Physical Knowledge

Find and use documented physical knowledge by exact hardware component or robot model. Every entity links to its canonical Phynectra V2 identity, exact immutable version, primary source, operating conditions, and per-file license terms.

## Entities

| Entity | Category | Phynectra V2 ID & Version | Open Package | Canonical Page |
|---|---|---|---|---|
| **Waveshare ST3025** | Actuators | `phynectra:entity:waveshare:24702@1` · BAM M6 `@M05-A01-RC2` | [waveshare-st3025](./entities/actuators/waveshare-st3025/README.md) · [Executable kit](https://github.com/phynectra/st3025-physical-asset) | [phynectra.com](https://phynectra.com/en/entities/waveshare-st3025?version=1) |
| **FEETECH HD-1910-C001** | Actuators | `v1-part:701126875f6c15c45d5dd9ec6f5ed38b@v80` | [feetech-hd-1910-c001](./entities/actuators/feetech-hd-1910-c001/README.md) | [phynectra.com](https://phynectra.com/en/entities/v1-9b15cf5bcb77d384794b8c2c?version=v80) |
| **The Robot Studio SO-101** | Robots | `phynectra:entity:the-robot-studio:so101-follower@1` · `@M05-A01-RC2` | [the-robot-studio-so-101](./entities/robots/the-robot-studio-so-101/README.md) | [phynectra.com](https://phynectra.com/en/entities/the-robot-studio-so-101?version=1) |
| **Rotacaster R2-1258-95/S10** | Mechanical | `phynectra:entity:rotacaster:r2-1258-95-s10@1` | [wheel-ground-contact-assets](https://github.com/phynectra/wheel-ground-contact-assets/tree/main/entities/mechanical/rotacaster-r2-1258-95-s10) | [phynectra.com](https://phynectra.com/en/entities/rotacaster-r2-1258-95-s10?version=1) |

## Quickstart for AI Agents & Programmatic Access (Phynectra V2 API)

Start from the machine discovery entrypoint (`https://phynectra.com/.well-known/phynectra.json`) or query the public catalog directly (no authentication required for public reads):

```bash
# 1. Discover endpoints and OpenAPI
curl -sS "https://phynectra.com/.well-known/phynectra.json"

# 2. Search by exact hardware model
curl -sS "https://phynectra.com/api/v1/catalog/search?q=ST3025"

# 3. Fetch an exact entity or asset version
curl -sS "https://phynectra.com/api/v1/catalog/entities/waveshare-st3025?version=1"
curl -sS "https://phynectra.com/api/v1/catalog/knowledge/st3025-bam-m6?version=M05-A01-RC2"
```

## Licensing & Provenance

Phynectra-authored index files, entity metadata (`asset.json`, `entities.json`), documentation (`README.md`), and Phynectra derived replay metrics (`replay_verification.json`) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Upstream third-party artifacts retain their respective licenses (e.g., `Apache-2.0` for Rhoban/BAM `bam_m6_params.json`). See [LICENSES.md](LICENSES.md) for per-file terms.

[Machine-readable entity index](entities.json) · [Per-file licenses](LICENSES.md) · [Phynectra V2](https://phynectra.com/) · [Machine Access](https://phynectra.com/machine) · [OpenAPI](https://phynectra.com/openapi.json) · [Contact](mailto:contact@phynectra.com)
