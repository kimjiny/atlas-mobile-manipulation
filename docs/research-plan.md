# ATLAS — Failure-aware mobile manipulation
**Status: PLANNED — no implemented results yet.**  
**Portfolio target:** Rainbow Robotics / Hyundai / Samsung. This is an independent simulation research project, not affiliated with these companies.

## Research question
Behavior tree with explicit probabilistic object-state memory, failure taxonomy and bounded recovery budget; isolate memory vs recovery vs both. Use RGB-D and proprioception; no simulator oracle in policy.

## Why this matters / state of the art (reviewed 2026-12-15)
BEHAVIOR 2026 evaluates long-horizon mobile manipulation; RoboCasa-Mem introduces nine memory-dependent tasks. Failure diagnosis is already studied: do not claim novelty for recovery alone.

## Robot and simulator
Fetch in ManiSkill for MVP; Isaac Sim Ridgeback-Franka candidate (verify asset terms); dual-arm stretch only after single-arm benchmark. Do not fabricate a proprietary RB-Y1 model.

## Demonstration scenario
Navigate to cabinet, open drawer, identify part, grasp, transport and place. Inject shifted part, blocked aisle, failed grasp or delayed observation at controlled stages. Three task sequences; hold out layouts and object families.

## Baselines
Fixed behavior tree; reactive retry tree without memory; proposed memory+recovery. Oracle state diagnostic only.

## Evaluation and target
Pilot 30 episodes/method; final 300 paired episodes/method across 20 held-out layouts, 3 tasks, four fault types. Success, recovery rate, time, attempts, collisions; target +15 percentage points vs reactive retry under faults without >20% median time overhead.

## Compute plan
CPU planning + one RTX GPU for rendering, 12–24 GPU-hours initial envelope; use low-resolution headless replay. Stretch dual arm only if baseline is stable.

## Planned implementation
`src/task_planner`, `src/state_estimator`, `src/recovery`, `benchmarks/fault_injection`. These modules are planned, not present yet. 
See [research plan](docs/research-plan.md) for execution gates, licensing and reproducibility.

## References
- https://behavior.stanford.edu/
- https://arxiv.org/abs/2611.06475
- https://arxiv.org/abs/2610.19600
- https://github.com/mani-skill/ManiSkill

## Execution and evidence contract
Simulation only: no physical robot, no real-world safety or sim-to-real claims. Use synthetic scenes and legally redistributable assets; do not use laboratory/customer data or unpublished company IP. Obtain lab GPU permission before running; no unattended exclusive reservation. Develop CPU tests locally, run headless GPU batches in approved 2–4 hour slots, checkpoint and resume. Record GPU model, VRAM, wall time, GPU-hours, driver, CUDA, simulator version, seeds and commit. Start with a 30-minute pilot; scale only after measuring throughput. No paid cloud or hardware required. Pin versions after a smoke test; Isaac Lab 3.0 targets Isaac Sim 6.2, but verify installed driver and dependencies; use a separate Linux environment when needed. MuJoCo/ManiSkill fallback must be reported as a distinct backend, not pooled as identical physics. No mandatory multi-GPU or full foundation-model training.

## Reproducibility and licensing
Use upstream code and models by pinned revision; verify each asset, mesh, dataset, checkpoint and runtime license separately before use or redistribution. Record source URL, revision, license, checksum and download procedure in `assets/manifest.csv`; keep restricted weights and NVIDIA assets out of Git. Isaac Lab is BSD-3-Clause with some Apache-2.0 components; Omniverse Kit redistribution has separate terms. cuRobo latest licensing requires review; OMPL/MoveIt2 is the open baseline. Menagerie licenses vary by model. Publish original code only under a license chosen after review; no blanket license for third-party assets.

## Evaluation protocol
Freeze scenario generator, train/validation/test split by object/scene family, seeds, budgets and metrics before tuning. Use paired scenarios across methods, at least three independent training seeds where learning applies, report per-seed values and 95% bootstrap intervals clustered by scene or object. Report failures, timeouts, collision/force violations and compute cost; do not discard failures. Use oracle state only for diagnostics, labels and upper bounds, never as a hidden input to the proposed deployable policy. Compare equal sensing and compute budgets; avoid leakage. Numerical target is a hypothesis, not a result. No SOTA claim without matching published benchmark protocol. Cross-engine checks test sensitivity, not physical accuracy.

## Repository delivery gates
1. Asset/license manifest and smoke test.
2. Reproduce two baselines (or document an explicit blocker), freeze benchmark configs.
3. Implement proposed module with tests; run ablations.
4. Locked test evaluation; publish raw CSV/JSON, seed logs, plots, failure gallery and unedited representative videos.
5. README with exact run commands tested from a clean environment, architecture, contribution statement, limitations and citations. Until then label all content PLANNED. No fabricated metrics, videos or results.

## Shared references
- Isaac Lab: https://docs.nvidia.com/isaaclab/isaac-lab
- Releases and compatibility: https://github.com/isaac-sim/IsaacLab/releases
- Isaac Sim: https://developer.nvidia.com/isaac/sim/
- MuJoCo models: https://github.com/google-deepmind/mujoco_menagerie
- MoveIt2: https://github.com/moveit/moveit2