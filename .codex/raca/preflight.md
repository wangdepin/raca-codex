# Experiment Preflight in Codex

Run before submitting any compute job.

## Inputs

Experiment slug: `notes/experiments/<experiment_slug>/`.

If the user did not name an experiment, infer the active one from recent files or
ask for the slug.

## Steps

1. Read:
   - `experiment.yaml`
   - `EXPERIMENT_README.md`
   - existing `red_team_brief.md` if present
   - referenced experiment code
   - relevant benchmark/task reference files
2. Create or update `red_team_brief.md` with:
   - design assumptions
   - evaluation risks
   - prompt, parsing, and max token risks
   - OOM, runtime, queue, checkpoint, and resume risks
   - artifact schema and dashboard compatibility checks
   - canary coverage requirements
3. Perform an adversarial review from files only:
   - If Codex subagents are available, assign a fresh reviewer with only file
     paths and the brief.
   - Otherwise do a separate review pass without relying on the design
     conversation.
4. Check these high-risk items explicitly:
   - no truncation-prone `max_tokens`
   - correct evaluator or reward function for the hypothesis
   - checkpointing for long jobs
   - valid output schema for HF upload and dashboard
   - no `python -c "import X" || pip install` pattern in sbatch scripts
   - vLLM jobs set `VLLM_WORKER_MULTIPROC_METHOD=spawn`
   - HF uploads are isolated from vLLM engine processes
   - upload org and source model org are not confused
5. Fix blocking failures, then repeat review.
6. Propose a canary that:
   - runs in 1-2 hours max
   - exercises every task, domain, condition, parser, scorer, and artifact path
   - samples randomly, not only first rows
   - produces a real artifact that can be uploaded and shown on the dashboard
7. Update `flow_state.json` with preflight status.
8. Append an `activity_log.jsonl` entry.
9. Run `.codex/raca/dashboard-sync.md`.

If the user approves the canary, continue with `.codex/raca/run-job.md`.
