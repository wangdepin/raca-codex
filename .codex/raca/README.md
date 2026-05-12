# RACA for Codex

These files adapt RACA's Claude Code workflow to Codex. Codex does not run
Claude slash commands, skills, hooks, or agents automatically, so the playbooks
here tell Codex how to perform the same actions directly.

## Main Files

- `lifecycle.md` - end-to-end experiment behavior.
- `commands.md` - Codex equivalents for `/raca:*` commands.
- `onboarding.md` - first-run setup.
- `preflight.md` - red-team review and canary gate.
- `run-job.md` - submit and monitor jobs.
- `harvest-and-report.md` - validate, upload, report, and sync.
- `dashboard-sync.md` - update dashboard data.
- `find-compute.md` - choose a compute target.

The detailed source material still lives in `.claude/`. Treat these Codex files
as the routing layer and the `.claude/` files as deep references.
