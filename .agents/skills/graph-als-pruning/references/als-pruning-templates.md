# ALS Pruning Templates

Use these templates only when the task needs structure. Keep filled summaries concise and tied to the user's code or stated contract.

## Internal Summary

```text
Task:
Graph object:
Prune target:
Correctness contract:
QoR metrics:
Performance constraints:
Implementation surface:
Validation plan:
Open assumptions:
```

## Prune Target Classification

```text
Target type:
Granularity:
Candidate source:
Candidate lifetime:
State needed to decide prune/keep:
Risk if pruned incorrectly:
```

## Implementation Checklist

- Identify candidate generation and pruning condition entry points.
- Separate scoring from acceptance/rejection when possible.
- Keep threshold and metric configuration explicit.
- Preserve enough trace data to explain why a candidate was pruned.
- Avoid mutating graph state before the candidate passes legality checks.
- Cache expensive graph features only when invalidation is clear.
- Add small deterministic tests before relying on benchmark-level QoR.

## Validation Checklist

1. Correctness / legality:
   - Threshold or error bound is enforced.
   - Checker agrees with the expected baseline on small cases.
   - Invalid candidates are rejected before graph mutation.
   - Edge cases cover empty candidates, single-node/cut cases, disconnected regions, and threshold boundaries.

2. QoR:
   - Compare against the previous baseline.
   - Report accepted/pruned counts and reason buckets.
   - Track the metric that the pruning is intended to improve.
   - Include at least one case where pruning should not fire.

3. Performance:
   - Measure candidate count, checker calls, cache hit rate, and runtime.
   - Check scaling on representative graph sizes.
   - Watch for repeated full-graph traversals inside candidate loops.
