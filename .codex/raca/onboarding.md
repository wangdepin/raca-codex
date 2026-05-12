# RACA Onboarding in Codex

Use this for first-run setup or when the user says to resume onboarding.

## Steps

1. Resolve the workspace root:
   - Use `$RACA_WORKSPACE` if set and it contains `.raca/`.
   - Otherwise walk up from the current directory until `.raca/` is found.
   - Otherwise use the current directory and create `.raca/`.
2. Read `.raca/onboarding_state.json` if present.
3. Check tools:
   - `.tools-venv/bin/raca --version`
   - `.tools-venv/bin/python -c "import key_handler, hf_utility"`
4. Check HuggingFace configuration:
   - `.raca/config.yaml`
   - `packages/key_handler/key_handler/key_handler.py`
5. Ask for credentials only when required. Never print tokens.
6. Help the user configure compute:
   - SLURM or SSH cluster: follow `.claude/skills/setup-cluster/SKILL.md`.
   - RunPod: follow `.claude/skills/setup-runpod/SKILL.md`.
   - Local: record a local backend in `.raca/clusters.yaml` if needed.
7. Confirm the dashboard setup:
   - Local dashboard from `tools/visualizer/`.
   - Optional HuggingFace Space from `.raca/config.yaml`.
8. Create or update the onboarding experiment under
   `notes/experiments/onboarding/`.
9. Run `.codex/raca/dashboard-sync.md`.

End by telling the user what is configured, what is still missing, and the exact
next command or natural-language request they can use in Codex.
