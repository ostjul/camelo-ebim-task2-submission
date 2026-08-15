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

Prerequisite: the official Task 2 `room` scene and its helper containers
are up on the host network with the recording/state topic set enabled
(scene launched with `--record`, spine pinned at the 0.50 m operating
height via `--spine-keyboard-min/max 0.50`) and **no** keyboard/browser
arm teleoperation — competing teleop commands would fight the controller.

```bash
docker run --rm --network host --ipc host camelo-task2
```

- Runs on CPU (tested on linux x86_64 and arm64) and fetches nothing at startup — policy and data are baked
  into the image.
- The container waits for the sim clock and robot state, runs one
  autonomous episode (approach → placement, 45 sim-seconds), and exits;
  start it again for another episode.
- Scored batches (scene reset → rollout → IoU) are built in: add
  `-e CAMELO_MODE=eval -e CAMELO_EPISODES=<N>` with the benchmark's
  Task 2 eval stack running and its artifact directory mounted read-only
  at `/workspace/eval-artifacts`; results are written under
  `/workspace/camelo-ebim/outputs` (mount it to keep them).

## Topics used

| Direction | Topics |
|---|---|
| subscribe | `/isaac/clock`, `/isaac/joint_states_full`, `/isaac/applied_joint_commands`, `/isaac/odom`, `/isaac/cmd_vel_applied`, `/isaac/left_ee_pose`, `/isaac/right_ee_pose`, `/isaac/head_camera/image_raw`, `/isaac/left_wrist_camera/image_raw`, `/isaac/right_wrist_camera/image_raw`, `/isaac/task2/scene_reset` |
| publish | `/bridge/left_joint_commands`, `/bridge/right_joint_commands`, `/bridge/left_robotiq_joint_commands`, `/bridge/right_robotiq_joint_commands`, `/pedal/state` (base drive), `/isaac/task2/scene_reset_request` (eval mode) |

## Contact

Team **Camelo** — point of contact on the submission issue.

---

Release `v0.1.1` — 2026-08-15 (build `69e7728`).
