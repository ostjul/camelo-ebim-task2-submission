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

### 1. Start the Task 2 scene

Clone the [benchmark](https://github.com/EBiM-Benchmark/benchmark), check
out `main`, and start the `room` scene with its helper containers on the
host network:

```bash
git clone https://github.com/EBiM-Benchmark/benchmark.git
cd benchmark
bash task2_isaacsim/scripts/run_isaacsim_teleop.sh --scene room --no-browser -- \
    --record --spine-keyboard-min 0.50 --spine-keyboard-max 0.50 --render-hz 30
```

Flags after `--` reach the scene itself and all three matter: `--record`
publishes the clock, state and camera topics this container reads; equal
spine min/max pins the column at the 0.50 m operating height (an unpinned
scene starts at 0.0 m, a geometry the policy was never tuned for). Leave
keyboard/browser arm teleoperation **off** — competing teleop commands
would fight the controller.

### 2. Run one episode

The container needs that same benchmark checkout mounted read-only. On
startup the policy verifies its mirrored topic names, camera shapes and
reset topics against the benchmark's own
`task2_isaacsim/config/topics.yaml`, and refuses to touch the ROS graph if
the two disagree — so it has to *read* the checkout that runs your scene.
Nothing is written to it.

```bash
BENCH=[PATH TO WORKSPACE]/benchmark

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

### 3. Scored batches

Scene reset → rollout → IoU, for `N` episodes, is built in. It needs the
benchmark's Task 2 eval stack running, the eval artifact directory mounted
read-only at `/workspace/eval-artifacts`, and an `outputs` mount to keep
the results:

```bash
docker run --rm --network host --ipc host \
    -v "$BENCH":/workspace/ebim-benchmark:ro \
    -v $HOME/docker/ebim-challenge/eval-task2/evaluate:/workspace/eval-artifacts:ro \
    -v [PATH TO WORKSPACE]/outputs:/workspace/camelo-ebim/outputs \
    -e CAMELO_MODE=eval -e CAMELO_EPISODES=N \
    camelo-task2
```

The IoU JSONs live under `$HOME/docker/ebim-challenge` because the eval
stack stores them with Isaac Sim's other persistent container data rather
than in the git checkout; adjust the path if your Isaac docker root
differs. Without that mount every episode scores as degraded. Results land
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

Release `v0.1.1` — 2026-08-16 (build `4e75b70`).
