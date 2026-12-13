# CLAUDE.md

## What this is

Validation code for "Learning-Based Passive Fault-Tolerant Control of a Quadrotor with Rotor Failure"
(Chen et al., IROS 2025, arXiv:2503.02649). A single reinforcement-learned policy (exported as
`validation/validation.onnx`) flies a quadrotor through any single-rotor failure without fault
information or controller switching. Only the trained policy and a small Python simulator are
released; the training pipeline and the PX4 real-world framework are not (README TODO list).

## Layout

- `validation/main.py` -- simulation loop: 3000 steps of 2.5 ms; hover to `pos_desired = [1, 1, 3]`;
  rotor 2 fails completely (`model.k = [1, 0, 1, 1]`) after step 1000 (t = 2.5 s). Builds the 27-D
  normalized observation and runs the ONNX policy every step; the action is rescaled to rotor thrusts in [0, 6] N.
- `validation/high_level_controller.py` -- `PositionController` (P-PD on position/velocity) and
  `PrimaryAxisAttitudeController` (primary-axis desired body rates p, q and z-acceleration), run every 8 steps; `LPF`.
- `validation/uav_model.py` -- quadrotor dynamics (Euler integration, first-order rotors, efficiency vector `k`),
  `log_show()` plots states and a 3D attitude animation.
- `validation/validation.onnx` -- released trained policy (input 1x27, output 4).

## Build / run (native)

Python 3.8, `numpy==1.24.4 matplotlib==3.7.4 onnx==1.17.0 onnxruntime==1.16.3`, then
`python validation/main.py` (opens matplotlib windows).

## Docker

- `Dockerfile` (python:3.8-slim, README versions pinned, non-root user `demo`), CPU only.
- `docker/run_demo.py` runs `validation/main.py` unchanged via `runpy` with the Agg backend, saves
  `figure_1.png` (states), `figure_2.png`, `attitude.gif` and `trajectory.csv` to `$DEMO_OUTPUT_DIR`
  (or a temp dir), and checks: finite states, z > 1 m throughout, mean position error over the last
  1 s < 0.3 m, yaw spin |wz| > 5 rad/s after the rotor loss. Prints `[demo] RESULT: PASS|FAIL`.

```bash
docker build -t uav_ftc .
docker run --rm uav_ftc
mkdir -p out && docker run --rm -v "$PWD/out:/out" -e DEMO_OUTPUT_DIR=/out uav_ftc
```

Never train: no training code is released anyway.
