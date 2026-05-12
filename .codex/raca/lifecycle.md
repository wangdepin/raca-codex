# Experiment Lifecycle in Codex

Use this whenever the user asks to design, run, monitor, validate, upload, or
analyze an experiment.

## Design

1. Read `.claude/rules/experiments.md`, `.claude/rules/workspace.md`, and
   `.claude/codemap.md`.
2. Clarify only blocking scientific or compute details. Otherwise make a
   conservative proposal and proceed.
3. Create or update `notes/experiments/<experiment_slug>/`.
4. Keep experiment code in `private_projects/` unless the user explicitly wants
   public code.
5. Write or update:
   - `experiment.yaml`
   - `EXPERIMENT_README.md`
   - `flow_state.json`
   - `activity_log.jsonl`
   - `HUGGINGFACE_REPOS.md` when artifacts exist

## Benchmark and Task References

Before writing code that benchmarks, evaluates, trains, or generates data:

1. Check `.claude/references/datasets_and_tasks/`.
2. If a reference exists, follow its prompt format, scoring method, known
   pitfalls, max token guidance, and setup checklist exactly.
3. If no reference exists, create one before implementing the benchmark. Use
   `.codex/raca/commands.md` section `benchmark-reference`.

## Preflight Gate

Before any compute job:

1. Run `.codex/raca/preflight.md`.
2. Create or update `red_team_brief.md`.
3. Review the implementation against the brief.
4. Propose and, unless skipped by the user, run a canary.

No full compute run should start before preflight and canary review unless the
user explicitly overrides this. If they override, log it in `activity_log.jsonl`
with `author: user`.

## Compute

1. Run `.codex/raca/find-compute.md` unless the user already selected a target.
2. Use `raca ssh <cluster> "command"` for remote commands.
3. Use `raca upload` and `raca download` for file transfer.
4. Track cluster, job id, working directory, logs, and artifact paths in the
   experiment files.
5. Monitor with timestamped checks. Include the timestamp in each status entry.

## Harvest and Upload

When any artifact appears, including partial results:

1. Run `.codex/raca/harvest-and-report.md`.
2. Validate data before analysis.
3. Upload useful artifacts to HuggingFace promptly.
4. Update `HUGGINGFACE_REPOS.md`, `EXPERIMENT_README.md`, `flow_state.json`,
   and `activity_log.jsonl`.
5. Run `.codex/raca/dashboard-sync.md`.

## Analysis

Analyze only validated artifacts. Compare outputs against the hypothesis and the
red-team brief, then write results back to `EXPERIMENT_README.md` and sync the
dashboard.
