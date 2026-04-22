CANDIDATE: C6 (Senior SWE, 8 YoE)
JD: J2 — Google Cloud Storage Infrastructure, L5
PERSONA: Principal Engineer (Google, no overlay)
DATE: run_w03

--- SCORES ---

Dimension 1 — Technical Depth: 4 / 5

Evidence: On the connection pool incident, candidate went five rungs without prompting — named the bug (half-open TCP detection), the mechanism (socket sitting outside pool), the layered fix (SO_KEEPALIVE + application-layer probe with exact syscall parameters: KEEPIDLE 30s, KEEPINTVL 5s, KEEPCNT 3), the ownership model (Arc/AtomicBool/Release-Acquire ordering), and then voluntarily flagged the one thing they hadn't proven ("I wouldn't stake 11 nines on it without a formal review"). The hedging itself is a signal of real production experience.

Observation: Numbers throughout are specific and internally consistent — 8,000 connections, 40ms → 12ms p99, 150 → 60 pages, 50 fires, 0 manual actions. Not estimates pulled from thin air.

Gap: Did not demonstrate depth at the Tokio scheduler source level or Go GC source level. Did not reach score 5 because no moment of "teaching the interviewer something they didn't know."

Dimension 2 — Problem Solving and Communication: 4 / 5

Evidence: Before writing code, candidate asked exactly one clarifying question ("are we talking about multiple goroutines calling Write simultaneously, or a single producer?") and then committed. Mid-code, self-identified three separate issues without prompting: timer non-reset, double-flush correctness, and out-of-order delivery. Explained the double-flush race correctly ("Goroutine A acquires the lock first, copies the buffer, sets buf to nil. Goroutine B acquires the lock, sees len(buf) == 0, returns nil").

Observation: Unprompted Kafka linger.ms and RocksDB group-commit analogies showed lateral breadth in problem framing. Communication was concise — never monologued.

Gap: Did not proactively scope durability requirements before proposing the write-coalescing design. The per-write promise-batching insight came only after being asked about the durability boundary, not when the problem was first presented.

Dimension 3 — Project Ownership and Impact: 4 / 5

Evidence: Volunteered that the CRDT framing on their resume was "a bit generous — it's more like CRDT for the low-stakes keys, strong consistency for the high-stakes ones." This kind of unprompted resume correction is strong ownership signal; most candidates defend their resume. Named specific tradeoffs and the schema-level workaround (append-only for composite keys).

Observation: All three resume projects had concrete, named metrics with plausible causality (alert redesign → page reduction, sidecar p99 improvement, CRDT scope). On-call story named a specific adversarial senior engineer and the two-week debate, not a sanitized version.

Gap: Did not describe any measurements from the CRDT config store project — no access patterns, no latency data, no region counts beyond "multi-region." The project feels understated relative to the sidecar, possibly because it's still in progress.

Dimension 4 — Language and Runtime Mastery: 4 / 5

Evidence: Correctly described the Rust Drop-can't-await constraint, explained Arc/Weak atomicity, named Ordering::Release and Ordering::Acquire correctly and in the right direction (store Release, load Acquire), and identified that Weak::upgrade returns None under concurrent refcount-zero. In Go, wrote idiomatic concurrent code with correct double-flush protection under mutex.

Observation: Async/Rust answers were confident and mechanistically correct. Go code was correct on first pass; bugs identified were real improvement opportunities, not correctness failures.

Gap: Not at the level of having read Tokio's runtime source or Go's runtime/mgc.go. Did not spontaneously discuss Tokio's waker mechanism or Go's STW phases. Would not be able to debug a novel GC-related production issue from first principles without tooling support.

Dimension 5 — System Design: 3 / 5

Evidence: The durability discussion was solid — correctly articulated that ack must follow durable confirmation from required replicas, and correctly derived the per-write promise-batching design as the necessary consequence. The CRDT config store hybrid design showed real awareness of the CAP tradeoff.

Observation: Did not proactively estimate capacity at any point. When asked to design the write coalescer, jumped straight to implementation without scoping RPS, batch sizes, memory budget, or failure modes. The durability insight emerged after a direct question about it, not unprompted.

Gap: For this JD specifically — exabyte scale, 11-nines durability, 40+ regions — L5 is expected to proactively enumerate capacity envelope, failure modes, and cost before being asked. Candidate would benefit from making capacity estimation a reflex, not a prompted behavior.

Dimension 6 — Seniority and Behavioral Signals: 4 / 5

Evidence: On-call story showed three L5 signals: made a data-driven argument ("50 fires in 90 days, zero manual actions"), navigated pushback to a genuine compromise, and then self-critiqued their own delivery ("I framed it as 'this alert is useless' rather than 'the actionability criteria isn't met.' I would say that differently now"). That last line is the strongest behavioral signal in the session.

Observation: No sanitized failures. Disagreement story named a real adversary (senior engineer), a real duration (two weeks), and a real self-critique. Candidate pushed back professionally on the interviewer's implied question about Weak::upgrade correctness without caving.

Gap: No evidence of mentoring juniors or driving cross-team technical decisions, both of which are explicit L5 expectations in this JD. One dimension of seniority — shaping the team's technical direction versus executing within it — was not surfaced in this 20-minute window.

--- OVERALL RECOMMENDATION ---

Average: (4 + 4 + 4 + 4 + 3 + 4) / 6 = 3.83
Floor: 3 in System Design

For this JD, the critical dimensions are Technical Depth and Language/Runtime Mastery (systems IC bar). Both are 4. System Design at 3 is the floor, which keeps the overall band from Strong Hire.

Recommendation: HIRE

This candidate can own a component of the write path, debug incidents with full stack depth, and has demonstrated honesty about their own gaps — which matters in a codebase with 11-nines SLOs. The system design deficit is real but closeable; it's a habits gap, not a conceptual gap.

--- WEAKNESSES ---

Weakness 1:
Area: System Design — capacity estimation and proactive failure enumeration
What was observed: Candidate jumped directly to struct implementation when given the write-coalescing problem, with no upfront scoping of RPS, memory budget, or failure modes. The durability boundary insight came only after a direct question.
Where it mattered: Round 4 (coding) and implicitly in Round 5 (CRDT store).
Why it matters for this JD: The JD explicitly lists "experience designing systems at scale (1M+ QPS or PB+ data)" and the team operates at exabyte scale. L5 on this team is expected to open a design discussion with scale assumptions and constraints before writing any design.
How to close the gap in 30 days: For every past or current project, write a one-page capacity estimation document: QPS, data size per record, total storage, read/write ratio, memory per node. Practice estimating aloud in under 10 minutes without a calculator. Use Alex Xu's System Design Interview Vol. 2, chapter on estimation, as a framework, then discard the template and internalize the reflex.

Weakness 2:
Area: Language and Runtime Mastery — Go GC and Tokio scheduler below API surface
What was observed: Candidate correctly used Ordering::Release/Acquire but could not describe the Tokio waker mechanism or Go's STW phases unprompted. When hedging on Weak::upgrade correctness, demonstrated awareness of the gap but not the ability to resolve it from first principles.
Where it mattered: Round 2 (Rust ownership probe).
Why it matters for this JD: The JD requires proficiency in Go and debugging concurrent code. The team debugs across storage, network, and compute layers — runtime-level debugging fluency is expected at L5, not just API-level correctness.
How to close the gap in 30 days: Read the Go GC guide at go.dev/doc/gc-guide in full, then run pprof on a synthetic high-allocation Go service and explain the resulting profile without looking at documentation. For Tokio: read the waker.rs and task.rs files in the Tokio source (github.com/tokio-rs/tokio, runtime/src/runtime/task/), specifically the poll-and-park cycle. Success criterion: can explain, without notes, why a Tokio task that yields to the scheduler does not burn CPU, and what happens to Go goroutines during a STW mark phase.

Weakness 3:
Area: Project Ownership — CRDT config store claim vs actual scope
What was observed: Unprompted admission that "CRDT on the resume is a bit generous — it's more like CRDT for the low-stakes keys, strong consistency for the high-stakes ones." No production metrics for this project.
Where it mattered: Round 6 (CRDT drill).
Why it matters for this JD: The JD's preferred qualifications include "strong grasp of distributed-systems fundamentals: consensus, replication, consistency models." A hybrid design that leans on single-region strong consistency for the interesting cases is a weaker signal for GCS replication work than a fully CRDT-consistent system would be.
How to close the gap in 30 days: Read Shapiro et al. "A comprehensive study of CRDTs" (2011, INRIA technical report) — specifically the lattice formalization of state-based CRDTs and the conditions under which LWW is and isn't a valid CRDT. Build a grow-only counter and an LWW register in Rust with merge semantics, write a test that demonstrates correct convergence after a simulated partition. Success criterion: can state the mathematical invariant (monotone semilattice) that makes CRDTs mergeable without notes, and can name three failure modes of LWW registers at the schema level.

--- 30-DAY STUDY PLAN ---

Week 1-2: Capacity estimation reflex (Weakness 1)
Action: Take the service mesh sidecar and CRDT config store from your resume. For each, write a one-page capacity document: peak RPS, data size per operation, total storage footprint, memory per node, cost envelope. Then do the same for two unfamiliar systems (Kafka, Spanner). Time yourself — target under 10 minutes per estimation. Supplement with Alex Xu System Design Interview Vol. 2, Chapter 1 (back-of-envelope estimation). Do not use a template after week 1; internalize the structure.
Success criterion: Given any system at any scale, you can state five key capacity numbers within 10 minutes without a calculator, with assumptions stated aloud.
Time budget: 6–8 hours total.

Week 2-3: Go and Tokio runtime internals (Weakness 2)
Action: Read go.dev/doc/gc-guide end to end. Run a synthetic Go service with 10M short-lived allocations per second, collect a pprof heap profile and a trace, and explain every notable region in the trace without documentation. For Tokio: clone the tokio repo, read src/runtime/task/mod.rs and src/runtime/task/waker.rs — trace the path from poll returning Pending to the waker being stored and eventually called. Write a paragraph explaining it as if briefing a new team member.
Success criterion: Can explain Go's tricolor mark-sweep and write barrier purpose, and Tokio's waker/park loop, without notes. Can diagnose a synthetic "goroutine leak" in a Go service using only pprof.
Time budget: 10–12 hours total.

Week 3-4: CRDT depth (Weakness 3)
Action: Read Shapiro et al. 2011 CRDT paper (the comprehensive study, not the short version). Implement a grow-only counter, an LWW register, and a 2P-set in Rust, each with a merge function and a test that verifies convergence after a simulated partition. Then write a 500-word design note explaining why your current config store's LWW register is unsafe for nested-map top-level replace, and what schema invariant would make it safe.
Success criterion: Can state the semilattice join condition without notes. Can name three CRDT types and give one production failure mode for each. Can explain the difference between op-based and state-based CRDTs and when each is preferable.
Time budget: 8–10 hours total.

--- 3 PREDICTED FOLLOW-UP QUESTIONS ---

1. Your write coalescer does not handle the case where flushFn is slow and the 5-millisecond timer fires again mid-flush. The second timerFlush call sees an empty buffer and returns nil — but the data that arrived during the in-flight flush has been appended to a new buffer and is now waiting for the next timer tick. At what point does a caller to Write observe that their data is durable? Walk me through the entire timeline.

2. For the CRDT config store: you said billing-related feature flags had to be fenced through a single-region leader. What's the blast radius if that leader's region is unavailable for 90 seconds? What does the user experience, what do region-local caches serve, and what's your recovery path when the leader comes back?

3. The connection pool in the sidecar used Arc<Mutex<VecDeque<Connection>>>. At 8,000 connections and 100,000 requests per second, what does the Mutex contention profile look like? Have you measured it? What alternative data structure would you consider if the Mutex became the bottleneck, and what invariants would you need to maintain to keep the pool correct?