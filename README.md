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

## Documentation
- [research-plan](docs/research-plan.md)
- [state-of-the-art](docs/state-of-the-art.md)
- [system-architecture](docs/system-architecture.md)
- [scenario-design](docs/scenario-design.md)
- [evaluation-protocol](docs/evaluation-protocol.md)
- [implementation-roadmap](docs/implementation-roadmap.md)
- [compute-budget](docs/compute-budget.md)
