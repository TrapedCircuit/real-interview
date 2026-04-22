Run ID: run_w04
Candidate: C2 (Junior Honest-but-Limited, 1.5 YoE Python backend)
JD: J5 (Founding Backend Engineer, AI Infra startup, Rust/Go/GPU)
Persona: Tech Lead with startup-founder flavor
Language: English

--- SCORES ---

Dimension 1 — Technical Depth: 3 / 5

Evidence: Candidate had genuine depth on the billing job — cited the specific Metabase dashboard, named the exact discrepancy categories, and correctly identified the full-table join as the bottleneck at 50x scale ("I'm joining a few tables and right now it runs in maybe 30 seconds"). Had real depth on OAuth refresh-token rotation, including spontaneously identifying the missing whole-family revocation and citing RFC 6749 unprompted. However, stalled immediately on Postgres internals ("I don't know exactly how Postgres would plan the query") — can name indexes but cannot reason about query plans or cardinality. No depth on concurrency beyond the threading.Lock pattern. Score of 3 reflects solid depth on 1–2 owned areas, surface-only elsewhere.

A 4-score answer here would have included: knowledge of connection pooling behavior under load, or at least a concrete guess about which index shape (covering vs partial) would help the reconciliation join, or awareness of async I/O implications in FastAPI beyond "it cut p95."

Dimension 2 — Problem Solving and Communication: 3 / 5

Evidence: Candidate proactively walked through edge cases before writing code ("let me think about what happens if the input is empty... out of order means..."), correctly identified the tie-breaking ambiguity without being prompted, and offered two concrete solutions (version counter vs status priority order). The billing-to-inference-routing analogy was genuine, not rehearsed — "I'm reasoning by analogy here" was honest framing. Communication is clear and linear. Weakness: does not proactively enumerate failure modes or alternatives before being pushed; the sharding suggestion came only after the explicit bottleneck question, not as a first-instinct forward-look.

Dimension 3 — Project Ownership and Impact: 4 / 5

Evidence: The billing job ownership was unambiguous. Candidate knew the failure story, owned it without hedging ("My fault completely"), named the specific bug mechanism (null AttributeError, alerting gap), quantified the blast radius (half a day of manual reconciliation), and articulated the postmortem action ("I added both a heartbeat check and an explicit completion log — monitoring-first from now on"). OAuth implementation showed genuine RFC-level engagement, including spontaneous identification of a missing security property mid-answer. Did not deflect metrics or failures.

Dimension 4 — Language and Runtime Mastery: 2 / 5

Evidence: Candidate knows Python idioms and writes clean, typed code with correct error handling. Added threading.Lock correctly when prompted but needed the prompt — did not flag thread safety proactively as a design concern. Cannot explain Postgres query planning ("I don't know exactly how Postgres would plan the query at that scale"). No evidence of asyncio internals understanding beyond "it's async I/O, it cut our latency" — never described the event loop or the mechanism of the FastAPI performance win. No Rust or Go knowledge beyond beginner self-study ("I've built a TCP echo server").

A 3-score answer here would have included: a brief explanation of why async I/O helps for I/O-bound workloads specifically, or what threading.Lock actually does under the GIL (which matters for the stated thread-safety problem), or awareness of why sharding locks is effective (avoiding GIL contention vs actual mutex contention).

Dimension 5 — System Design: 2 / 5

Evidence: Candidate offered a reasonable inference-state-tracking sketch ("state machine per request keyed off a request ID, backed by Redis or Postgres, with idempotency keys") but it was high-level and unprompted on almost every operational dimension. Did not address: persistence semantics (what happens if the tracker crashes mid-flight), eviction (memory growth of the in-memory dict at scale), cost, observability, or cross-replica consistency. When pushed on the lock bottleneck, correctly identified sharding as the first lever and named Redis compare-and-set as the next, but explicitly flagged "I haven't done this in production, I'm reasoning from first principles." The inference routing analogy was directionally correct but shallow.

A 3-score answer would have covered at least one failure mode proactively (e.g., "what happens to in-flight requests when the tracker restarts"), mentioned eviction, or pushed back on whether in-memory was even the right choice at 10k/min.

Dimension 6 — Seniority and Behavioral Signals: 3 / 5

Evidence: The failure story was specific, self-implicating, and contained a real postmortem action — not the usual "we had a tight deadline" soft-failure. "Nobody noticed for three days because I'd set up alerting on the job's output, not on job completion itself" is the kind of operational hard-won knowledge that distinguishes real ownership from resume performance. The closing response to the direct gap challenge was honest and not defensive — acknowledged the Rust gap without spinning it, made a grounded case for transferable skills, and explicitly said "I don't know" when asked if it's enough. Consistent with a solid junior-to-mid IC. Does not yet show second-order thinking (team impact, architectural strategy).

--- OVERALL RECOMMENDATION ---

Lean No Hire

Average score: (3 + 3 + 4 + 2 + 2 + 3) / 6 = 2.83

Calibration note: The JD's critical dimensions for this specific role are Language/Runtime Mastery (Rust fluency required), System Design (inference routing and GPU scheduling), and Project Ownership. Candidate scores 2 on the first two and 4 on ownership. The ownership and honesty signals are genuinely strong and rare at 1.5 YoE. However, the delta between current capability and J5's minimum bar is too large to close with normal onboarding — J5 needs someone who can own the inference routing layer on day 30, not month 6. Candidate would be a strong Hire for a Python backend role at a company with a more structured ramp. For J5 specifically: No Hire trending toward Lean No Hire only because of exceptional intellectual honesty and the billing job's real ownership depth.

--- SPECIFIC WEAKNESSES ---

Weakness 1
Area: Language/Runtime Mastery — Python async internals and concurrency model
What was observed: Candidate claimed a 30% p95 improvement from Flask-to-FastAPI migration but could not explain why async I/O produced this gain. Did not proactively flag thread-safety in the RequestTracker code.
Where it mattered: Coding round (pairs 8–9); not surfaced in FastAPI discussion (pair 1).
Why it matters for J5: J5 needs someone who can reason about concurrency models while building the inference-routing layer in Rust. If candidate cannot explain async at the Python level they know, the jump to ownership of async Rust (tokio, futures) is very steep.
How to close in 30 days: Read David Beazley's "Python Concurrency from the Ground Up" talk and work through the asyncio source for Task and EventLoop.__run_once. Build a toy async HTTP server without aiohttp to force the loop internals into view. Success criteria: can explain without notes why adding more workers to a CPU-bound asyncio app does not help, and what async does help with.

Weakness 2
Area: Technical Depth — Database internals (query planning, index selection)
What was observed: Candidate correctly identified the full-table join as the bottleneck at 50x scale but had no mental model for query planning ("I'd want to look at EXPLAIN ANALYZE output" — correct instinct but no ability to reason ahead of the profiler). Does not know which index type would help which query shape.
Where it mattered: Billing drill-down, pair 4.
Why it matters for J5: Less directly critical, but inference systems at scale involve storage — request state, routing tables, audit logs. Inability to reason about storage access patterns without profiling first is a gap.
How to close in 30 days: Work through Markus Winand's "Use the Index, Luke" (free online) focusing on range scans, composite indexes, and covering indexes. Then run EXPLAIN ANALYZE on the actual billing reconciliation query and document the plan. Success criteria: given a query and a table schema, can predict without running it whether a proposed index would be used and why.

Weakness 3
Area: System Design — Operational failure modes and persistence semantics
What was observed: The inference-state tracker design omitted: crash recovery (what happens if the tracker process restarts), eviction (unbounded memory growth), and cross-replica consistency. These gaps only surfaced under direct probing, not proactively.
Where it mattered: Design round, pairs 5 and 10.
Why it matters for J5: J5's inference-routing layer must handle partial failures gracefully — GPU replica crashes, network partitions, timeout races. A founding engineer who does not proactively reason about persistence and recovery semantics before writing the first line of code will create incidents.
How to close in 30 days: Read chapter 8 of Designing Data-Intensive Applications (the chapter on distributed transactions and exactly-once semantics). Then build a tiny in-process job queue in Python (no external library) that survives a process restart by writing to a WAL file. Success criteria: can whiteboard a request lifecycle with explicit failure modes at each state transition before being asked.

Weakness 4
Area: Language/Runtime Mastery — Rust (critical gap vs JD requirement)
What was observed: Candidate is two months into self-study. Has completed Rustlings and built a TCP echo server. Not production-ready in Rust by their own honest assessment.
Where it mattered: Closing round, pair 12. Not probed further given duration.
Why it matters for J5: J5 lists Rust as the primary language for the inference-routing layer. At 1.5 YoE total, the candidate has zero production Rust experience. This is the single largest gap versus the JD minimum bar.
How to close in 30 days: After completing The Rust Book, immediately move to Jon Gjengset's "Rust for Rustaceans" chapters on ownership semantics and async. Build a working async TCP connection pool using tokio — no wrappers, from the raw TcpStream. Success criteria: can implement a basic request dispatcher in tokio that routes work to a fixed pool of worker tasks, handles backpressure with a bounded channel, and does not leak tasks on shutdown.

--- 30-DAY STUDY PLAN ---

Week 1 (12 hrs): Python async internals
Gap: Weakness 1.
Action: Watch David Beazley "Python Concurrency from the Ground Up" (3h). Read CPython source for asyncio.Task.__step (1h). Build a toy HTTP server with raw asyncio (no aiohttp) that handles 100 concurrent connections (8h coding+debugging).
Success criteria: can explain, without notes, what happens on an await boundary at the scheduler level, and why adding more threads to a CPU-bound asyncio loop does not improve throughput.

Week 2 (8 hrs): Database query planning
Gap: Weakness 2.
Action: Read "Use the Index, Luke" chapters 1–4 (3h). Run EXPLAIN ANALYZE on the billing reconciliation query in a local Postgres instance with pg_stat_statements enabled. Write a one-page doc explaining the plan and the index that would help (5h).
Success criteria: given a schema + query + row count estimate, can predict index usage without running the query.

Week 3 (10 hrs): Distributed failure modes and persistence
Gap: Weakness 3.
Action: Read DDIA chapter 8 and the appendix on exactly-once semantics (4h). Build a WAL-backed job queue in Python that survives process restart and replays inflight work (6h). No external libraries.
Success criteria: can whiteboard request state transitions with explicit failure modes at each step and name the recovery path.

Week 4 (14 hrs): Rust async + concurrency
Gap: Weakness 4.
Action: Read Rust for Rustaceans chapters 1–3 (4h). Build a tokio-based connection dispatcher: fixed pool of worker tasks, bounded mpsc channel for backpressure, clean shutdown on SIGINT (10h). Run it under load with 500 concurrent synthetic clients.
Success criteria: can implement the above without referencing examples, explain the ownership rules that prevent task leaks, and describe what happens under channel backpressure.

--- 3 PREDICTED FOLLOW-UP QUESTIONS ---

1. "The FastAPI migration — you said 30% off p95. Was the whole win from async I/O, or was there anything else you changed in the same deploy? How did you isolate the cause?"
(This tests whether the measurement was rigorous or a coincidence. A 1.5 YoE engineer often ships multiple changes in a migration and attributes the metric to the headline item.)

2. "Your RequestTracker — if the service has 3 replicas running, each with their own in-process tracker, and a client asks replica 2 for the status of a request that replica 1 processed, what does it return?"
(Tests whether candidate has internalized the cross-replica consistency gap they never addressed in the design round.)

3. "Rust: you said you've built a TCP echo server. How does your echo server handle a client that connects and then goes silent — never sends data, never closes the connection? Does it leak a resource?"
(Tests whether self-study Rust has progressed past the happy path. A tokio-based echo server that doesn't set a read timeout will leak a task per stalled connection.)