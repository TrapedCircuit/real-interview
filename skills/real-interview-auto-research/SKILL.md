---
name: real-interview-auto-research
internal: true
description: >-
  Developer-only skill that runs a 50-iteration self-evaluation loop on the
  real-interview skill. Spawns Cursor subagents to simulate mock interviews
  across a matrix of candidate personas and JDs, scores transcripts on
  "real vs performative" axes with an Opus-backed judge, aggregates findings,
  and auto-applies concrete skill revisions with a changelog. Install only
  with INSTALL_INTERNAL_SKILLS=1. Use when the user is developing the
  real-interview skill itself and says auto-research, run auto-research,
  iterate the interview skill, test realism, 开启 auto research, or wants
  to stress-test and self-improve the real-interview skill.
---

# Real-Interview Auto-Research

Meta-evaluation loop that uses the `real-interview` skill against itself. Drives the skill toward **realistic interviewer behavior** and away from **performative / LLM-tell patterns** by iterating 50 simulated interviews, scoring each on realism axes, clustering findings, and applying concrete edits to the skill files.

## When to Use

- `run auto-research` / `开启 auto research` / `iterate the interview skill`
- User asks for "make the interview more realistic", "remove performative patterns", or similar.
- User wants to stress-test the skill across many candidate/JD combinations.

## Quick Start

1. **Verify inputs exist**: 8 candidates in `candidates/`, 6 JDs in `jds/`, judge rubric in `judge/`, simulator prompt in `orchestrator/`.
2. **Read the protocol**: `protocol.md` is the step-by-step orchestration the main agent follows.
3. **Confirm mode with user** (default if skill is invoked without args):
   - Batch size: 50
   - Pilot first: yes (3 runs, gated review)
   - Backend: Cursor `Task` tool subagents
   - Models: Sonnet 4.5 for simulator, Opus 4 for judge
   - Apply revisions: auto, with changelog
4. **Kick off Phase A** (planning) → Phase B (pilot) → gated → Phase C (47 more) → D (aggregate) → E (auto-apply).

## Phase Map

```
A. Plan matrix       → runs/index.json
B. Pilot 3 runs      → runs/run_001..003/
   ↓ gated review with user
C. Full 47 runs      → runs/run_004..050/
D. Aggregate         → analyses/batch-$id/
E. Auto-apply diffs  → edits to SKILL.md / personas.md / question-bank.md / ...
F. Done + suggest next loop
```

See `protocol.md` for the detailed step-by-step.

## Key Inputs

| File | Purpose |
|---|---|
| `candidates/C1..C8.md` | 8 candidate personas with real-depth + speech patterns |
| `jds/J1..J6.md` | 6 JDs (ByteDance / Google / Alibaba / Meta / Startup / Huawei) |
| `judge/rubric-and-patterns.md` | 10-dimension realism rubric + 8-category performative catalog |
| `judge/judge-prompt.md` | System prompt for each judge subagent |
| `orchestrator/simulator-prompt.md` | System prompt for each interview simulator subagent |
| `orchestrator/schemas.md` | JSON schemas for run records and aggregations |
| `protocol.md` | The main-agent orchestration procedure (A → F) |

## Output Location

- `runs/` — per-run artifacts (transcript, final report, judge JSON)
- `analyses/batch-$id/` — aggregation + proposed revisions + changelog

## Design Principles

- **Real candidates fail realistically.** Candidate simulation fidelity gates each data point — iterations where the candidate simulator "helps" (answers beyond the persona's real depth) are discarded.
- **Judge is the iteration signal.** Opus backs the judge because the signal quality directly drives revision quality.
- **Citation or no score.** Every rubric score in a judge output must cite a verbatim transcript quote. No vibe-grading.
- **Durable state.** `runs/index.json` is the source of truth — the batch is resumable across chat sessions.
- **Gated scale-up.** Pilot runs must be reviewed by the user before burning compute on the remaining 47.
- **Auto-apply with changelog.** Revisions are written as concrete diffs with evidence citations so the user can audit and revert any single change.

## Safety Rails

- **Never modify `auto-research/` itself via auto-apply.** The harness is the reference frame — if the harness changes, we can't compare before/after. Only files under `SKILL.md`, `README.md`, `reference/*.md`, `templates/*.md`, `rehearse-weakness/**` are eligible for auto-apply.
- **Lint after apply.** Run `ReadLints` after every batch's revisions.
- **Changelog is the commit story.** Every applied edit gets logged with `before` / `after` / `evidence` so the user can git-commit confidently.

## Limitations

- Simulator plays both interviewer and candidate in one subagent — same base model on both sides. Partially mitigated by: (a) strong persona attachment, (b) candidate-fidelity gate, (c) diversity across runs. Known residual confound.
- Judge shares model family with simulator — some blind spots. Using Opus vs Sonnet mismatch reduces this but doesn't eliminate it.
- Web-research phase is simulated from model world-knowledge, not actually run, to keep iteration cost bounded.
