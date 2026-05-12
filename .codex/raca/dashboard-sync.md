# Dashboard Sync in Codex

Run after artifact upload, experiment note changes, state transitions, or when
the user asks to refresh the dashboard.

## Steps

1. If syncing one experiment, read:
   - `notes/experiments/<experiment>/HUGGINGFACE_REPOS.md`
   - `notes/experiments/<experiment>/flow_state.json`
   - `notes/experiments/<experiment>/activity_log.jsonl`
2. Import experiment data:

```bash
cd "$RACA_WORKSPACE"
.tools-venv/bin/python tools/visualizer/scripts/import_experiments.py
```

If `.tools-venv` is missing, use `python3` only as a fallback and report that
the preferred venv was unavailable.

3. Trigger remote dashboard refresh if configured:

```bash
cd "$RACA_WORKSPACE"
DASHBOARD_URL=$(.tools-venv/bin/python - <<'PY'
import yaml
from pathlib import Path
cfg = yaml.safe_load(Path(".raca/config.yaml").read_text()) or {}
dashboard = cfg.get("dashboard") or {}
print(dashboard.get("url") or "")
PY
)
if [ -n "$DASHBOARD_URL" ]; then
  curl -s -X POST "${DASHBOARD_URL}/api/experiments/sync"
else
  echo "No dashboard URL configured; skipped remote refresh"
fi
```

4. Report:
   - experiments updated
   - new HF artifacts found
   - dashboard URL, if configured
   - any import or refresh errors

Do not rebuild or deploy the visualizer for routine data syncs. Build and deploy
only when visualizer source code changed and the user approved that deployment.
