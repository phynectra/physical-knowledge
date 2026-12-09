# The Robot Studio SO-101 Follower — V2 Canonical Index & Simulation Reference

- **Phynectra Entity ID**: `phynectra:entity:the-robot-studio:so101-follower` (`version: 1`)
- **Pinned Simulation Asset**: `phynectra:robotics:so101-follower` (`version: M05-A01-RC2`)
- **URDF Calibration Crosswalk**: `phynectra:robotics:soarm100-so101-urdf-calibration-crosswalk` (`version: M06-K01`)
- **Canonical Page**: https://phynectra.com/en/entities/the-robot-studio-so-101?version=1
- **Machine Discovery**: https://phynectra.com/.well-known/phynectra.json
- **Metadata License**: `CC-BY-4.0` (upstream MuJoCo Menagerie / Playground models remain `Apache-2.0`)

## Evidence Role & Boundaries

- **Upstream open simulation models**: Links to pinned `MuJoCo Menagerie` (`robotstudio_so101`) and `SO-ARM100` / `LeRobot` URDF calibration crosswalks (`Apache-2.0`) without duplicating upstream meshes.
- **Phynectra synthetic verification**: 6-DOF synthetic simulation smoke test (`M05-A01-RC2`).
- **Not verified**: Physical hardware sim-to-real validation on exact `FEETECH ST-3215-C001` 7.4 V / `C044` / `C046` variants, firmware acceleration profiles, and reversal backlash (tracked in ongoing public-data offline actuator validation).

## Fetch Exact Version via Phynectra V2 API

```bash
curl -sS "https://phynectra.com/api/v1/catalog/entities/the-robot-studio-so-101?version=1"
curl -sS "https://phynectra.com/api/v1/catalog/knowledge/so101-follower-menagerie?version=M05-A01-RC2"
```
