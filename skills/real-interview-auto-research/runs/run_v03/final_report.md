Candidate: C6 (Senior Solid IC, Rust/Go/Distributed Systems)
JD: Google L5, Cloud Storage Infrastructure (J2)
Persona: Principal Engineer, Google-flavored
Run: run_v03

---

DIMENSION SCORES

1. Technical Depth — 4/5

Candidate handled 4 to 5 rungs consistently across all domains touched. Real production numbers were present and specific: "8 to 15 millisecond GC pause range at p99," "GODEBUG=gctrace=1 and runtime.ReadMemStats histogram," "30 seconds of lag in APAC during network degradation," "200 pages over a weekend." Measurement methodology was not hand-waved — when asked how the GC pauses were measured, the candidate named the specific tooling and explained why the spans were noisier. On the Go snippet, the candidate correctly identified the burst-dial issue, the backing-array memory retention, and the over-provisioning risk, then proposed singleflight with bounded expansion and independently cited database/sql as a reference implementation. The one notch below 5: the Rust async internals were claimed (tokio stability as a factor in the rewrite decision) but not stress-tested in this session, so the depth claim there remains unverified.

Evidence quote: "We had a histogram on GC pause duration that we built using runtime.ReadMemStats. The tracing spans were there but they were noisier honestly."

2. Problem Solving and Communication — 4/5

Proactively clarified a key ambiguity before designing (quorum vs. full-sync replication), which is the most important signal at L5: candidate does not design for underspecified requirements. Self-organized answers without being asked to, enumerated failure modes without prompting, and self-corrected mid-answer on the CRDT conditional-write limitation. Did not monologue. Communication was structured but not rehearsed-sounding. Small gap: on the verbal design round, candidate did not attempt a capacity estimate — no rough QPS numbers, no per-replica memory footprint, no cost envelope. The JD explicitly calls for scale intuition at 1M+ QPS. This reads as a gap in quantitative design instinct rather than knowledge.

Evidence quote: "I want to clarify one thing first — when you say synchronous to three replicas, do you mean all three need to persist to durable storage before we ack, or is this a quorum-write where we ack after two of three commit? That changes the answer significantly."

3. Project Ownership and Impact — 4/5

All three projects on the resume held up under drilling. The sidecar project: specific latency numbers, specific profiling tools, two-round allocation optimization history that motivated the language switch. The config store: named the CRDT type mapping per value type, named the conditional-write limitation, cited a specific production incident with root cause and timeline. The on-call rewrite: 200-page incident story was specific and owned — named the process failure ("nobody was ever pruning"), named the artifact they built (CLI correlation tool), named the specific count (15 correlated alert pairs collapsed). Disagreement with team over automated suppression was handled honestly, including acknowledging "I still think automated suppression was right" alongside "I acknowledged the team's risk tolerance and we shipped the conservative version." That's a 4-score ownership pattern.

Evidence quote: "The failure in our process was we'd been adding alert rules reactively — every time there was an incident and something wasn't covered, someone added a rule. Nobody was ever pruning or looking at relationships between rules."

4. Language and Runtime Mastery — 4/5

Go runtime mechanics were solid: GC pause measurement, goroutine scheduler behavior under lock contention, slice backing-array semantics, singleflight semantics, database/sql as a real-world reference. Rust ownership reasoning was demonstrated conceptually ("the compiler's going to yell at you" for hot-path allocation creep) and applied correctly to justify the rewrite decision. Per the candidate profile, Rust async internals are not at Tokio-contributor level, and that gap was not probed deeply in this session. The coding round did not reveal any confusion — candidate stated upfront that they'd need to check the Pool struct before making a claim about dialNew behavior, which is honest calibration, not a weakness.

Evidence quote: "pool.idle[:len-1]. In Go that doesn't release the backing array. If you had a spike of connections that all returned to idle and then drained, you've pinned that backing array at spike size."

5. System Design — 3/5

The verbal design round showed correct instincts: quorum clarification, fan-out parallelism, per-replica latency instrumentation, metadata atomicity risk. The metadata consistency failure mode was identified proactively and the append-only log for recovery was proposed without prompting. However, the design stayed at the architectural-sketch level throughout. No capacity estimate — not even a rough one. No cost envelope. The metadata commit protocol was proposed at the conceptual level ("treating them as one commit") but no specific protocol was described (two-phase, Paxos group commit, outbox pattern). For an 11-nines durability SLA role at exabyte scale, the gap between "make metadata write atomic with quorum" as a concept and "here is how you actually implement that without losing the blob if the metadata write fails between replica 2 confirming and the coordinator writing metadata" is a real one. Candidate did not go there without a stronger push.

Evidence quote: "You'd probably back the metadata with an append-only log that can be replayed for recovery if something fails mid-write." — correct direction but the protocol details were absent.

6. Seniority and Behavioral Signals — 4/5

The on-call rewrite story demonstrated L5-level judgment: identified a systemic process failure, built tooling to surface the problem (correlation CLI), wrote a policy fix (mandatory review step), and navigated a team disagreement by acknowledging legitimate risk tradeoffs rather than forcing a solution. The CRDT project's "made it observable rather than fixing it" decision, and the explanation of why conditional writes were a genuine limitation they had to work around, both show principled tradeoff thinking rather than capability-hiding. Candidate closed the interview by asking a precise question about replica lag feedback, which signals they were actually thinking about the domain during the interview. No canned stories. One gap: no story about mentoring or technical leadership across people (all stories were IC-level).

Evidence quote: "I still think automated suppression was right. But I acknowledged the team's risk tolerance and we shipped the conservative version. I'd revisit it if I had six months of false-suppression data."

---

SCORES SUMMARY

Technical Depth:           4
Problem Solving:           4
Project Ownership:         4
Language/Runtime Mastery:  4
System Design:             3
Seniority/Behavioral:      4

Average: 3.83
Floor score: 3 (System Design)

OVERALL RECOMMENDATION: Lean Hire

The candidate is genuinely solid and does not over-claim. Production numbers, real failure stories, and honest calibration ("I'd have to check the Pool struct to confirm") all score well against a Principal Engineer bar. The gap is in quantitative system design at the scale this JD demands. The role is on the replication layer at exabyte scale with 11-nines durability SLOs. A candidate who cannot produce even a back-of-envelope capacity estimate mid-design, and who describes a metadata commit protocol at the "treating them as one commit" level of abstraction without specifying a protocol, is one gap short of a clean Hire at L5 Google infra. The verdict is Lean Hire contingent on a stronger system design round in the next stage.

---

IDENTIFIED WEAKNESSES

- Area: System Design — metadata durability protocol
  What was observed: Candidate correctly identified the metadata inconsistency window and proposed an append-only log for recovery, but did not specify a concrete protocol. Could not articulate how you guarantee the metadata write completes atomically with the data quorum without risking loss or duplication if the coordinator crashes between the two operations.
  Where it mattered: Verbal design round, blob write path, metadata timeout probe.
  Why it matters for this JD: The JD owns the write path and replication layer at 11-nines durability. The gap between knowing "metadata must be atomic with data quorum" and knowing how to implement that atomicity (two-phase commit, write-ahead log, idempotent metadata upsert with quorum token) is the core engineering content of this team's daily work.
  How to close the gap in 30 days: Read the GFS paper (Ghemawat et al., 2003) section 3 on chunk lease management and master metadata. Read the Spanner paper (Corbett et al., 2012) section 4 on the Paxos state machine and commit protocol. Then implement a toy blob-write service in Go: frontend fans out to three replica goroutines, metadata is a separate in-process service. Force the metadata service to crash after one of three replicas has confirmed. Verify that the system either recovers to a consistent state or correctly rejects the write. Success criterion: explain exactly which process failure modes can cause silent data loss vs. client-visible error, and name the mechanism that prevents each.

- Area: System Design — quantitative scale instinct
  What was observed: Candidate gave no capacity estimate during the blob write design round. The JD asks for "experience designing systems at scale (1M+ QPS or PB+ data)" and the interview included a scale-relevant design prompt. The absence of numbers was not challenged hard but it was noted.
  Where it mattered: Verbal design round, p99 analysis section.
  Why it matters for this JD: At L5 infra at Google, design reviews require capacity estimates. An engineer who can identify failure modes but cannot quantify them is less useful in that context.
  How to close the gap in 30 days: For each of the three projects on the resume, write a one-page capacity analysis: at 10x and 100x current traffic, what is the memory, CPU, network, and storage footprint? Use "Systems Performance" by Brendan Gregg (2nd ed., chapter 2) for methodology. Practice giving a two-minute verbal estimate for any design topic without notes. Success criterion: in any design conversation, produce a rough capacity estimate within the first three minutes without being prompted.

- Area: Language/Runtime Mastery — Rust async internals
  What was observed: Candidate cited tokio as stable and used it as a motivation for the Rust sidecar rewrite, but the async internals were not probed. The candidate profile indicates "not at Tokio-contributor level." The JD lists C++ and Go as primary; Rust is a differentiator. If the candidate's async reasoning is shallow, it undermines the core claim of the sidecar project.
  Where it mattered: Not directly probed, but implicitly present in the sidecar discussion.
  Why it matters for this JD: The role will require writing and debugging high-concurrency Go code. Understanding the execution model — poll, waker, task spawning, blocking vs. async context — is required. Rust async is the candidate's claimed differentiator and should be defensible.
  How to close the gap in 30 days: Read tokio-rs/tokio source, specifically runtime/src/task/mod.rs and runtime/src/scheduler. Read the async-book (https://rust-lang.github.io/async-book) chapters 2 through 4 on the Future trait, wakers, and the executor model. Build a minimal executor from scratch — 100 to 200 lines of Rust — that can run a chain of async tasks without using tokio. Success criterion: explain without notes what poll() returns, how the waker mechanism signals readiness, and what happens to a future that panics inside poll.

---

30-DAY STUDY PLAN

Item 1 — metadata durability protocol
  Gap addressed: System Design — metadata durability
  Action: Read GFS paper section 3 and Spanner paper section 4. Build a toy Go blob-write service with a crash-injectable metadata backend and verify recovery behavior.
  Success criterion: Explain the difference between how GFS and Spanner handle metadata durability, and name the specific failure mode that a write-ahead log prevents, without notes.
  Time budget: 8 hours over 2 weekends.

Item 2 — quantitative scale instinct
  Gap addressed: System Design — capacity estimation
  Action: Re-analyze all three resume projects at 10x and 100x scale. Read "Systems Performance" chapter 2 (methodology). Do one timed verbal capacity estimate per day for 10 days on any design topic.
  Success criterion: Produce a rough capacity estimate — memory, network, storage — for any given design scenario within 3 minutes without being prompted.
  Time budget: 5 hours over 2 weeks (distributed).

Item 3 — Rust async internals
  Gap addressed: Language/Runtime Mastery — Rust async
  Action: Read tokio runtime source (task/mod.rs, scheduler files). Read async-book chapters 2 to 4. Build a minimal executor from scratch without tokio.
  Success criterion: Explain Future::poll return semantics, waker signaling, and the behavior of a panicking future, without reference material. Write the mini-executor in under 90 minutes.
  Time budget: 10 hours over 2 weekends.

---

PREDICTED FOLLOW-UP QUESTIONS FOR NEXT ROUND

1. "Your sidecar in Rust — in a production incident where tokio's thread pool is saturated and you're seeing task starvation, how would you diagnose that? Name the tools, the metrics, and what you'd look at first."

2. "For your CRDT config store — you said conditional writes are not safe across replicas. How did the services that needed compare-and-swap semantics on a config value actually solve that problem?"

3. "Walk me through how your on-call grouping logic handles a rapid re-fire — the same alert fires, resolves, and fires again within 90 seconds. Is that one incident or two in your system? What was the design decision?"