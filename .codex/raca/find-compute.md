# Find Compute in Codex

Use this before choosing where to run a job unless the user already selected a
target.

## Steps

1. Read `.raca/clusters.yaml` and `.raca/config.yaml`.
2. Extract job needs from the experiment:
   - GPU type and count
   - VRAM
   - wall time
   - storage
   - network or dataset access
   - budget or priority constraints
3. For each configured SLURM cluster:
   - use `raca ssh <cluster> "sinfo ..."` and, when relevant,
     `raca ssh <cluster> "squeue ..."`
   - use `sbatch --test-only` where available to test partitions and qos
4. For RunPod:
   - verify `$RUNPOD_API_KEY`
   - check available GPU types and prices when the API is configured
5. For local:
   - check `nvidia-smi` or the local backend health.
6. Present a short ranked recommendation with tradeoffs.
7. Ask for confirmation before spending money or submitting real compute.
8. Log the selected compute target in the experiment files.
