# real-interview

A set of **open agent skills** for running deep, realistic mock interviews with an AI. Built for **Cursor**, **Claude Code**, **Codex**, **OpenCode**, and 40+ other agents via the [`skills`](https://github.com/vercel-labs/skills) ecosystem.

The goal is simple: force the candidate to actually internalize their own resume and the target JD — not just rehearse canned answers. The interviewer is grounded in real web research on the target company, stays in character, and demands specific numbers / code / commits / failure stories instead of tolerating hand-waving.

## Install

One command — via the open agent skills CLI:

```bash
# Install all skills into the current project
npx skills add TrapedCircuit/real-interview

# Install only one skill
npx skills add TrapedCircuit/real-interview --skill real-interview
npx skills add TrapedCircuit/real-interview --skill rehearse-weakness

# Install globally (available in any project/chat)
npx skills add TrapedCircuit/real-interview --global
```

The CLI picks your agent (Claude Code / Cursor / Codex / …) automatically or you can target one with `-a claude-code` etc.

## What's in the box

| Skill | What it does |
|---|---|
| [`real-interview`](skills/real-interview/) | Runs a full, adaptive 1-on-1 mock interview from your resume + a target JD. Researches the company, lets you pick an interviewer persona (5 archetypes × 7 China-market overlays), runs 3–8 rounds of deep questioning, ends with a rubric-scored debrief and a 30-day study plan. |
| [`rehearse-weakness`](skills/rehearse-weakness/) | A tight 15–30 minute focused drill on a single gap from a prior debrief. Decomposes the gap into 3–5 micro-goals, runs probe → brief corrective feedback → re-verify from a new angle loops, ends with an updated dimension score and a "ready / keep practicing / study first" verdict. |

> The repo also contains `skills/real-interview-auto-research/` which is a **developer-only** self-evaluation harness for the skill itself. It's marked `internal: true` and won't install unless you set `INSTALL_INTERNAL_SKILLS=1`. You don't need it to use the skills — it's the machinery that iterated the skill to make it feel less performative.

## Why it's not "just ask ChatGPT to interview me"

- **Grounded persona.** The interviewer "soul" is assembled from real web research on the target company and role (eng blog, levels.fyi, Glassdoor, 一亩三分地, 小红书, …), not vibes. At least 3 sources consulted before Phase 3.
- **7 China-market overlays.** 字节激进派 / 阿里棱镜派 / 腾讯稳健派 / 拼多多高压派 / 华为硬核派 / 美团业务派 / 蚂蚁严谨派 — each with its own tone, question weighting, signature moves, keyword pool, and mirror-back behavior. Overlay on top of any of the 5 archetypes (Principal Engineer / Staff Architect / Tech Lead / Hiring Manager / Bar Raiser).
- **Adaptive, not scripted.** Every answer is probed 1–3 times. Strength → escalate; weakness → calibrate and mark as gap. The question bank is a *seed library* — probes are synthesized live from your resume nouns + JD requirements + what you just said. Never pasted verbatim.
- **Forces the concrete token.** Claims must come with a number, a bug, a specific commit, a config line, or code written right there in chat.
- **Covers real dimensions.** Resume drill-down, in-chat coding, language/runtime internals (UB, GC, GIL, JMM, ARC, GMP, scheduler, …), verbal system design, behavioral ownership.
- **Rubric-scored debrief.** 6 dimensions × 0–5 with transcript evidence, plus a 30-day study plan mapped 1:1 to identified gaps.
- **Speaks like a phone screen, not like prose.** Dedicated rules prevent LLM tells: no "Great question!", no markdown bullets, no mechanical "hm" on every turn, no anti-pattern names embedded in probes ("check-then-act 问题" is banned — ask the *symptom*).

All those rules are in [`skills/real-interview/SKILL.md`](skills/real-interview/SKILL.md) and [`skills/real-interview/reference/personas.md`](skills/real-interview/reference/personas.md).

## Usage

### Full mock interview

In any Cursor chat (or compatible agent):

> Mock-interview me for this `$company` `$role` using my resume — `path/to/resume.pdf` — and this JD: `path/to/jd.md`

or in Chinese:

> 用这份简历和 JD 给我模拟一次 `$公司` 的真实面试

The skill will:

1. Parse resume + JD
2. Research the company (cites 3+ sources)
3. Offer persona options — archetypes + China overlays where applicable — you pick
4. Show an interview plan for confirmation
5. Run the interview (you can type `skip`, `hint`, `pause`, `end interview`)
6. Produce a scored debrief + 30-day study plan

### Focused rehearsal on a single gap

After a mock produces a debrief, drill the weakest one:

> rehearse weakness 2 from `path/to/debrief.md`

or in Chinese:

> 复盘 `path/to/debrief.md` 里的短板 2

or free-form (no prior debrief needed):

> drill me on Go GC behavior under memory pressure — 20 minutes

The rehearsal runs 3–5 micro-goals, each a probe → answer → 1–2 line correction → re-verify cycle. Ends with an updated score and next-target recommendation.

## Repo layout

```
real-interview/
├── README.md
├── LICENSE
└── skills/
    ├── real-interview/                  # main mock-interview skill
    │   ├── SKILL.md
    │   ├── reference/
    │   │   ├── personas.md              # 5 archetypes + 7 China overlays
    │   │   ├── research-guide.md        # Phase 2 web research procedure
    │   │   ├── question-bank.md         # seed library + follow-up patterns
    │   │   └── rubric.md                # 6-dimension 0–5 scoring rubric
    │   └── templates/
    │       ├── interview-plan.md
    │       └── final-report.md
    ├── rehearse-weakness/               # focused gap drill
    │   ├── SKILL.md
    │   ├── drill-loop.md
    │   ├── reference/                   # mirrored from real-interview
    │   └── templates/
    │       └── session-log.md
    └── real-interview-auto-research/    # internal dev harness (50-run self-eval loop)
        ├── SKILL.md
        ├── protocol.md
        ├── candidates/                  # 8 simulated candidate personas
        ├── jds/                         # 6 simulated JDs
        ├── judge/                       # realism rubric + judge prompt
        ├── orchestrator/                # simulator prompt + JSON schemas
        ├── runs/                        # per-run artifacts
        └── analyses/                    # aggregated findings + changelog
```

## Design principles

- **No sugar-coating.** The point is to surface gaps, not validate effort.
- **No lecturing mid-interview.** `real-interview` stays in character until Phase 5; `rehearse-weakness` breaks character only for ≤ 3-line corrections between probes.
- **No diagrams.** System design is verbal, to mirror phone-screen reality.
- **No literal 面经 regurgitation.** Research informs *style and topic*, not scripted prompts.
- **Evidence or no score.** Every rubric score must cite a transcript quote.
- **Speak, don't write.** Interviewer utterances must read like speech — disfluency, variety, callbacks — not like AI-written prose.

## How the skills were built

Every rule in these skills was either codified by hand or discovered by the `real-interview-auto-research` harness: 14+ simulated interviews were scored by an Opus-backed realism judge along 10 dimensions and 8 performative-pattern axes; the aggregated findings produced concrete diffs that were applied and re-verified. The full audit trail (runs, judgments, changelog) lives under [`skills/real-interview-auto-research/`](skills/real-interview-auto-research/). See [`analyses/pilot10-20260422/changelog.md`](skills/real-interview-auto-research/analyses/pilot10-20260422/changelog.md) for the most recent revision cycle and its evidence base.

## Contributing

Found a persona that feels inauthentic, a question seed that's too canned, or an LLM tell the rubric missed? PRs welcome. The easiest feedback is a transcript where the interviewer felt fake — paste it in an issue with a one-line why.

## License

[MIT](LICENSE).
