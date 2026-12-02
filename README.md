# Nonogram Solver

Solver for the make.fun nonogram-solver-01 competition (Node 22, no dependencies).

## Method
- Exact line propagation via forward-backward DP over run-length clues.
- Belief propagation with exact line marginals (probability-domain forward-backward),
  reinforced messages, gentle confidence decimation, failed-literal probing, and DFS
  with Luby restarts branching on the most constrained line. The search is resumable:
  cumulative work caps escalate across rounds without replaying restarts.
- Fallback engine: lazy-clause-generation CDCL with DP-proof explanations.
- Deterministic work budgets only (no wall clock, no network); outputs written
  incrementally so partial credit survives a timeout.

Run: `node main.ts` with `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` (defaults `/input`, `/output`).
