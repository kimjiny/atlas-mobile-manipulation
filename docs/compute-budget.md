## Compute plan
CPU planning + one RTX GPU for rendering, 12–24 GPU-hours initial envelope; use low-resolution headless replay. Stretch dual arm only if baseline is stable.

## Execution and evidence contract
Simulation only: no physical robot, no real-world safety or sim-to-real claims. Use synthetic scenes and legally redistributable assets; do not use laboratory/customer data or unpublished company IP. Obtain lab GPU permission before running; no unattended exclusive reservation. Develop CPU tests locally, run headless GPU batches in approved 2–4 hour slots, checkpoint and resume. Record GPU model, VRAM, wall time, GPU-hours, driver, CUDA, simulator version, seeds and commit. Start with a 30-minute pilot; scale only after measuring throughput. No paid cloud or hardware required. Pin versions after a smoke test; Isaac Lab 3.0 targets Isaac Sim 6.2, but verify installed driver and dependencies; use a separate Linux environment when needed. MuJoCo/ManiSkill fallback must be reported as a distinct backend, not pooled as identical physics. No mandatory multi-GPU or full foundation-model training.

