---
description: "Render a compact, read-only snapshot of persistent research state and recommend the next research action"
---

# Research Status — Compact Context Rendering

Render persistent research state as a compact working snapshot.

Use this command to resume research in a fresh session, inspect progress, or
decide whether further exploration or verification is worthwhile without
re-reading the entire research history.

This command is **read-only**. It writes nothing and consumes no research budget.

## User Input

```text
$ARGUMENTS
```

Optional:

- `full` renders larger slices, up to 3× configured slice sizes while still
  respecting the context cap;
- any other text acts as a topic/question filter for matching curated findings
  and candidates.

## Steps

### 1. Locate research state

Resolve `RESEARCH_DIR` exactly as in `/speckit.research-init`, including custom
`state.directory` and direct use of `state.fallback_directory`.

If no initialized research state exists, say so and recommend:

```text
/speckit.research-init
```

Do not create or repair state.

### 2. Load compact slices

Read the resolved rendering sizes and context cap from `budget.md`, then load:

- `budget.md`: mission(s), budget table, stop conditions, last 5 action-log rows;
- `curated.md`: top `curated_slice` findings by importance; count remaining;
- `candidates.md`: up to `candidates_slice` rows with `new` or `inspected`
  status; count remaining;
- `verification.md`: counts by verdict, refuted critical/load-bearing claims,
  and critical findings without adequate verification;
- `observations.md`: last `observations_slice` entries.

Do not read full `evidence.md`, `spec.md`, `plan.md`, or unrelated files.

For legacy initialized state without an `## Active Configuration` section,
resolve non-budget settings using `/speckit.research-init` precedence and note
that the persistent configuration is missing. Do not repair it from this
read-only command and never reset the budget table.

Keep output within `context_tokens`. If necessary, truncate lower-importance
material first and state what was omitted.

### 3. Render the snapshot

```markdown
# Research Status — <work item> (<date>)

**Mission**: <mission lines>

**Budget**:
searches <remaining>/<budget> ·
inspections <remaining>/<budget> ·
verifications <remaining>/<budget>

**Curated Findings** (<shown>/<total>, cap <cap>):

| ID | Importance | Finding | Verification |
|---|---|---|---|
...

**Open Frontier** (<shown>/<total> candidates):
<compact candidate list>

**Verification**:
<n> verified · <n> refuted · <n> unverifiable

⚠ Critical claims needing verification: <list or "none">

⚠ Refuted claims — do not rely on these: <list or "none">

**Recent Activity**:
<observation slice, one line each>
```

Where verification status is unknown from loaded state, say `not verified`
rather than inferring it.

### 4. Recommend exactly one next action

Choose one recommendation from the state:

1. Important critical claims need verification and verification budget remains
   → `/speckit.research-verify`.
2. Material mission/question gaps remain and exploration budget remains
   → `/speckit.research-explore <question>`.
3. Research has low marginal gain, budget is exhausted, or remaining gaps are
   non-material → `/speckit.research-report`.
4. Research is adequately complete and important claims are sufficiently
   verified → `/speckit.research-report`, then `/speckit.plan` or
   `/speckit.tasks`.
5. Research state is empty → `/speckit.research-explore <mission>`.

State the reason in one sentence.

Do not recommend additional research merely because budget remains. Base the
recommendation on material uncertainty and expected value of further research.

## Guardrails

- Read-only: no file writes, budget changes, timestamp updates, or repairs.
- Render slices, not whole files.
- Counts stand in for omitted state.
- Do not infer evidence that is not represented in research state.
- The recommendation must follow from rendered state.
- If files are missing, corrupt, or inconsistent, report the problem instead of
  guessing or silently recreating them.
