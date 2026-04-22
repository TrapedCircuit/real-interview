Candidate: C4 (Lin)
Role: E5 Senior Software Engineer, Reels Web — Meta
Interviewer Persona: Tech Lead (Meta product-flavored)
Duration: ~20 min
Recommendation: No Hire

DIMENSION SCORES

1. Technical Depth — Score: 2 / 5

Evidence: Checkout double-submit bug was concrete and well-articulated ("we added idempotency key on the API call so backend would reject the duplicate"). The Stripe reconciliation story showed real debugging instinct. However, depth collapses under Round 3-tier probing. On the event loop question — explicitly said "microtasks... or actually maybe macrotasks? I'm a bit fuzzy on exactly where they land." For a role where playback stutter on the main thread is a daily reality, this is a meaningful gap. On the async play() issue, arrived at the right high-level fix (catch or defer) but could not articulate the exact browser-level sequencing of why calling pause mid-promise fails. Rung 1-2 competent; rung 3+ collapses consistently.

E5 bar delta: An E5 answer on the IntersectionObserver scheduling question would name the TaskQueue category (observer callbacks run as part of a microtask-like step after layout, before paint), explain why that matters for compositor-driven scrolling on mobile, and propose profiling with chrome://tracing or PerformanceObserver rather than generically "Chrome DevTools flame graph."

2. Problem Solving & Communication — Score: 3 / 5

Evidence: Scoped the VideoCard coding task correctly, produced working code fast, and self-identified the play()-promise problem before being asked to fix it — that was a genuine signal. The pre-fetching design showed reasonable systems intuition: sentinel element, preload attribute, size-bounded window, memory teardown. Communication is verbose and loops back, but information density is adequate. The honest attribution of the conversion lift ("sixty-forty in favor of the UX work") actually showed good calibration rather than spin.

E5 bar delta: An E5 answer on the prefetch design would have quantified: average video segment size, rough bandwidth budget on 4G, how many seconds of buffer to target for smooth 95th-percentile playback, and named the specific browser API (MediaSource Extensions or HLS with fetch interceptor) rather than "hidden video element with src."

3. Project Ownership & Impact — Score: 2 / 5

Evidence: Proactively corrected the conversion claim ("PM and design drove a lot of it too... sixty-forty in favor of UX"). Honest, but the upshot is that the headline accomplishment on the resume is partially not theirs. On direct ownership probe ("which commits were yours"), gave a reasonable split but immediately broadened ("another engineer did Stripe integration... third person did form validation"). Redux retrospective showed genuine self-reflection. However, there was no failure story with blast radius and postmortem — the closest was the double-submit bug which was caught in QA, not a production incident with real user impact.

E5 bar delta: An E5 candidate would describe a production incident they personally owned end-to-end: specific user impact (N orders affected, $X revenue at risk), their debugging sequence with named tools, the fix shipped under pressure, and a concrete process change that came out of the postmortem.

4. Language / Runtime Mastery — Score: 2 / 5

Evidence: React hooks used correctly in the coding task (useRef, cleanup in useEffect return, avoided missing-deps issues). Knew that video.play() returns a promise — that is not trivial. But the event loop question exposed a genuine gap: "microtasks... or actually maybe macrotasks? I'm a bit fuzzy." IntersectionObserver is central to any Reels-style feed; not knowing where it lands in the browser's task scheduling model is a meaningful blind spot for E5. No Relay experience at all (stated explicitly), which is the primary data layer for this team.

E5 bar delta: An E5 answer would explain that IntersectionObserver callbacks fire as part of the update-the-rendering steps in the HTML event loop processing model — after layout, before paint — which means they are cheaper than rAF for visibility tracking but can still pile up behind a long layout task. Would also know that play() rejection reasons (NotAllowedError vs AbortError) map to different browser policies (autoplay policy vs interrupted play) and need to be handled differently.

5. System Design — Score: 2 / 5

Evidence: The prefetch design had the right shape — sentinel element trigger, preload attribute, bounded window, teardown. But no quantification at any point. No estimate of video size, no target buffer depth, no mention of what the client does when network is slow (buffering spinner vs error state vs cached segment fallback). Memory failure mode was hand-wavy: "hundreds of megabytes," "browser would start GC-ing things" — video buffers are not GC'd in the V8 heap sense; they live in the renderer's media memory pool and the teardown mechanism is setting src to empty string or removing the element, which the candidate did say — but without explaining why that works. No mention of observability (what metrics to instrument on buffering ratio, stall rate, playback start time).

E5 bar delta: An E5 answer would scope QoE requirements first (target time-to-first-frame, acceptable rebuffer ratio), name the relevant web standard (Media Source Extensions for adaptive bitrate), and call out that Meta's Reels likely uses a custom video player abstracted over MSE with chunk-based segment fetching — and design the prefetch window in terms of segment count, not vague "three to five videos."

6. Seniority / Behavioral Signals — Score: 2 / 5

Evidence: The Redux story was the best moment — admitted being wrong, identified the root cause of the error (pattern-matched from a larger prior codebase), and articulated what changed. That is a real learning loop. But the broader profile is E3/E4 level: startup-scale exposure only (four years, no team larger than small startup context mentioned), no mention of cross-functional influence, mentoring, or making a call that affected more than one other engineer. The reverse question at the end ("what does success look like in first six months?") is a candidate-behavior tell rather than an interviewer-behavior tell — at E5 the candidate would typically ask about the team's current technical bets or unsolved scaling problems.

E5 bar delta: An E5 behavioral story should involve an architectural decision at team or org scope — a time they changed a technical direction for a surface with meaningful DAU, managed conflict with a PM or another TL, or drove an initiative that outlasted their direct involvement.

OVERALL RECOMMENDATION: No Hire

Average dimension score: 2.17. Technical Depth (2) and Language/Runtime Mastery (2) are critical dimensions for E5 frontend at Meta; both are below the Lean Hire floor. System Design (2) on a role explicitly requiring frontend system design ownership is also below bar. The candidate is a competent mid-level fullstack engineer with good honesty and a real learning orientation — a likely solid E4 hire on a less specialized team. The delta to Reels Web E5 bar is not a rounding error.

IDENTIFIED WEAKNESSES (Rubric Format)

Weakness 1
Area: Language/Runtime Mastery — browser event loop and task scheduling
What was observed: "I'm a bit fuzzy on exactly where they [IntersectionObserver callbacks] land in the event loop." Could not distinguish macro-task, micro-task, or rendering update step categories.
Where it mattered: Round 8, stutter-symptom probe.
Why it matters for this JD: Reels Web owns playback QoE. Understanding where observer callbacks, rAF, and rIC land in the event loop is table stakes for diagnosing jank at scroll speed on mobile devices.
How to close in 30 days: Read the WHATWG HTML Living Standard section "Processing model" for the event loop (event-loop-processing-model). Then read Jake Archibald's 2015 "Tasks, microtasks, queues and schedules" post and reproduce each timing example in a browser console. Build a small harness that logs IntersectionObserver callback timestamps relative to requestAnimationFrame timestamps on a fast scroll — verify the ordering yourself.

Weakness 2
Area: Language/Runtime Mastery — Relay and Relay-compiler fragment model
What was observed: "Relay specifically I haven't used in a production project... I'd be learning it on the job."
Where it mattered: Round 11.
Why it matters for this JD: Relay is the data layer for Reels Web. The JD lists it as a preferred qualification and it is the actual tool used on the team. Starting from zero here is a significant ramp cost.
How to close in 30 days: Work through the official Relay tutorial end-to-end with the Relay compiler running locally (relay.dev/docs/getting-started/step-by-step-guide). Then read the "Thinking in Relay" conceptual overview. Build a small Next.js app that uses Relay instead of Apollo to fetch from a public GraphQL API — target being able to explain why Relay requires fragment colocation and what the compiler is doing at build time, without notes.

Weakness 3
Area: Technical Depth — browser media APIs and adaptive playback
What was observed: Pre-fetch design described "hidden video element with src" and "preload=auto" without knowing MediaSource Extensions, HLS segment fetching, or how Meta's video stack likely works at scale.
Where it mattered: Round 9 and Round 10.
Why it matters for this JD: Reels Web is a video-first surface. E5 ownership means being able to debug playback QoE metrics (stall rate, rebuffer ratio, time-to-first-frame) and propose architectural changes to the fetch/buffer pipeline — not just set a preload attribute.
How to close in 30 days: Read the MDN MediaSource Extensions guide and build a simple MSE-based video player that manually appends mp4 segments via SourceBuffer. Then read the W3C Media Playback Quality spec to understand buffered, seekable, and the played TimeRanges — these are what production monitoring tracks. Watch the Chrome Dev Summit talk "Video on the Web" (2019) for the browser-side playback pipeline overview.

Weakness 4
Area: Project Ownership — no production incident story with real user impact
What was observed: Closest thing to a failure story was the double-submit bug, caught before production. No story of a bug that shipped, with blast radius, debugging under pressure, and postmortem action.
Where it mattered: Round 5, follow-up ladder rung 4.
Why it matters for this JD: E5 at Meta involves on-call ownership of a surface with millions of DAU. The panel evaluates whether a candidate has operated under real production pressure before.
How to close in 30 days: This is not a study-plan item — it is a lived-experience gap. The candidate should deliberately own an on-call rotation at their current company, and document their next incident response in detail (timeline, hypothesis list, diagnostic commands, fix, rollback, postmortem). That story is what the next panel will be looking for.

30-DAY STUDY PLAN

Item 1
Gap addressed: Weakness 1 (event loop / task scheduling)
Action: Read WHATWG event loop processing model spec + Jake Archibald's tasks/microtasks post. Build a timing harness logging IntersectionObserver vs rAF vs queueMicrotask relative timestamps under fast scroll.
Success criteria: Can explain, without notes, what "update the rendering" step means in the event loop, where IntersectionObserver callback fires relative to paint, and why this matters for jank.
Time budget: 6 hours over 5 days.

Item 2
Gap addressed: Weakness 2 (Relay)
Action: Complete relay.dev step-by-step tutorial with Relay compiler. Build a small app fetching from a public API (GitHub GraphQL or SpaceX GraphQL) using Relay fragments instead of Apollo. Read "Thinking in Relay."
Success criteria: Can explain fragment colocation, the Relay compiler's role, and the difference between useLazyLoadQuery and usePreloadedQuery without looking it up. Can write a fragment definition from scratch.
Time budget: 10 hours over 7 days.

Item 3
Gap addressed: Weakness 3 (browser media APIs)
Action: Build a minimal MSE-based video player from scratch (no libraries) that fetches two mp4 segments and appends them to a SourceBuffer. Instrument buffered and played TimeRanges on each append.
Success criteria: Can explain what a SourceBuffer is, what appendBuffer does, and why you must wait for the updateend event before appending the next segment. Can describe what stall rate and rebuffer ratio measure and how to compute them from HTMLVideoElement events.
Time budget: 8 hours over 7 days.

Item 4
Gap addressed: Weakness 4 (production incident ownership)
Action: Volunteer for on-call rotation at current company. After next incident (however small), write a full postmortem document: timeline, five-whys, blast radius estimate, fix, action items. Practice narrating it in under 3 minutes.
Success criteria: Can tell a specific production incident story — with exact symptoms, debugging steps, user impact estimate, and one concrete process change — in 3 minutes without generalizing to "the team."
Time budget: Ongoing. First incident writeup within 30 days.

3 PREDICTED FOLLOW-UP QUESTIONS (for next rehearsal loop)

1. "You mentioned code splitting on the checkout page. Walk me through what you actually split, how you measured the bundle size delta, and what the impact on LCP or TTI was — give me numbers."

2. "Your pre-fetch design used a sentinel element with IntersectionObserver. On a Reels feed, the user can also swipe back up. How does your window management change to handle backward navigation without re-fetching things you already loaded?"

3. "The Redux story — you shipped the wrong abstraction. When you were doing the proof-of-concept for both approaches, what was your evaluation criteria? How would you set up that evaluation differently now?"