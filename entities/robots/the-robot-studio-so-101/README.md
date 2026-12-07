# The Robot Studio SO-101 | MuJoCo baseline and validation checklist

Start from a pinned whole-arm MJCF and the Playground joint gains. Use this package to establish a simulation baseline and identify which of your hardware conclusions need measured evidence.

1. Download the [existing Phynectra public model ZIP](https://phynectra.com/downloads/so101-playground-identified-mujoco-p04.zip) and check its SHA-256 against [the entity record](entity.json). The ZIP includes the pinned Menagerie geometry, Playground settings, separate licenses and a runnable example.
2. In Python 3.12 install `mujoco==3.3.7` and `numpy==2.5.5`. Extract the archive and run `python run.py` from its root.
3. Check the synthetic sample against the bundled `verification.json`. The six named actuators include the gripper. The reference has 200 steps at 0.005 s. Target angles are in rad, velocities in rad/s, and simulated effort in N·m.

This package used a Menagerie arm scene with a Playground gain overlay. The sample omits the full Playground tabletop/cameras. The 2.943 N·m limit was computed from a cited stall rating. Confirm the actual servo, voltage and mechanics before using it for hardware sizing. The published replay checks synthetic software behavior. The original fitting logs and an independent physical validation split are still unverified for this package.

For an exact **ST-3215-C001, 7.4 V, position-control** tracking or reversal test, obtain measured end-voltage, actual firmware/gains, loads, a calibrated output angle and whole held-out trajectories. Treat BAM's family fits as a comparison baseline. The Abascaler design describes a planned benchmark. [Benchmark design and status](https://abascaler.com/benchmarks/open-robot-joints/)

[Machine-readable record](entity.json) · [Sources and configuration alternatives](SOURCES.md) · [Phynectra evidence page](https://phynectra.com/en/evidence/robotstudio-so101-playground-identified-model-p04) · [Request a missing condition or model](https://phynectra.com/en/request?intent=buy-model&entry=simulation&utm_source=github&utm_campaign=entity_distribution_m01&utm_content=so-101-github) · [Contact Phynectra Robotics](mailto:contact@phynectra.com)

[File-level license](LICENSES.md)
