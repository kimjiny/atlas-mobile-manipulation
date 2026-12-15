# Planned architecture

## Robot and simulator
Fetch in ManiSkill for MVP; Isaac Sim Ridgeback-Franka candidate (verify asset terms); dual-arm stretch only after single-arm benchmark. Do not fabricate a proprietary RB-Y1 model.

## Planned implementation
`src/task_planner`, `src/state_estimator`, `src/recovery`, `benchmarks/fault_injection`. These modules are planned, not present yet. 
See [research plan](docs/research-plan.md) for execution gates, licensing and reproducibility.

Pipeline: seeded scene generator -> simulator adapter -> sensor observations -> estimator -> policy/planner -> controller -> evaluator. Ground truth is isolated from policy inputs. Log timestamps, configuration and failures. All modules are planned.