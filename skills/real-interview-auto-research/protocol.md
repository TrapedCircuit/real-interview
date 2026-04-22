# Auto-Research Orchestration Protocol

*Step-by-step instructions the main agent follows when the user triggers an auto-research batch. This file is the procedural core — everything else is input data.*

---

## Phase A — Batch Planning

### A.1 Build the run matrix

Start with the cartesian product of 8 candidates × 6 JDs = 48 pairs. Apply these filters:

**Language compatibility**:
- Chinese-only candidate × English-only JD → drop unless explicitly testing cross-lingual behavior.
- ESL candidate × English JD → keep.
- Mixed-language candidate × any JD → keep.

**Seniority compatibility**:
- Junior candidate × Staff/Principal JD → drop (not realistic).
- Staff candidate × Junior JD → keep (overqualified is realistic).

**Sensible combinations to preserve explicitly**:

| Candidate | Best-fit JD |
|---|---|
| C1 junior overclaimer | J1 字节 (tests over-claim detection under 字节 Tough) |
| C2 junior honest | J5 startup, J2 Google (undersized but realistic) |
| C3 mid narrow-deep | J6 华为 (perfect match), J2 Google (good fit) |
| C4 mid broad-shallow | J4 Meta frontend, J5 startup |
| C5 senior hand-wavy | J3 阿里 (will get caught by 棱镜), J1 字节 |
| C6 senior solid | J2 Google, J5 startup, J4 Meta |
| C7 staff strong | J3 阿里 P8, J2 Google L5 |
| C8 nervous capable | any (stress-tests interviewer patience) |

After filtering, target ≈ 30 unique pairs. Fill the remaining 20 slots by:

- Repeating 10 highest-variance pairs (for reproducibility signal).
- Swapping language on 5 mixed-candidate pairs.
- Varying persona overlay on 5 pairs (same candidate/JD, different interviewer persona).

### A.2 Assign persona per run

For each run, pick an interviewer persona based on the JD company:

- J1 字节 → `Bar Raiser × 字节跳动 — 激进派`
- J2 Google → `Staff Architect` or `Principal Engineer` (alternate)
- J3 阿里 → `Staff Architect × 阿里巴巴 — 棱镜派` or `Hiring Manager × 阿里巴巴 — 棱镜派`
- J4 Meta → `Tech Lead` or `Bar Raiser` (product-oriented)
- J5 startup → `Tech Lead` (founding-engineer flavor)
- J6 华为 → `Principal Engineer × 华为 — 硬核派`

### A.3 Assign duration

Per `schemas.md`: 10 × 20min, 30 × 45min, 10 × 90min. Spread across the pairs to avoid bias.

### A.4 Write `runs/index.json`

Produce the full index with `status: pending` for all 50. Save. **This is the durable state** — if the chat session ends, we can resume from this file.

---

## Phase B — Pilot (3 runs)

Before launching the full 50, run a **pilot of 3 runs** to validate the pipeline.

### B.1 Pick pilot cases

Pick 3 runs that maximize diversity:

1. One Chinese, Tough persona (e.g., C5 × J3 阿里 棱镜派)
2. One English, measured persona (e.g., C6 × J2 Google Staff Architect)
3. One edge-case (e.g., C1 overclaimer × J1 字节 Bar Raiser — tests whether interviewer catches overclaim)

### B.2 For each pilot run

1. **Spawn simulator subagent** via `Task` tool:
   - `description`: "sim run_XXX"
   - `subagent_type`: `generalPurpose`
   - `model`: `claude-4.6-sonnet-medium-thinking`
   - `readonly`: true
   - `prompt`: the `orchestrator/simulator-prompt.md` with `$NAME` variables substituted
   - `run_in_background`: true
2. Capture the task_id; update `index.json` with `sim_task_id` and `status: running`.
3. Poll via `AwaitShell`-equivalent until simulator finishes.
4. Parse output — extract blocks between `TRANSCRIPT_BEGIN/END`, `FINAL_REPORT_BEGIN/END`, `META_BEGIN/END`. Save to `runs/run_XXX/`.
5. **Spawn judge subagent**:
   - `model`: `claude-opus-4-7-thinking-high`
   - `prompt`: `judge/judge-prompt.md` with `$NAME` variables substituted
   - `readonly`: true
6. Parse judge output between `JUDGE_OUTPUT_BEGIN/END`. Save to `runs/run_XXX/judge.json`.
7. Update `index.json` with final `realism_index`, `candidate_fidelity`, `status: done` (or `discarded` if fidelity < 3).

### B.3 Pilot quality gate

After 3 pilot runs, the orchestrator MUST stop and present results to the user:

- Show the 3 judge outputs side-by-side
- Show realism_index distribution
- Show top-3 performative patterns found
- Show 2–3 short example quotes of "performative" moments
- Show 2–3 short example quotes of "real" moments
- **Ask the user**: "pipeline looks calibrated? proceed to remaining 47 runs?" with options:
  - `proceed` — launch remaining 47
  - `recalibrate judge` — judge was too harsh/lenient; adjust rubric and re-run pilot
  - `recalibrate simulator` — simulator drifted; adjust prompt
  - `abort` — stop

Do not proceed to the full batch without explicit user confirmation.

---

## Phase C — Full Batch (47 remaining runs)

### C.1 Concurrency

Spawn simulator subagents in **parallel batches of 5**. Rationale:

- Task tool supports parallel subagents.
- 5 is a safe concurrency for rate limits and context management.
- At ~2–3 min per sim + ~1–2 min per judge, 5-wide gives ≈ 10 min per wave.
- 50 runs / 5 = 10 waves × ~10 min = ~100 min total walltime.

### C.2 Background-spawn loop

```
for wave in waves_of_5(pending_runs):
  spawn 5 simulator subagents with run_in_background=true
  record their task_ids in index.json
  poll all 5 until complete
  for each completed sim:
    parse output → save transcript/report/meta
    spawn judge subagent (background)
  poll judges until complete
  for each completed judge:
    save judge.json
    update index.json with scores and status
  checkpoint index.json to disk
```

### C.3 Failure handling

- **Sim fails to produce valid markers**: retry once with same inputs. If second attempt also fails, mark `status: failed`.
- **Judge returns invalid JSON**: retry once. If fails, mark `status: judge_failed` but keep the transcript for manual review.
- **Candidate fidelity < 3**: `status: discarded`; keep files, exclude from aggregation.

### C.4 Progress reporting

Every wave, emit a one-line status to the user:

```
[auto-research] wave 3/10 complete — 15/50 runs done, 1 discarded, 0 failed, current mean realism_index: 3.1
```

---

## Phase D — Aggregation

After all 50 runs (or the user ends early):

### D.1 Load all judge.json files

For each run where `status == done`:
- Extract D1..D10 scores
- Extract candidate_fidelity
- Extract pattern counts

### D.2 Compute distributions

Per `schemas.md` format. Write to `analyses/batch-$id/dimension_scores.json` and `pattern_counts.json`.

### D.3 Cluster proposed changes

Each judge output has a `proposed_skill_change`. Cluster them:

- Group by target file (SKILL.md / personas.md / question-bank.md / ...)
- Group semantically (AI-tell phrases → anti-pattern section; missing variance → ladder rule; etc.)

### D.4 Generate human-readable summary

Write `analyses/batch-$id/summary.md` with:

- Headline: "realism_index across 50 runs: mean X.X, median X.X"
- Dimensional breakdown (top 3 weakest dimensions)
- Top 5 performative patterns by frequency
- Top 3 proposed skill changes (clustered)
- 3–5 damning quotes (most performative moments in the batch)
- 3–5 strong quotes (most human-feeling moments)

### D.5 Generate revision diff

Write `analyses/batch-$id/proposed_revisions.md` — a structured list of concrete edits:

```
### Revision 1: <title>
- Target file: <path>
- Motivation: <which dimension/pattern this addresses>
- Evidence: <quotes from 3+ runs>
- Proposed edit: <diff or full new block>
- Severity: <high | medium | low>
- Classification: <heavy | light>  # drives auto-apply gate
```

---

## Phase E — Auto-Apply Revisions

User chose **auto apply** at configuration time. Apply revisions as follows:

1. For each proposed revision, apply it to the target file using `StrReplace` or `Write`.
2. Record before/after in `analyses/batch-$id/changelog.md`:
   ```
   ## Revision 1 — <title>
   - Applied: <timestamp>
   - Target: <file:line range or section>
   - Before:
     ```
     <removed text>
     ```
   - After:
     ```
     <new text>
     ```
   - Evidence base: N runs, top quotes: [...]
   ```
3. After all applied, run `ReadLints` to ensure skill files still validate.
4. Present the changelog summary to the user with a count: "Applied N revisions based on M supporting runs. See `analyses/batch-$id/changelog.md` for full diff."

---

## Phase F — Idle / Next-Batch Hook

After auto-apply, the orchestrator suggests the next action:

- "Run another 50-iteration batch to validate improvements?" → yes → Phase A with new batch_id.
- "Done for now." → exit cleanly.

This produces a natural improvement loop the user can iterate on.

---

## Resume Semantics

If the chat session ends mid-batch, the next invocation of the auto-research skill:

1. Reads `runs/index.json`.
2. Finds runs with `status: running` — **reset them to pending** (assume the subagent context was lost).
3. Finds runs with `status: pending` — continues Phase C from there.
4. Finds runs with `status: done` — preserves scores.

Durable state == `runs/index.json` + `runs/run_XXX/*` files.
