# Camelo — EBiM Task 2 submission

Team Camelo's entry for the [EBiM Benchmark](https://ebim-benchmark.github.io/)
**Task 2 — Deformable Material Handling (thermal pad placement)**, Isaac Sim.

The submitted policy is a **heuristic trajectory controller**: a
closed-loop approach stage (spine settle + base navigation into the work
zone) followed by a reference trajectory sampled from Task 2
demonstration data, tracked with online inverse-kinematics correction of
the right arm against the live base/spine pose. It joins the benchmark's
host-network ROS 2 graph on the same `/bridge/*` command topics the
teleop stack uses — to the sim it is indistinguishable from a human
teleoperator.

Per the submission format this repository contains only a Dockerfile and
this README; the runnable stack ships as a prebuilt container image
(`ghcr.io/ostjul/camelo-ebim-task2-submission:v0.1.0`). The policy container needs **no GPU** and performs **no
downloads at startup** — everything it needs is baked in.

## Prerequisites

- Linux host with Docker Engine + Compose v2, NVIDIA Container Toolkit and
  a supported GPU (for the benchmark sim; our policy container itself runs
  on CPU).
- A checkout of the [benchmark repository](https://github.com/EBiM-Benchmark/benchmark)
  with the Task 2 Isaac Sim container set up per its
  `task2_isaacsim/README.md`.

## 1. Start the benchmark Task 2 stack

From the benchmark checkout, launch the scene the policy expects —
recording on, browser teleop off, spine pinned at the 0.50 m operating
height:

```bash
bash task2_isaacsim/scripts/run_isaacsim_teleop.sh --scene room --no-browser -- \
  --record --spine-keyboard-min 0.50 --spine-keyboard-max 0.50
```

In a second terminal, bring up the helper stack (position mode, no
browser controller — its slider pose would fight the policy):

```bash
bash task2_isaacsim/scripts/run_helper_containers.sh up --no-browser
```

Optionally, for scored IoU episodes, also start the Task 2 eval stack:

```bash
bash scripts/evaluation/task2/setup.sh
bash scripts/evaluation/task2/run.sh up
```

## 2. Get the submission image

```bash
docker build -t camelo-task2 .     # resolves to the pinned release image
# equivalently:
docker pull ghcr.io/ostjul/camelo-ebim-task2-submission:v0.1.0
```

## 3. Run

The container must share the sim host's network and IPC namespaces
(same-host ROS 2 / FastDDS discovery):

```bash
docker run --rm --network host --ipc host camelo-task2
```

Default behaviour: one full rollout — approach, then pad placement
(45 sim-seconds; sim time runs several times slower than wall time under
recording load).

Scored evaluation (N episodes of scene reset → rollout → IoU; the eval
stack from step 1 must be up, and the benchmark's eval artifact directory
is mounted read-only so episode scores can be collected):

```bash
docker run --rm --network host --ipc host \
  -e CAMELO_MODE=eval -e CAMELO_EPISODES=5 \
  -v "$HOME/docker/ebim-challenge/eval-task2/evaluate:/workspace/eval-artifacts:ro" \
  -v "$(pwd)/outputs:/workspace/camelo-ebim/outputs" \
  camelo-task2
```

Per-episode results land in `outputs/eval/<run>/results.csv` with a
`summary.json` alongside.

## Configuration

| Env var | Default | Meaning |
|---|---|---|
| `CAMELO_MODE` | `run` | `run` one rollout · `eval` scored episodes · `serve` a policy server |
| `CAMELO_POLICY` | `heuristic` | policy to run (the submitted entry) |
| `CAMELO_SECONDS` | `45` | rollout length in sim-seconds (per episode in eval) |
| `CAMELO_EPISODES` | `5` | number of scored episodes (`eval` only) |
| `CAMELO_BACKEND` / `CAMELO_SERVER` | `local` / `ws://localhost:8765` | policy in-process, or chunks fetched from a remote policy server |
| `CAMELO_CHECKPOINT` | – | checkpoint override for non-default policies |
| `CAMELO_EXTRA_ARGS` | – | extra CLI flags passed through |

The same image is the vehicle for our other policies: `CAMELO_POLICY` /
`CAMELO_CHECKPOINT` select them, and `CAMELO_BACKEND=remote` points the
ROS-side bridge at a GPU policy server for learned checkpoints.

---

Release `v0.1.0` — 2026-08-15 (build `f79fb64`).
