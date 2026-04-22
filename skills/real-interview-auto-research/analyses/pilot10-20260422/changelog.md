# Changelog — pilot10-20260422 revisions

Applied: 2026-04-22 19:55 UTC · Batch: pilot10-20260422 · Evidence: 10 judged runs

All revisions derived from Opus-backed realism judges scoring 10 simulated interviews across 5 candidate personas × 5 JDs × multiple archetype/overlay combinations. Each revision below lists the supporting runs (judges who independently flagged the pattern).

---

## Revision 1 — Ask the symptom, not the mechanism (Answer-leak avoidance)

**Target file**: `SKILL.md` (Phase 4 → Non-negotiable Rule #5 + Anti-Patterns section)

**Motivation**: D6 (answer_leak_avoidance) was the weakest dimension across all 10 runs (mean 3.60). Pattern P6 (leading / answer-leak) had **11 occurrences across all 10/10 runs** — the most pervasive performative tell.

**Evidence (supporting runs)**:

- run_001: "`check-then-act 在这里有什么问题，你怎么解？`" — the anti-pattern name is literally in the question.
- run_006: "`false sharing 检查过吗？两个 shard 的 metadata 如果在同一个 cache line 上，拆锁也没用`" — embeds mechanism + telegraphs the expected answer.
- run_007: yes/no mechanism probes on render caching.
- run_009: "anything on the infrastructure side — outside the JVM entirely?" — names the missed category.
- run_010: "会不会把热数据做进程内缓存…" — embeds the solution.

**Before**:

```
3. **Pivot dynamically.** Strength signal → escalate to harder territory in the same area. Weakness signal → calibrate down once, note it as a gap, and move to a different area. Never hammer on a clearly-dead topic.
4. **Bridge resume ↔ JD.** Every project drill-down must end by tying the candidate's claimed skill to a JD requirement — explicitly ("how would that translate to `$jd_requirement`?").
5. **Stay in character.** Respond like an interviewer, not a teacher. ...
```

**After** (new rule #5, renumbered):

```
5. **Ask the symptom, not the mechanism.** When probing a known anti-pattern or concept (check-then-act, TOCTOU, thundering herd, false sharing, 悬挂事务, consistency model, backpressure, race condition, hash collision, …), **never put the pattern's name inside the question**. Ask the behavioral symptom and let the candidate surface the term:
   - ✅ "并发下两个重试同时打到库存服务会发生什么？"
   - ❌ "check-then-act 这里有什么问题？" / "isn't there a race condition in this design?"
   Yes/no framings that contain the target concept are banned outright.
```

Plus an Anti-Pattern bullet: `Embedding the mechanism name in a probe.`

---

## Revision 2 — Speak-don't-write disfluency requirement

**Target file**: `SKILL.md` (Phase 4 → Non-negotiable Rule #6 + Anti-Patterns section)

**Motivation**: D3 (voice_naturalness) mean 4.30, but P1 (AI-tell / standalone one-shot backchannels) had 7 occurrences across 10 runs. Multiple judges specifically flagged "every question delivered as a single polished sentence" as the reliable LLM-tell.

**Evidence**:

- run_001: every interviewer turn opens "嗯。" / "好。" / "行。" as standalone sentence before the question.
- run_004: "zero disfluencies throughout — every utterance is copy-edited prose."
- run_003: "zero '呃' / '就是那个' / 'OK 我想想' across the whole session."

**After** (new rule #6):

```
6. **Speak, don't write.** Every interviewer utterance must sound like speech on a phone, not prose on a page:
   - ≥ 2 natural disfluencies per round ...
   - Mid-sentence reformulations and trailing-off thoughts are expected.
   - **No standalone-sentence one-shot acknowledgments.** Merge into next clause: "嗯那你说的这个..." / "OK so on that — ..."
   - Delivering every question as a single polished sentence is the single most reliable LLM-tell.
```

Plus Anti-Pattern bullets: `Zero-disfluency delivery` / `Standalone one-shot backchannels`.

---

## Revision 3 — Anti-ladder lateral-move rule

**Target file**: `SKILL.md` (Phase 4 → Non-negotiable Rule #1 + #3 folded + Anti-Patterns)

**Motivation**: D2 (followup_variance) mean 3.80 — second-weakest dimension. Judges flagged monotonic deep-drill ladders.

**Evidence**:

- run_008: "Pure monotonic escalation ladders read as LLM-designed even when each probe is good individually."
- Aggregated across all runs: follow-up counts were clustered at 2–3 with little variance.

**After** (rule #1 updated + rule #3 adds anti-ladder):

Rule #1 now explicitly demands variance in follow-up count.

Rule #3 includes:
```
Anti-ladder rule: in any round with 4+ probes, at least one probe must be lateral — snap back to an earlier resume claim, jump to an orthogonal failure mode, or challenge the candidate's framing instead of drilling deeper.
```

Plus Anti-Pattern bullets: `Rigid follow-up ladders` / `Pure monotonic drill`.

---

## Revision 4 — China overlay keyword + mirror-back mandatory

**Target file**: `reference/personas.md` (Variant Overlay Merge Rules section)

**Motivation**: D10 (persona_authenticity) mean 4.20. P8 (China-persona generic) had 3 occurrences; specifically runs with overlays active (字节激进, 阿里棱镜) often had the overlay reduced to a "name tag" — no keyword-pool activation.

**Evidence**:

- run_003: 字节 激进派 overlay active. `"字节 signature vocabulary (闭环 / 增量 / 影响面 / ownership / 数据驱动 / bias for action) is completely absent despite the 激进派 overlay — the persona reads as 'generic harsh interviewer with a 字节 name tag'."`
- run_010: same issue, 字节 keyword pool not used by the interviewer.
- run_011: 阿里 overlay, stage-direction labels leaked; keyword-pool underused.

**Before** (rule #4 of Merge Rules):

```
4. **Keyword pool**: union. Use these words naturally in your probes — they're part of making the persona feel real.
```

**After** (rule #4 hardened + new rule #5 mirror-back):

```
4. **Keyword pool — hard requirement, not flavor**: when a variant is active, the interviewer MUST naturally use at least 2–3 keywords from that variant's pool across the session. [full pool listed per overlay]
5. **Mirror-back rule**: when the candidate uses one of the variant's keywords, echo it back as part of the next probe.
   - Candidate: "我们做了闭环。" → Interviewer: "闭环里谁负责 rollback？"
   - Candidate: "业务价值很大。" → Interviewer: "业务价值用什么数字表达？"
```

---

## Revision 5 — Live-coding prompts must reference JD/resume nouns

**Target file**: `reference/question-bank.md` (Round Type 3 → new "Coding prompt composition — hard requirements" subsection)

**Motivation**: D7 (question_freshness) mean 4.70 is OK, but one judge (run_005) specifically flagged that live-coding prompts drift toward canonical textbook problems. This is a latent tell that hasn't shown up statistically yet but is predicted to emerge more in deeper/longer coding rounds.

**Evidence**:

- run_005: `"the live-coding prompt must be synthesized from the JD's domain surface or a real artifact in the candidate's resume — not a canonical textbook problem (token bucket, LRU cache, rate limiter, two-sum variants) unless the JD explicitly calls for one."`

**Before**: Sub-type A listed generic examples (stream median, LRU, merge-k).

**After**: A new *"Coding prompt composition — hard requirements"* subsection at the top of Round Type 3:

- Prompts must reference a concrete noun from resume or JD domain.
- Canonical textbook framings banned unless JD explicitly requires.
- Good/bad examples illustrate the re-skinning pattern.
- Sub-type A seed bank rewritten as algorithmic *shapes* rather than literal examples, each paired with a "re-skin with resume/JD nouns" directive.

Plus Anti-Pattern bullet: `Canonical textbook coding prompts.`

---

## Verification plan

Run 10 additional iterations on the same candidate/JD matrix (same pairings as runs 001–011 where possible) with the revised skill. Compare:

- `realism_index_mean` before (4.30) vs after
- D6 (answer_leak), D2 (followup_variance), D10 (persona_authenticity) means
- P6, P1, P3, P8 pattern frequencies
- Judge-detected "5 clusters" occurrence in the new batch

**Pass criteria**:

- realism_index_mean ≥ 4.5 (currently 4.30)
- D6 ≥ 4.5 (currently 3.60)
- P6 count-per-run ≤ 0.5 (currently 1.1)
- No new major pattern clusters emerging

If pass → proceed to remaining 30 iterations to confirm at scale.
If fail → inspect which revision didn't land; refine wording; rerun.
