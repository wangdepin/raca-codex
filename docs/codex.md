# Using RACA with Codex

RACA can run in Codex by using the same CLI, workspace layout, experiment files,
HuggingFace utilities, and dashboard. The Claude-specific automation has a Codex
routing layer in `AGENTS.md` and `.codex/raca/`.

## Start

```bash
cd /path/to/your/raca/workspace
codex
```

Then talk naturally:

```text
Design an experiment comparing Qwen3-8B and Llama-3.1-8B on complex instructions.
Run the canary on torch.
Check the job and upload any partial results.
Analyze the validated outputs.
```

## Command Equivalents

Claude slash commands are not required in Codex. If you type one, Codex maps it
to the matching playbook:

| Claude command | Codex playbook |
| --- | --- |
| `/raca:onboarding` | `.codex/raca/onboarding.md` |
| `/raca:experiment-preflight` | `.codex/raca/preflight.md` |
| `/raca:find-compute` | `.codex/raca/find-compute.md` |
| `/raca:harvest-and-report` | `.codex/raca/harvest-and-report.md` |
| `/raca:dashboard-sync` | `.codex/raca/dashboard-sync.md` |

## What Still Uses the Same Tools

- Cluster access: `raca auth`, `raca ssh`, `raca upload`, `raca download`,
  `raca forward`
- Python tooling: `.tools-venv/bin/python`
- API keys: `key_handler.KeyHandler`
- HuggingFace upload: `hf_utility`
- Dashboard import: `tools/visualizer/scripts/import_experiments.py`
- Experiment state: `notes/experiments/<experiment>/`

## Installation

Set `RACA_AGENT=codex` to force Codex during install:

```bash
RACA_AGENT=codex bash install.sh
```

If both `codex` and `claude` are installed and `RACA_AGENT` is not set, the
installer prefers Codex.
