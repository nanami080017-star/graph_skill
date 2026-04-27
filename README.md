# graph-als-pruning

`graph-als-pruning` is a Codex skill for graph-aware Approximate Logic Synthesis (ALS) pruning work in EDA workflows.

It helps Codex classify prune targets, inspect Python pruning scripts for thresholds/metrics/checkers/baselines, map paper terms to code symbols, and produce implementation-oriented Python/C++ guidance with validation plans.

## Repository Layout

```text
.agents/skills/graph-als-pruning/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- als-pruning-templates.md
    `-- term-lut.md
```

The usable skill is in `.agents/skills/graph-als-pruning/`.

## Download

Clone the repository:

```bash
git clone <your-repo-url>
cd graph_skill
```

Or download it from GitHub:

1. Open the repository page.
2. Select `Code`.
3. Select `Download ZIP`.
4. Extract the ZIP and open the extracted folder.

## Install

### Use Inside This Project

If Codex is opened from this repository, the skill is already available at:

```text
.agents/skills/graph-als-pruning
```

Invoke it explicitly in a prompt with:

```text
Use $graph-als-pruning ...
```

### Install Globally

Copy the skill folder into your Codex skills directory.

PowerShell:

```powershell
Copy-Item -Recurse -Force .agents\skills\graph-als-pruning $env:USERPROFILE\.codex\skills\graph-als-pruning
```

Bash:

```bash
mkdir -p ~/.codex/skills
cp -R .agents/skills/graph-als-pruning ~/.codex/skills/graph-als-pruning
```

Restart Codex after copying if the skill list does not refresh automatically.

## Usage Examples

### Analyze An Existing Pruning Script

```text
Use $graph-als-pruning to inspect src/prune.py.
Find the threshold, metric, checker, and baseline definitions, then explain what prune targets the script is acting on and propose safer module boundaries.
```

### Design A New ALS Pruning Pass

```text
Use $graph-als-pruning to design a pruning pass for approximate replacement candidates.
The correctness contract is an error threshold defined by the task script, and QoR should improve accepted candidate count and runtime.
Give Python/C++ interfaces, validation tests, and counterexamples.
```

### Map Paper Terms To Code

```text
Use $graph-als-pruning to build a term LUT for this ALS pruning paper and my codebase.
Map paper concepts to Python symbols and project aliases before suggesting implementation changes.
```

### Review A Proposed Optimization

```text
Use $graph-als-pruning to review this pruning optimization.
Check whether the proposed change preserves the script-defined correctness contract before evaluating QoR and performance.
```

## Validation

The skill was validated with:

```bash
python C:\Users\30810\.codex\skills\.system\skill-creator\scripts\quick_validate.py .agents\skills\graph-als-pruning
```

Expected result:

```text
Skill is valid!
```
