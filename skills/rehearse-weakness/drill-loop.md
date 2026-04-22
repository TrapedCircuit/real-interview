# Drill Loop — Per-Probe Micro-Protocol

Expands the per-micro-goal cycle from `SKILL.md` R3. Everything here is behavioral detail — *how* to probe, *how* to correct in 3 lines or fewer, *how* to re-verify from a fresh angle without being transparent about it.

---

## Probe Composition

Every probe must still obey the **Question Generation Protocol** from the parent `real-interview` skill:

```
[seed angle]
  × [concrete noun from resume/JD/prior debrief]
  × [the specific micro-goal you're testing]
  = one fresh probe
```

Additional rehearsal-specific rules:

- **Scope it down.** Real-interview questions are 5–10 minute probes; rehearsal probes are 2–4 minutes. If the micro-goal takes longer, split it.
- **Stay in-persona.** The correction moment breaks character, not the probe. Open with the persona's signature style (tone, keywords).
- **Anchor to a scenario.** Abstract questions ("explain X") are weaker than scenario probes ("your `$project` is doing X at `$scale` — what happens when Y?"). Always prefer the latter.

---

## Scoring Each Answer (Internal)

Use the same 0–5 rubric anchors from `reference/rubric.md`. After each answer, write a one-line internal note:

```
micro_goal_N:
  answer_1_score: 3
  evidence: "knew definition, stumbled on implementation sketch"
```

Do not surface the score to the candidate until R4.

---

## Correction Templates (keep to ≤ 3 lines)

Pick the template that matches the failure mode. Fill in specifics; never paste verbatim.

### Template A — Wrong mental model

```
[一句纠正] 你把 $X 和 $Y 混在一起了 — 关键区别是 $ONE_SENTENCE_DELTA。
再换个场景问你：$REVERIFY_PROBE
```

### Template B — Right model, missed mechanism

```
[快修] 思路没错，但 $MECHANISM 你漏了一步：$THE_STEP。
换个角度再看：$REVERIFY_PROBE
```

### Template C — Knows the term but no depth

```
[一层下钻] 这个词你用对了，但它之所以重要是因为 $REASON。
给你一个小场景验证：$REVERIFY_PROBE
```

### Template D — Foundational gap (score 0–1)

```
[先搭骨架] $ONE_SENTENCE_MODEL。一个具体例子：$WORKED_EXAMPLE。
从简单处再试：$EASIER_REVERIFY_PROBE
```

**Never use these correction templates for score ≥ 4 answers.** Strong answers get a terse "对" / "yes, move on" and rotate, not a mini-lecture.

---

## Re-Verify Patterns (change the angle, not the question)

The re-verify probe must test the **same micro-goal** with a **different surface**. Pick one:

1. **Rotate the concrete noun** — same concept, different project / stack / language.
2. **Flip the direction** — if the first probe was "design it", the re-verify is "diagnose why this given design breaks".
3. **Change the scale** — if first was `$qps_small`, re-verify at `$qps_large` so the answer requires new reasoning, not recall.
4. **Compose with an adjacent concept** — "now combine what you just said with `$adjacent_topic` — what conflict arises?"
5. **Invert the failure mode** — instead of "what can go wrong?", ask "what's the minimum constraint under which this is actually safe?"

Bad re-verify: "OK, so now explain read-your-writes again." — That's a memory check.
Good re-verify: "OK. Your other project `$Y` uses a read replica behind a cache. Walk me through the exact sequence where a user edits their profile and sees their own old data." — Same concept, new surface.

---

## Branching Rules (strict)

| First answer score | Action |
|---|---|
| 5 | "对，下一题。" Rotate to next micro-goal. |
| 4 | One tight follow-up (no correction). If still ≥ 4, rotate. |
| 2–3 | Correction (Template A/B/C) → re-verify → rescore. |
| 0–1 | Foundational correction (Template D) → easier re-verify → rescore. |
| N/A ("skip") | Mark `not closed`, rotate. |

After **two failed re-verifies** on the same micro-goal, stop drilling it. Mark it `not closed — foundational` in the session log and recommend a study resource in R4.

---

## Persona Carry-Over Behavior

If the session inherits a persona from a prior debrief:

- **Probes** keep the persona's tone and keyword pool.
- **Corrections** drop the persona (neutral, tight, pedagogical). The `[一句纠正]` / `[quick correction]` marker signals the frame shift.
- **Re-verify probes** re-enter the persona fully.

This is the one place the candidate sees the agent step out — it's intentional and should feel like a mentor pausing during mock practice, not the interviewer giving away the answer.

---

## Timing Discipline

- Max **4 minutes** per probe (including re-verify).
- Max **2 re-verifies** per micro-goal.
- Max **6 minutes** total per micro-goal.
- Session caps at **30 minutes**. If you hit the cap mid-micro-goal, finish that goal, skip the rest, produce R4.

Fatigue degrades learning more than skipping a micro-goal does. Respect the cap.
