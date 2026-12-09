# The Robot Studio SO-101 Follower — V2 Index & 10-Dataset Offline Replay Benchmark

- **Phynectra Entity ID**: `phynectra:entity:the-robot-studio:so101-follower` (`version: 1`)
- **Primary Actuator**: [FEETECH STS3215](../../actuators/feetech-sts3215/README.md) (`phynectra:entity:feetech:sts3215@OP-W02-K01`)
- **Whole-Arm Replay Evidence**: `phynectra:evidence:v2:so101-whole-arm-teleop-replay` (`version: 1`)
- **Canonical Page**: https://phynectra.com/en/entities/the-robot-studio-so-101?version=1
- **Machine Discovery**: https://phynectra.com/.well-known/phynectra.json
- **License**: `CC-BY-4.0` (benchmark summary CSV & metadata; upstream MuJoCo Menagerie / Playground remain `Apache-2.0`)

## Included Benchmark (`data/so101_v2_whole_arm_benchmark.csv`)

Open-loop MuJoCo 4.1.0 replay across **10 independent public Hugging Face SO-101 datasets** (first 10 episodes each = 100 episodes; CC-BY-NC excluded; 9 at 30 fps ±33.3 ms and 1 at 20 fps ±50 ms; **third-party public-data offline replay, not proprietary hardware measurement**):

- **`BAM 12V M6 (P=16) + PR #29 (reg 254/254)`**: **9.90 mm** moving tip RMS (**0.425×** stock `24.44 mm`), **1.661°** joint RMSE, **10/10** better than stock.
- **`vssinghh/so101-mjlab` (pure MJCF)**: **11.13 mm** (**0.488×** stock), **2.127°** joint RMSE, **10/10** (must place `damping=1.34` in actuator `kv`, not passive `dof_damping`).
- **`mujoco_menagerie#368` (pure MJCF PID)**: **11.26 mm** (**0.508×** stock), **1.924°** joint RMSE, **10/10**.
- **Menagerie stock (`kp=998.22`)**: **24.44 mm**, **3.548°** joint RMSE.

## Fetch Exact Version via Phynectra V2 API

```bash
curl -sS "https://phynectra.com/api/v1/catalog/entities/the-robot-studio-so-101?version=1"
curl -sS "https://phynectra.com/api/v1/catalog/entities/feetech-sts3215?version=OP-W02-K01"
```
