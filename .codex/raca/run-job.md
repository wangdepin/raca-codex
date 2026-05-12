# Run Job in Codex

Use this to submit canary or full experiment jobs and monitor them.

## Before Submit

1. Confirm preflight status in `flow_state.json`.
2. Confirm the target compute and user approval.
3. Confirm credentials through `key_handler.KeyHandler` or environment
   variables. Never print secrets.
4. Confirm the job writes logs and artifacts to stable paths.
5. Confirm the job can resume or checkpoint if it may exceed the wall time.

## Submit

- Local: run commands directly from the experiment project directory.
- SLURM: create an sbatch script, upload it if needed, then submit through
  `raca ssh <cluster> "sbatch <script>"`.
- RunPod: follow `.claude/skills/setup-runpod/SKILL.md` and the local RACA
  RunPod conventions.

Record cluster, job id, working directory, script path, log path, and expected
artifact path in the experiment files.

## Monitor

1. Use timestamped checks. Every status entry should include an absolute time.
2. For SLURM, check queue state, log tail, disk usage, and partial artifacts.
3. If the job is pending, continue monitoring at sensible intervals and record
   the last check.
4. If the job starts, fails, times out, or produces artifacts, update
   `flow_state.json` and `activity_log.jsonl`.
5. When artifacts appear, immediately run
   `.codex/raca/harvest-and-report.md`; do not wait for final completion.

## Failure Handling

If a job fails, preserve logs, identify the root cause, fix the smallest
necessary issue, rerun preflight if the experiment design or job behavior
changed, and ask before resubmitting costly compute.
