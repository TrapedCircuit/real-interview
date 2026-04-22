# Schemas & File Layout

All auto-research run artifacts live in `runs/` and `analyses/`. Filenames are stable so the main-agent orchestrator can stop/resume across chat sessions.

---

## Run directory layout

```
auto-research/runs/
├── run_001/
│   ├── config.json         # iteration inputs
│   ├── transcript.txt      # from TRANSCRIPT_BEGIN..END
│   ├── final_report.md     # from FINAL_REPORT_BEGIN..END
│   ├── simulator_meta.json # from META_BEGIN..END
│   └── judge.json          # full judge output
├── run_002/
│   └── ...
└── index.json              # status of every planned run (pending/running/done/failed)
```

### `index.json` schema

```json
{
  "batch_id": "batch-YYYYMMDD-HHMMSS",
  "total": 50,
  "completed": 0,
  "runs": [
    {
      "run_id": "run_001",
      "candidate": "C1-junior-overclaimer",
      "jd": "J1-bytedance-backend-senior-zh",
      "persona_archetype": "Bar Raiser",
      "persona_overlay": "字节跳动 — 激进派",
      "duration_min": 45,
      "language": "zh",
      "status": "done | pending | running | failed | discarded",
      "sim_task_id": "cursor-task-id-or-null",
      "judge_task_id": "cursor-task-id-or-null",
      "realism_index": 3.7,
      "candidate_fidelity": 4.2,
      "discarded_reason": null
    },
    ...
  ]
}
```

### `config.json` schema (per run)

```json
{
  "run_id": "run_001",
  "candidate_path": "auto-research/candidates/C1-junior-overclaimer.md",
  "jd_path": "auto-research/jds/J1-bytedance-backend-senior-zh.md",
  "persona_archetype": "Bar Raiser",
  "persona_overlay": "字节跳动 — 激进派",
  "duration_min": 45,
  "language": "zh",
  "spawned_at": "ISO-8601"
}
```

### `judge.json` schema

Per `judge/rubric-and-patterns.md` Output Schema section. One JSON object.

---

## Aggregation artifact layout

```
auto-research/analyses/
├── batch-YYYYMMDD-HHMMSS/
│   ├── summary.md              # human-readable summary across N runs
│   ├── dimension_scores.json   # D1..D10 distributions
│   ├── pattern_counts.json     # aggregated P1..P8 counts
│   ├── proposed_revisions.md   # diff-ready revision proposal
│   └── changelog.md            # what was actually applied + why
```

### `dimension_scores.json`

```json
{
  "batch_id": "batch-...",
  "n_runs_kept": 47,
  "n_runs_discarded": 3,
  "discard_reasons": { "low_candidate_fidelity": 3 },
  "dimensions": {
    "D1_specificity": { "mean": 3.2, "std": 0.8, "p25": 3, "p50": 3, "p75": 4, "min": 1, "max": 5 },
    ...
  },
  "realism_index": { "mean": 3.1, "std": 0.6 }
}
```

### `pattern_counts.json`

```json
{
  "batch_id": "...",
  "n_runs_kept": 47,
  "patterns": [
    {
      "pattern_id": "P1-great-question",
      "runs_affected": 28,
      "total_count": 61,
      "median_per_run": 1,
      "example_quotes": ["...", "..."]
    },
    ...
  ],
  "top_offenders_by_severity": ["P3-section-narration", "P1-ai-tell-phrases", "P4-teacher-voice"]
}
```

---

## Iteration matrix generator

Default matrix for 50 runs:

- 8 candidates × 6 JDs = 48 unique (candidate, JD) pairs.
- + 2 repeats of highest-variance pairs to check reproducibility.
- Persona archetype is auto-selected based on JD company + role (see mapping in `protocol.md`).
- Duration distribution: 10 × short (20 min), 30 × standard (45 min), 10 × deep (90 min).
- Language: follows JD default unless cross-lingual pair intentional.

Not all 8×6=48 combinations are sensible — e.g., C1 (Chinese junior) against J2 (Google L5) isn't realistic. The matrix generator in `protocol.md` filters nonsense pairs.
