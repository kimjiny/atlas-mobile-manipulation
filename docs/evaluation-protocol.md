## Baselines
Fixed behavior tree; reactive retry tree without memory; proposed memory+recovery. Oracle state diagnostic only.

## Evaluation and target
Pilot 30 episodes/method; final 300 paired episodes/method across 20 held-out layouts, 3 tasks, four fault types. Success, recovery rate, time, attempts, collisions; target +15 percentage points vs reactive retry under faults without >20% median time overhead.

## Evaluation protocol
Freeze scenario generator, train/validation/test split by object/scene family, seeds, budgets and metrics before tuning. Use paired scenarios across methods, at least three independent training seeds where learning applies, report per-seed values and 95% bootstrap intervals clustered by scene or object. Report failures, timeouts, collision/force violations and compute cost; do not discard failures. Use oracle state only for diagnostics, labels and upper bounds, never as a hidden input to the proposed deployable policy. Compare equal sensing and compute budgets; avoid leakage. Numerical target is a hypothesis, not a result. No SOTA claim without matching published benchmark protocol. Cross-engine checks test sensitivity, not physical accuracy.

