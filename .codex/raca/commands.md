# RACA Command Equivalents for Codex

Codex does not have RACA slash commands. When the user types a slash command or
asks for the same action in natural language, run the matching playbook below.

| User intent | Claude command | Codex playbook |
| --- | --- | --- |
| first-run setup | `/raca:onboarding` | `.codex/raca/onboarding.md` |
| red-team and canary gate | `/raca:experiment-preflight` | `.codex/raca/preflight.md` |
| find GPUs or compute | `/raca:find-compute` | `.codex/raca/find-compute.md` |
| submit or monitor a job | run-job skill, `/loop` | `.codex/raca/run-job.md` |
| harvest artifacts | `/raca:harvest-and-report` | `.codex/raca/harvest-and-report.md` |
| update dashboard | `/raca:dashboard-sync` | `.codex/raca/dashboard-sync.md` |
| create benchmark reference | `/raca:benchmark-reference` | section below |

## benchmark-reference

Use this before implementing an unfamiliar benchmark or task.

1. Search `.claude/references/datasets_and_tasks/` for an existing reference.
2. If missing, create
   `.claude/references/datasets_and_tasks/<task_slug>.md`.
3. Include:
   - task definition and source dataset
   - prompt format
   - expected output format
   - evaluation method
   - known failure modes
   - required max tokens
   - small canary examples
   - artifact schema for HuggingFace and dashboard
4. Add or update the task map if one exists.
5. Follow the new reference before writing experiment code.

## update

If the user asks to update RACA, run:

```bash
bash raca-update.sh
```

If conflicts are reported, inspect the skipped files, merge carefully, and do
not overwrite user modifications blindly.
