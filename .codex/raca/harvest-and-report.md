# Harvest and Report in Codex

Run when an experiment produces partial or final artifacts.

## Steps

1. Locate artifacts:
   - Remote: `raca ssh <cluster> "ls <working_dir>/results"` and
     `raca download <cluster> <remote_path> <local_path>`.
   - Local: inspect the configured output directory.
2. Read `red_team_brief.md` and the experiment hypothesis.
3. Validate:
   - sample 20-50 rows where possible
   - check missing fields, schema drift, truncation, repetition, suspicious
     scores, wrong model, malformed metadata, and task-specific failure modes
   - compare substance against the experiment goal, not just file format
4. Upload to HuggingFace:
   - read `.claude/rules/huggingface.md`
   - use `.tools-venv/bin/python`
   - use `hf_utility.push_dataset_to_hub` for datasets when appropriate
   - include metadata: script, model, experiment name, job id, cluster,
     artifact status, and canary flag
5. Update:
   - `HUGGINGFACE_REPOS.md` with newest artifacts at the top
   - `EXPERIMENT_README.md` with run details, metrics, validation notes, links
   - `flow_state.json`
   - `activity_log.jsonl`
6. Run `.codex/raca/dashboard-sync.md`.
7. Tell the user:
   - partial or final status
   - row count and key metrics
   - anomalies
   - HF link
   - dashboard URL if configured
   - whether the job is still running

Critical issues such as all outputs truncated, wrong model loaded, or invalid
scores must be raised immediately.
