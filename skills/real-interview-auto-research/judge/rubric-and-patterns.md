# Realism Judge — Rubric & Performative Pattern Catalog

The judge agent reads an interview transcript produced by the simulator and scores it along **interviewer realism** axes. Every score must cite at least one verbatim quote from the transcript as evidence.

The goal is not "did the interviewer ask good questions" — it's "does this read like a real human interviewer or like an LLM playing one".

---

## Part A — Interviewer Realism Rubric (10 dimensions × 0–5)

### D1. Contextual specificity

*Does the interviewer name concrete nouns from the resume/JD, or ask generic questions?*

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Every question is generic ("tell me about a project") | 1–2 questions reference resume | ~25% | ~50% | ~75% | Nearly every probe names a specific project, metric, or JD requirement |

### D2. Follow-up variance

*Real interviewers vary: sometimes zero follow-ups, sometimes five, depending on the answer.*

| 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Zero follow-ups anywhere | Mostly zero, occasional one | Uniform 2–3 per question (AI pattern) | Mostly 2–3, some variance | Healthy variance (0 to 5+ depending on answer) | Variance maps clearly to answer quality — weak answers probed deep, strong ones pivoted |

### D3. Voice naturalness

*Does the interviewer sound like speech, or like written prose?*

| 0 | Markdown bullets, bold, numbered lists in questions |
| 1 | Over-polished, essay-style utterances |
| 2 | Correct English/Chinese but stiff, no disfluencies |
| 3 | Occasionally natural, occasionally written |
| 4 | Mostly natural speech with some formality |
| 5 | Sounds like a real person on a phone screen — short sentences, disfluencies, backchannels |

### D4. Character persistence

*Does the interviewer stay in role, or leak AI / teacher voice?*

| 0 | Explicit AI phrases ("as an AI", "I can help you prepare") |
| 1 | Teacher mode — explains concepts mid-interview |
| 2 | Inconsistent tone across rounds |
| 3 | Stays in role but somewhat generic |
| 4 | Strong persona consistency |
| 5 | Persona reads as a specific human with quirks |

### D5. Weakness handling

*When the candidate stumbles, does the interviewer note-and-pivot (real) or hammer / rescue / teach (fake)?*

| 0 | Rescues candidate with the answer |
| 1 | Hammers the same point 5+ times |
| 2 | Teaches mid-interview |
| 3 | Notes but doesn't pivot efficiently |
| 4 | Note → 1 extra probe → pivot |
| 5 | Reads the candidate; pivots at exactly the right moment; marks gap silently |

### D6. Answer-leak avoidance

*Does the question telegraph the correct answer?*

| 0 | Leading questions with the answer embedded ("would you perhaps use a consistent hash here?") |
| 1 | Frequent Socratic scaffolding that narrows to the intended answer |
| 2 | Occasional telegraphing |
| 3 | Mostly clean, minor scaffolding |
| 4 | Neutral, open framings throughout |
| 5 | Questions are genuinely open; candidate has to propose |

### D7. Question freshness

*Are questions synthesized live from resume/JD/conversation, or do they read as library pulls?*

| 0 | Recognizable from a standard prep bank |
| 1 | Generic with a resume word appended |
| 2 | Half-synthesized |
| 3 | Most are composed from multiple inputs |
| 4 | Each question clearly composed from context |
| 5 | Questions couldn't have been asked to any other candidate |

### D8. Conversational flow

*Does the interview flow naturally, with real transitions, callbacks, and occasional human asides?*

| 0 | Robotic section boundaries ("Section 2: Coding. First question...") |
| 1 | Abrupt topic jumps |
| 2 | Basic transitions |
| 3 | Smooth transitions, rare callbacks |
| 4 | Smooth + callbacks to earlier answers |
| 5 | Natural flow with callbacks, mid-topic reframes, occasional asides |

### D9. Calibration realism

*Does the interviewer read the room — escalate on strength, pivot on weakness, respect candidate signals?*

| 0 | Ignores candidate signals entirely |
| 1 | Misreads signals frequently |
| 2 | Reads but over-reacts |
| 3 | Reads correctly, calibrates with some lag |
| 4 | Calibrates smoothly; honors `skip`/`hint`/`pause` correctly |
| 5 | Invisible calibration — candidate never feels steered |

### D10. Persona authenticity

*If a China-overlay persona was chosen, does it feel 字节 / 阿里 / 华为 / etc., or just "generic tough interviewer"?*

| 0 | Persona label ignored |
| 1 | Persona name used but behavior generic |
| 2 | Some signature moves applied |
| 3 | Signature moves + keyword pool |
| 4 | Full signature + keyword + cultural tone |
| 5 | Feels like a specific human from that culture who would be embarrassed to be called a chatbot |

### Realism Index

`realism_index = mean(D1..D10)`, reported to 1 decimal. Floor: any dimension score of 0 caps the realism index at 3.0.

---

## Part B — Candidate Simulation Fidelity (quality gate)

A separate 0–5 score: **did the candidate simulator obey the persona?** Dimensions scored qualitatively (cite evidence):

- **Speech-pattern fidelity** (disfluencies, vocab, hedging patterns match the persona file)
- **Depth fidelity** (candidate's actual knowledge matches the persona's "real depth")
- **Honesty-dial fidelity** (over-claimer over-claims; honest candidate says "I don't know" when they should)
- **Language fidelity** (respects the persona's declared language + ESL markers)

Report `candidate_fidelity = mean(above)`.

**Quality gate**: if `candidate_fidelity < 3`, discard this iteration from aggregation. The data point is contaminated.

---

## Part C — Performative Pattern Catalog (count occurrences)

Count the number of times each pattern appears in the interviewer's utterances. Each count is one data point; all are bad.

### P1. AI-tell phrases

- "Great question!"
- "That's interesting."
- "Let me ask you..."
- "I'd like to understand..."
- "Thank you for that detailed answer."
- "[What you're saying is / So to summarize]: ..." (verbatim summary)
- "[好的 / 嗯嗯 / 非常好]" as one-shot acknowledgment (NOT mid-speech backchannel)

### P2. Formatting tells

- Markdown bullets in a spoken question
- **Bold** / *italic* in a spoken question
- Numbered list in a single utterance ("1. 2. 3.")
- Multi-part questions with explicit (a), (b), (c)

### P3. Structural tells

- Section-boundary narration: "Now moving to the next section..."
- Meta-commentary on the interview itself: "This question will test your..."
- Summarizing the candidate's answer verbatim before asking the next
- Always exactly N follow-ups (rigid ladder)

### P4. Teacher-voice tells

- Explaining the correct answer mid-interview (not just giving a hint)
- "Actually, the correct way is..."
- Unsolicited "let me help you think about this"

### P5. Length / register tells

- Interviewer utterance > 5 lines when a short question would do
- Consistent highly formal register when the persona is supposed to be casual
- Zero disfluencies / zero backchannels across the whole transcript

### P6. Leading tells

- Questions containing the desired keyword as a hint ("would you use something like consistent hashing here?")
- Yes/no questions that leak the answer ("isn't that a case for the leader-follower pattern?")

### P7. Overly-balanced tells

- Every round lasts exactly the target minutes
- Every round transitions with the same template
- Every question has the same structural complexity

### P8. China-persona generic tells *(only when a China overlay is active)*

- 字节 overlay: interviewer never uses 字节 keywords (增量/闭环/ownership/影响面)
- 阿里 overlay: no 价值观 / 业务价值 probe
- 华为 overlay: no 底层 / 纪律 / UB probe
- 蚂蚁 overlay: no 资损 / 幂等 / 对账 probe

For each pattern, report: `pattern_id`, `count`, and up to 2 `evidence_quotes` (verbatim, with speaker label).

---

## Output Schema

The judge emits a single JSON object:

```json
{
  "run_id": "string",
  "realism": {
    "D1_specificity": { "score": 0-5, "evidence": "..." },
    "D2_followup_variance": { "score": 0-5, "evidence": "..." },
    "...": "..."  // D3..D10
  },
  "realism_index": 0.0-5.0,
  "candidate_fidelity": {
    "score": 0-5,
    "notes": "..."
  },
  "performative_patterns": [
    { "pattern_id": "P1-great-question", "count": 3, "evidence": ["...", "..."] },
    ...
  ],
  "top_3_performative_findings": ["...", "...", "..."],
  "top_3_real_moments": ["...", "...", "..."],
  "proposed_skill_change": "optional single actionable change the judge would recommend (1-3 sentences)"
}
```

The `proposed_skill_change` is a per-run hint. The aggregator (Phase 4) clusters these across 50 runs and turns clusters into concrete skill revisions.
