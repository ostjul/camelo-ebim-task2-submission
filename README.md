# EBiM Task 2 Submission — Team Camelo

Container for **Task 2 — Deformable Material Handling (Thermal Pad
Placement)** in Isaac Sim. It joins the live Task 2 scene's ROS 2 graph
on the host network and runs one episode end to end: settle, navigate the
base to the workbench, then place the thermal pad by tracking a
demonstration-derived reference trajectory with online right-arm
inverse-kinematics correction. Per the submission format this repository
holds only the Dockerfile and this README; the runnable stack is a
prebuilt image the Dockerfile pins.

## Build

```bash
docker build -t camelo-task2 .
```

(Equivalent to `docker pull ghcr.io/ostjul/camelo-ebim-task2-submission:v0.1.1` — the build only resolves the
pinned release image.)

## Run

Two prerequisites.

**1. The scene.** The official Task 2 `room` scene and its helper
containers are up on the host network with the recording/state topic set
enabled (scene launched with `--record`, spine pinned at the 0.50 m
operating height via `--spine-keyboard-min/max 0.50`) and **no**
keyboard/browser arm teleoperation — competing teleop commands would
fight the controller.

**2. The benchmark checkout, mounted read-only.** On startup the policy
verifies its mirrored topic names, camera shapes and reset topics against
the benchmark's own `task2_isaacsim/config/topics.yaml`, and refuses to
touch the ROS graph if the two disagree. It therefore needs to *read* the
same [benchmark repository](https://github.com/EBiM-Benchmark/benchmark)
that runs your scene — the one you already have checked out. Nothing is
written to it.

```bash
BENCH=/path/to/benchmark        # your ebim benchmark checkout

docker run --rm --network host --ipc host \
  -v "$BENCH":/workspace/ebim-benchmark:ro \
  camelo-task2
```

Without that mount the container exits immediately with
`BenchmarkNotFound: ebim-benchmark checkout not found`. The path inside
the container matters: mount it at `/workspace/ebim-benchmark`, or mount
it anywhere and add `-e EBIM_BENCHMARK_ROOT=<container-path>`.

- Runs on CPU (tested on linux x86_64 and arm64) and fetches nothing at
  startup — policy and data are baked into the image.
- The container waits for the sim clock and robot state, runs one
  autonomous episode (approach → placement, 45 sim-seconds), and exits;
  start it again for another episode.
- `-e CAMELO_SECONDS=<n>` changes the rollout length (**sim** seconds; the
  sim runs several times slower than wall-clock under recording load).

### Scored batches

Scene reset → rollout → IoU, for `<N>` episodes, is built in. It needs the
benchmark's Task 2 eval stack running, its artifact directory mounted
read-only at `/workspace/eval-artifacts`, and an `outputs` mount to keep
the results:

```bash
docker run --rm --network host --ipc host \
  -v "$BENCH":/workspace/ebim-benchmark:ro \
  -v "$EVAL_ARTIFACTS":/workspace/eval-artifacts:ro \
  -v "$PWD/outputs":/workspace/camelo-ebim/outputs \
  -e CAMELO_MODE=eval -e CAMELO_EPISODES=5 \
  camelo-task2
```

`$EVAL_ARTIFACTS` is the directory the eval stack writes its IoU JSONs to
(`~/docker/ebim-challenge/eval-task2/evaluate` with the benchmark's
default layout). Without it every episode scores as degraded. Results land
in `outputs/eval/<run>/results.csv` and `summary.json`.

The image is deliberately slim and carries no `ffmpeg`, so the optional
per-episode `eval_camera.mp4` is skipped with a
`write_rgb_mp4: ffmpeg not on PATH` line in the log. Scoring is unaffected.

## Topics used

| Direction | Topics |
|---|---|
| subscribe | `/isaac/clock`, `/isaac/joint_states_full`, `/isaac/applied_joint_commands`, `/isaac/odom`, `/isaac/cmd_vel_applied`, `/isaac/left_ee_pose`, `/isaac/right_ee_pose`, `/isaac/head_camera/image_raw`, `/isaac/left_wrist_camera/image_raw`, `/isaac/right_wrist_camera/image_raw`, `/isaac/task2/scene_reset` |
| publish | `/bridge/left_joint_commands`, `/bridge/right_joint_commands`, `/bridge/left_robotiq_joint_commands`, `/bridge/right_robotiq_joint_commands`, `/pedal/state` (base drive), `/isaac/task2/scene_reset_request` (eval mode) |

## Contact

Team **Camelo** — point of contact on the submission issue.

---

Release `v0.1.1` — 2026-08-16 (build `9bd51ec`).
