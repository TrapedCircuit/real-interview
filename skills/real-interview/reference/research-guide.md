# Phase 2 — Research Guide

Goal: convert the candidate's JD + resume into a concrete **interviewer soul card** grounded in real data about the target company and role. Skipping this step defaults the persona to a generic stereotype — the whole point of this skill is to avoid that.

Use `WebSearch` and `WebFetch`. Aim for breadth first (quick skims of ~5 sources), then depth on the 1–2 most signal-rich.

---

## Search Queries to Run

Replace `$company`, `$role`, `$team` from the parsed JD. Run in parallel where possible.

**Culture & bar signals**:

- `$company $role interview experience`
- `$company $role interview questions Glassdoor`
- `$company onsite interview 一亩三分地`
- `$company 面经 小红书`
- `$company levels.fyi interview`
- `$company hiring bar`

**Technical stack truth-check**:

- `$company engineering blog`
- `$company $team tech stack`
- `$company github` (look at pinned repos, language distribution)
- `$company talks $current_year site:youtube.com` (recent conference talks reveal real priorities)
- `$company post-mortem OR incident OR outage`

**Recent focus / hiring signals**:

- `$company $role job description $current_year` (multiple postings reveal pattern)
- `$company layoffs OR hiring $current_year` (context for bar)
- `$company $team recent launches $current_year`

**Role-specific bank of known questions** (only if candidate explicitly consents to seeing known questions — otherwise treat these as *inspiration* for style, not as literal prompts):

- `$company coding interview questions`
- `$company system design interview $role`
- `$company behavioral leadership principles` (if applicable)

---

## Source Priority

| Tier | Source | Use for |
|---|---|---|
| A | Company eng blog, talks, open-source repos, official careers page | Ground truth on stack, priorities, engineering taste |
| A | Recent post-mortems / incident reports | Signals what the team cares about (reliability? correctness? perf?) |
| B | levels.fyi, Blind, Reddit r/cscareerquestions | Interview process, bar, tone |
| B | Glassdoor, 一亩三分地 (1point3acres), 小红书 (xiaohongshu) | Specific recent question patterns, onsite format |
| B | LinkedIn posts from current employees | Tech priorities, team vibes |
| C | Third-party explainers, prep-course marketing | Use sparingly; often stale |

**Minimum bar before composing soul**: 3 distinct sources, at least 1 from tier A.

Always cite sources in the Interview Plan (URL + one-line takeaway per source) so the candidate can verify the soul is grounded.

---

## Extraction Schema

After skimming, fill out this structure internally — do NOT show it verbatim to the user, but use it to pick and tune personas:

```yaml
company: $company
role: $role
seniority_signal: [IC3 | IC4 | IC5 | Staff | ...]
culture_tone: [Supportive | Neutral | Tough | Adversarial]
technical_bar: [Low | Medium | High | Exceptional]
common_areas:
  coding: XX%
  system_design: XX%
  behavioral: XX%
  language_internals: XX%
  domain_specific: XX%
signature_topics:       # 3–5 things this company is known to drill
  - ...
red_flags_they_probe_for:   # 2–4 dealbreakers they actively hunt
  - ...
recent_eng_focus:       # from eng blog / talks in the last 12 months
  - ...
stack_truth_vs_jd:      # discrepancies between JD stack and what blog shows
  - ...
citations:              # 3+ URLs with one-line takeaways
  - url: ...
    note: ...
```

---

## JD ↔ Resume Cross-Analysis

After the soul card, do a second pass to pre-compute interview angles:

1. **Overlaps** — skills on both resume and JD → drill-down territory (*the candidate should own these cold*).
2. **Gaps** — skills on JD but missing from resume → probe for transferable experience and learning agility.
3. **Over-claims** — skills on resume heavily emphasized but not obviously backed by the project descriptions → target for artifact-demand questions.
4. **Discrepancies with real company stack** — JD says X, eng blog says Y → great "what do you actually think they use here and why?" question.

Turn each bullet above into a candidate question seed for the Interview Plan.

---

## Guardrails

- **Do not surface specific leaked questions from 面经 as literal prompts.** Use them for *style and topic calibration only* — the goal is realism, not memorization rehearsal.
- **If the company/role is obscure** and no tier-A source exists, be explicit with the user: "I couldn't find ground-truth sources for `$company`. I'll use a generic `$role`-at-`$size`-company persona — let me know if you have internal info to share." Then proceed with a clearly-labeled generic persona.
- **Respect locale.** If the JD is in Chinese and the company is Chinese-market (字节/阿里/腾讯/拼多多/...), weight 一亩三分地 / 小红书 / 牛客 higher and adjust default tone (these companies often skew Tough).
- **Timestamp your sources.** Interview culture at a given company can shift quarter to quarter; prefer sources within the last 12 months.
