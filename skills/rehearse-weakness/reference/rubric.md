# Scoring Rubric

Six dimensions, each scored **0–5**. Every score **must** cite at least one concrete evidence quote from the interview transcript — otherwise it's a vibe-rating and the report fails its own purpose.

---

## Dimension 1 — Technical Depth

*How deeply does the candidate understand what they claim to know?*

| Score | Behavior Anchor |
|---|---|
| 0 | Can't justify any claim past rung 1 of the follow-up ladder. |
| 1 | Surface fluency; falls apart under the 2nd follow-up. |
| 2 | Answers mechanisms correctly but can't produce numbers or failure modes. |
| 3 | Handles 3–4 rungs on most claims; numbers are estimates, not memories. |
| 4 | 5-rung depth on primary expertise; cites real measurements and real bugs. |
| 5 | Teaches the interviewer something in their own claimed area. Specific, numeric, grounded in production. |

---

## Dimension 2 — Problem Solving & Communication

*Can they break down unfamiliar problems and think out loud clearly?*

| Score | Behavior Anchor |
|---|---|
| 0 | Silence or non-sequitur responses to open-ended prompts. |
| 1 | Jumps to an answer without scoping; ignores edge cases. |
| 2 | Can scope with heavy prompting; communication is disorganized. |
| 3 | Scopes and clarifies assumptions; articulates tradeoffs when asked. |
| 4 | Proactively enumerates alternatives; self-corrects mid-thought; concise. |
| 5 | Thinks visibly and structurally; surfaces the hidden question under the stated one. |

---

## Dimension 3 — Project Ownership & Impact

*Did they really own the project they put on the resume?*

| Score | Behavior Anchor |
|---|---|
| 0 | Can't distinguish own work from team's; no measurements. |
| 1 | Narrates project at the PR-description level; no tradeoffs. |
| 2 | Knows their piece but deflects on metrics and failures. |
| 3 | Owns scope, measurement, and at least one failure story with a postmortem. |
| 4 | Articulates tradeoffs considered and rejected; describes disagreement handling. |
| 5 | Clearly drove the project's technical direction; knows what they'd redo and why. |

---

## Dimension 4 — Language / Runtime Mastery

*Do they understand the tools they claim to use, below the API surface?*

| Score | Behavior Anchor |
|---|---|
| 0 | Can't explain basic semantics (references vs values, sync vs async, etc.). |
| 1 | API-level user only; stumbles on "how does that work under the hood?". |
| 2 | Knows idioms but can't explain cost; vague on memory/concurrency. |
| 3 | Confidently explains 1–2 runtime mechanisms; knows common gotchas. |
| 4 | Can diagnose a subtle bug in their language's semantics on the spot. |
| 5 | Has firsthand debugging experience with UB / JIT / scheduler / GC; reads source. |

---

## Dimension 5 — System Design

*Can they design a system that could survive contact with production?*

| Score | Behavior Anchor |
|---|---|
| 0 | Can't scope; no capacity estimate; component salad. |
| 1 | Names components but can't justify any choice over alternatives. |
| 2 | Gives a workable design but weak on consistency, failure modes, cost. |
| 3 | Covers capacity, data model, hot path, one failure mode convincingly. |
| 4 | Hits all dimensions in Round Type 5 with reasonable tradeoffs and pushback resilience. |
| 5 | Designs with operational empathy — observability, evolution, cost envelope — and argues its weaknesses before being asked. |

*Weight down if JD is not a design-heavy role; note N/A if no design round was run.*

---

## Dimension 6 — Seniority / Behavioral Signals

*Does the candidate behave at the level the JD targets?*

| Score | Behavior Anchor |
|---|---|
| 0 | Blames others; no reflection; rehearsed clichés only. |
| 1 | Gives only sanitized stories; deflects real tension. |
| 2 | Provides specific stories but weak on self-critique or ownership. |
| 3 | Specific, honest stories; demonstrates learning loop and conflict navigation. |
| 4 | Articulates frameworks for technical judgment; pushes back thoughtfully when appropriate. |
| 5 | Operates at the senior-leader level: thinks about team, strategy, and second-order effects without being prompted. |

---

## Overall Recommendation Band

Map the 6 scores to a single band. The table below is a guide, not arithmetic — calibrate against the JD's level.

| Avg Score | Floor Score | Band |
|---|---|---|
| ≥ 4.5 | ≥ 4 in all | Strong Hire |
| ≥ 4.0 | ≥ 3 in all | Hire |
| ≥ 3.5 | ≥ 3 in JD-critical dims | Lean Hire |
| ≥ 2.5 | — | Lean No Hire |
| ≥ 1.5 | — | No Hire |
| < 1.5 | — | Strong No Hire |

**Critical dimensions** are the ones most aligned with the JD (e.g., System Design for a Staff role, Technical Depth + Language Mastery for a systems-IC role, Behavioral for an EM).

A single dimension score below 2 on a **critical** dimension caps the overall band at Lean No Hire regardless of averages.

---

## Evidence Rule

Every score must have:

- At least one **direct quote** from the candidate's answer (paraphrased if long).
- At least one **interviewer observation** (e.g., "stalled at the 2nd follow-up on consistency").
- Optional but encouraged: counterfactual — "a 4-score answer here would have said X".

If you cannot produce evidence for a score, the score is too high or too low. Recalibrate.

---

## Weakness Specification Rule

In the final report, each weakness must follow this format:

```
- Area: <dimension + sub-area>
- What was observed: <what the candidate said or failed to say>
- Where it mattered: <which round, which question>
- Why it matters for this JD: <tie to a specific JD requirement>
- How to close the gap in 30 days: <concrete, named resources or projects>
```

No "work on system design" one-liners. No generic "read more papers" filler.

---

## Study Plan Rule

The 30-day plan lists 3–5 items, each with:

- **Gap addressed**: pointer to a weakness bullet above.
- **Action**: a verb and a named artifact (book chapter, paper title, repo to read, project to build, exercise set).
- **Success criteria**: "you should be able to explain X without notes" or "you should be able to write a working Y in under Z minutes".
- **Time budget**: hours or days, honestly estimated.

Plans that boil down to "study more" are useless. Refuse to produce them.
