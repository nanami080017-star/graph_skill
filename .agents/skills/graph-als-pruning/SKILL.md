---
name: graph-als-pruning
description: "Use for EDA graph work around Approximate Logic Synthesis (ALS) pruning: classifying prune targets, reading Python pruning scripts for thresholds/metrics/checkers/baselines, mapping paper terms to code symbols, and producing Python/C++ implementation guidance, module interfaces, tests, QoR checks, and validation plans. Trigger on ALS, approximate logic synthesis, pruning, prune target, EDA graph, netlist graph, hypergraph, candidate pruning, error metric, QoR, threshold, checker, baseline, logic rewrite, approximate replacement, or related graph-based EDA optimization tasks."
---

# Graph ALS Pruning

## Overview

Use this skill to turn an ALS pruning request into an implementation-ready graph optimization plan. Bias toward the user's project context and engineering execution over general EDA explanation.

The default validation priority is:

1. Correctness / legality
2. QoR
3. Performance / scalability

## Workflow

1. Classify the input mode:
   - **Existing code**: read the relevant Python pruning script before recommending changes.
   - **Paper / notes**: build a term map from paper concepts to code symbols or project names.
   - **Natural language only**: ask only the missing blocking questions first.

2. Extract the pruning contract:
   - Find or ask for thresholds, error metrics, checker functions, baseline definitions, QoR metrics, assertions, and pruning conditions.
   - Treat these as the source of truth for whether a prune is allowed.
   - Do not assume functional equivalence unless the task explicitly requires it.

3. Classify the prune target:
   - Search branch / search state
   - Candidate node, edge, net, cut, subgraph, or region
   - Logic rewrite, approximate replacement, or transform candidate
   - Rule, pattern, feature, heuristic candidate, or learned score
   - Mixed target requiring separate pruning contracts

4. Build a compact internal summary:
   - Task
   - Graph object
   - Prune target
   - Correctness contract
   - QoR metrics
   - Implementation surface
   - Validation plan
   - Open assumptions

5. Produce implementation guidance:
   - Recommend data structures and module boundaries.
   - Describe Python/C++ interfaces and ownership of state.
   - Give pseudocode only when it clarifies implementation.
   - Include tests, counterexamples, and regression checks.

## Existing Code Rules

When code paths are available, inspect relevant files before advising. In Python ALS pruning scripts, look for:

- `threshold`, `epsilon`, `error_bound`, `max_error`, `budget`
- `metric`, `score`, `cost`, `loss`, `qor`, `objective`
- `checker`, `validate`, `assert`, `is_valid`, `accept`, `reject`
- `baseline`, `golden`, `reference`, `original`
- candidate generation, candidate filtering, and pruning condition functions

After reading code, report the concrete contract you found. If the contract is unclear, ask before changing algorithm semantics.

## Natural Language Triage

Ask questions in batches. Start with P0 fields only:

- What graph object is being optimized?
- What is being pruned?
- What threshold, checker, or correctness contract decides whether pruning is safe?
- What metric is optimized after correctness is satisfied?

Then ask implementation fields:

- What language and code surface should be changed?
- What data scale matters?
- What baseline or benchmark should be compared?
- What failure case is most costly?

## Output Shape

For implementation tasks, structure the response as:

1. Prune target classification
2. Contract found or needed
3. Data structure / interface proposal
4. Algorithm flow
5. Correctness checks
6. QoR comparison plan
7. Performance risks
8. Counterexamples or degenerate cases
9. Concrete next edits or tests

For code edits, implement the scoped change after inspection and run the most relevant available checks.

## Term LUT

Maintain a lightweight task-local LUT when paper terms, Chinese/English terms, Python/C++ names, and project aliases differ. Do not invent project aliases without evidence from code, docs, or the user.

Read `references/term-lut.md` when the task involves paper-to-code mapping, bilingual terminology, or inconsistent project naming.

## Templates

Read `references/als-pruning-templates.md` when the task needs a structured summary, an implementation checklist, or a validation checklist.
