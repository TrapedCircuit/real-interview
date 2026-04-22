# auto-research

Self-evaluation and self-improvement harness for the `real-interview` skill. Runs a 50-iteration batch of simulated mock interviews, scores each transcript on realism axes with an Opus-backed judge, and applies the aggregated findings as concrete revisions to the skill files.

## Why this exists

The `real-interview` skill's value depends on how much the simulated interviewer feels like **a real interviewer** rather than an LLM playing one. The difference shows up in lots of small ways — disfluencies, follow-up variance, avoidance of "Great question!" openers, etc. That's hard to assess by reading one transcript. At 50 transcripts × a strict rubric, the signal becomes clear enough to turn into concrete edits.

## How it works

1. Plan a matrix of `candidate × JD × persona × duration × language` across 50 runs (`protocol.md` Phase A).
2. Run a 3-run **pilot** gated by user review (Phase B).
3. Launch the remaining 47 runs in parallel waves of 5 Cursor subagents each (Phase C).
4. Per run, a **simulator subagent** (Sonnet) produces a transcript + final report, then a **judge subagent** (Opus) scores it (realism rubric + performative pattern catalog).
5. Aggregate findings across all 50 into a dimension-score distribution + pattern frequency table + clustered revision proposals (Phase D).
6. Auto-apply revisions with a changelog (Phase E).
7. Suggest the next batch for a continuous improvement loop (Phase F).

## Directory layout

```
auto-research/
├── SKILL.md                     # skill entry, user-facing
├── README.md                    # this file
├── protocol.md                  # step-by-step orchestration (the procedural core)
├── candidates/                  # 8 candidate personas
│   ├── C1-junior-overclaimer.md
│   ├── C2-junior-honest.md
│   ├── C3-mid-narrow-deep.md
│   ├── C4-mid-broad-shallow.md
│   ├── C5-senior-handwavy.md
│   ├── C6-senior-solid.md
│   ├── C7-staff-strong.md
│   └── C8-nervous-capable.md
├── jds/                         # 6 target JDs
│   ├── J1-bytedance-backend-senior-zh.md
│   ├── J2-google-l5-infra-en.md
│   ├── J3-alibaba-staff-architect-zh.md
│   ├── J4-meta-senior-frontend-en.md
│   ├── J5-startup-fullstack-en.md
│   └── J6-huawei-systems-ic-zh.md
├── judge/
│   ├── rubric-and-patterns.md   # 10-D rubric + 8-category performative catalog
│   └── judge-prompt.md          # judge subagent system prompt
├── orchestrator/
│   ├── simulator-prompt.md      # interview simulator subagent system prompt
│   └── schemas.md               # JSON schemas + file layout for runs/analyses
├── runs/                        # per-run artifacts (generated)
└── analyses/                    # aggregation + changelogs (generated)
```

## Running

In any Cursor chat where the `real-interview-auto-research` skill is loaded:

> Run auto-research — 50 iterations, pilot first, auto-apply.

or in Chinese:

> 开启 auto-research 跑 50 次

The main agent will execute `protocol.md` step by step. You'll be asked to confirm after the 3-run pilot.

## Stopping / Resuming

Durable state lives in `runs/index.json`. Mid-batch interruptions are safe — the next auto-research invocation will resume from the first `pending` run.

To abort: say `abort auto-research` and no more subagents will be spawned; existing runs are preserved for audit.

## Cost / Time (rough)

- 50 × (1 sim + 1 judge) = 100 subagent invocations.
- ~2–3 min per simulator (Sonnet), ~1–2 min per judge (Opus).
- Concurrency 5-wide → ~100 minutes walltime from pilot to full batch done.

## What gets modified

Auto-apply edits only these files (safety rail):

- `SKILL.md` (main real-interview)
- `rehearse-weakness/SKILL.md`
- `reference/personas.md`
- `reference/question-bank.md`
- `reference/rubric.md`
- `reference/research-guide.md`
- `templates/*.md`
- `rehearse-weakness/drill-loop.md`
- `rehearse-weakness/templates/*.md`

**The harness itself (`auto-research/**`) is never auto-modified** — it's the reference frame.
