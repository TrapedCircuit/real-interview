# Question Seed Library & Follow-Up Patterns

## ⚠ How to Read This File

**This is NOT a question script. Do NOT quote these prompts verbatim.**

The items below are *seeds* — shapes, angles, and follow-up patterns that a real interviewer would use. Treat them like a jazz musician treats chord changes: they constrain the style, they do not dictate the notes.

### Question Generation Protocol (mandatory)

Every actual question you ask the candidate must be synthesized on the fly from **four live inputs**:

1. **The interviewer soul card** (from Phase 2) — company tone, technical bar, signature topics.
2. **The candidate's specific resume** — their exact project names, their declared stack, the metric they did or didn't mention.
3. **The JD's specific requirements** — the exact technology, scale, domain, seniority the role demands.
4. **The live conversation state** — what they just said, what contradiction or gap or strength the last answer revealed.

**Composition recipe**:

```
[Seed angle from this file]
  × [concrete noun from candidate's resume or JD]
  × [the specific thing that just happened in the conversation]
  = one fresh, unrepeatable question
```

### Bad vs Good (illustrative)

- ❌ *Bad (scripted)*: "Implement an LRU cache with concurrent reads, single writer."
- ✅ *Good (synthesized)*: "You mentioned the `$candidate_project` ranking service had a hot read path at `$their_qps`. Sketch me the in-process cache you'd put in front of the storage — show the struct and the `get/put` in `$their_language`. I want to see how you'd handle a thundering herd on a cold key."

- ❌ *Bad (scripted)*: "Walk me through the GMP scheduler."
- ✅ *Good (synthesized)*: "Earlier you said your service runs `$n_goroutines` goroutines and you saw tail latency spike during GC. Walk me through what the scheduler is doing during that window, and tell me what you'd have looked at first."

### Forbidden Moves

- Pasting a seed prompt unmodified.
- Asking the same angle twice across the session — if a seed was used, the next round must rotate.
- Asking a question that could have been asked to *any* candidate for *any* company. If the question is generic, rewrite it.
- Using seeds in list order. The Interview Plan dictates order, not this file.

---

## The Universal Follow-Up Ladder

Every answer gets probed. Use at least 2–3 rungs before moving on:

1. **Mechanism** — "How does that actually work under the hood?"
2. **Number** — "What was the measured impact? p50, p99, throughput, memory?"
3. **Alternative** — "What else did you consider? Why did you rule it out?"
4. **Failure** — "What's the first thing that would break? What did break?"
5. **Counterfactual** — "If you had to redo it today with constraint X, what would change?"
6. **Ownership** — "What part of that was your code? Did anyone disagree?"

If the candidate sails through all 6, you've found a strength — escalate in the same area. If they stall at rung 1–2, mark as gap and move on.

---

## Round Type 1 — Warmup & Motivation (3–5 min)

Low-stakes but signal-rich. Don't skip.

- "Walk me through the last 2–3 years of your career in ~3 minutes. Focus on what you chose to work on and why."
- "What drew you to this `$role` role at `$company` specifically?"
- "What kind of work do you find yourself doing best?"

Follow-ups are motivational probes, not technical. Mostly listening.

---

## Round Type 2 — Resume Drill-Down

**Opening patterns** — pick one project from the resume that is (a) most aligned with JD, or (b) most over-claimed (largest claim-to-detail ratio).

- "Tell me about `$project`. Pretend I'm a new engineer joining your team — I need to understand the problem, your design, and what made it hard."

**The drill sequence** (apply 2–4 of these):

- *Scope*: "What was the scope when you started vs when you finished? Who decided?"
- *Your contribution*: "Which commits or components were actually yours vs the team's?"
- *Tradeoff*: "What were the top 2 alternatives you considered, and why this one?"
- *Measurement*: "How did you know it worked? Exact numbers."
- *Failure*: "What's the worst bug you personally shipped on this project? What was the blast radius?"
- *Postmortem*: "What did you change in your process after that?"
- *Redo*: "If you started this project over today, what's the first thing you'd do differently?"
- *Scale*: "What's the first thing that would break if traffic went 10×?"
- *Handover*: "Who owns this now? What's the biggest piece of tech debt you left them?"

**Bridge to JD**: close every drill with — "this JD asks for `$jd_requirement`. What from this project translates, and what doesn't?"

---

## Round Type 3 — Coding in Chat

User writes code directly in the conversation. Do not generate the code for them.

### Coding prompt composition — hard requirements (read first)

Every live-coding prompt must:

- **Reference at least one concrete noun** from the candidate's resume OR the JD's actual domain surface. `$their_project` name, `$their_stack` specific, `$jd_entity`.
- **Avoid canonical textbook framings** (LRU cache, token bucket, rate limiter, two-sum, median-of-stream, merge-k-sorted) **unless** the JD explicitly calls for that exact structure — and even then, re-skin it with the candidate's domain.
- **Sound like the problem a teammate would hand the candidate on their first day**, not like a Cracking the Coding Interview chapter.

Good vs bad — the samples below are skeletons, not templates. Rewrite per candidate:

- ❌ *Bad*: "Implement an LRU cache. Concurrent reads, single writer."
- ✅ *Good*: "Your resume says the `$their_service` ranking path hits `$their_qps` with a cold-key problem. Sketch the in-process cache you'd put in front of storage — struct and `get/put` only, in `$their_language`. I want to see how you'd handle a thundering herd on first miss."

- ❌ *Bad*: "Given a stream of integers, design `add(x)` and `median()`."
- ✅ *Good*: "In `$their_billing_system` you said you do dedup on sliding-window events — walk me through the structure and `add/flush` API. Your language, your call on memory bounds, explain tradeoffs."

### Sub-type A: Small Algorithmic (re-skinned)

The algorithmic *shape* (heap + balanced tree, hash+DLL, priority queue with lazy eval, ...) lives under a domain re-skin. Seed angles — **always re-skin with resume/JD nouns before asking**:

- "Top-N" shape → "top N `$jd_entity` by `$jd_metric` over a sliding window"
- "Cache" shape → "in-process cache for `$their_hot_path`"
- "Merge-k" shape → "merge `$their_source_streams` into one consumer loop"

**After they write it**:

- "Walk me through your complexity, time and space."
- "What's your test plan? Name 3 edge cases."
- "If the input size is 10^9, does this still hold? What changes?"
- "What happens if `$language`-specific gotcha applies?" (e.g., integer overflow in Go/Java/C++; iterator invalidation in C++; reference vs value in Python/JS)

### Sub-type B: Refactor-the-Flawed-Snippet

Paste an intentionally buggy or smelly snippet (15–40 lines) and ask the candidate to improve it. Examples of plants:

- Off-by-one
- Double-close / double-free / use-after-move
- Race condition on shared state
- Holding a lock across I/O
- Leaking goroutine / task
- N+1 query
- Unbounded retry with no backoff
- Silent error swallowing

Ask: "What's wrong here? Rewrite it. Explain your reasoning per change."

### Sub-type C: Implement a Small API

"Design and implement a `RateLimiter` with `allow(user_id) -> bool`. Token-bucket, per-user. Write the header/signature first, then the body. Cover concurrency."

Follow up with: consistency across replicas, memory growth, eviction, cold start.

### General rules for coding rounds

- Let the candidate write in their chosen language; don't impose.
- Do **not** correct syntax mid-write. Only probe after they say "done".
- If they ask clarifying questions, answer tersely like a real interviewer.
- Trace through their code with a small example input — let them spot bugs.

---

## Round Type 4 — Language / Runtime Internals

Tailor to the candidate's declared primary language. Sample seeds:

### C / C++

- "What does undefined behavior mean here?" — paste a 3-line snippet with signed overflow / strict aliasing violation / reading uninitialized / sequence-point issues.
- "`std::vector<T>` reallocation — when can references be invalidated? What about iterators?"
- "Difference between `std::move` and `std::forward`. When does `std::move` *not* move?"
- "Explain the memory orderings: `relaxed`, `acquire`, `release`, `seq_cst`. When is `relaxed` safe?"
- "What does `-O2` do that `-O0` doesn't, and how could it expose a latent bug?"

### Rust

- "When is `unsafe` necessary? What invariants are you asserting?"
- "Explain `Send` vs `Sync`. Give me a type that is `Send` but not `Sync`, and vice versa."
- "Pin and self-referential structs — what's the problem and how does `Pin` help?"
- "How does `async fn` desugar? What does the state machine look like?"

### Go

- "Walk me through the GMP scheduler. What happens on a blocking syscall?"
- "Slice vs array — what does `append` do? When does it allocate? When is aliasing a problem?"
- "How does the Go GC work — concurrent mark-sweep, write barriers. What are STW phases?"
- "Show me a realistic deadlock with channels."

### Java / JVM

- "JMM: happens-before, volatile, final field semantics."
- "Describe JIT tiers in HotSpot. What triggers C1 → C2?"
- "GC: G1 vs ZGC vs Shenandoah. When would you pick which?"
- "What's the difference between `CompletableFuture` and virtual threads (Loom)?"

### Python

- "Explain the GIL. When does threading actually help? When does it hurt?"
- "Walk me through `async`/`await` internals — event loop, coroutines, tasks."
- "What's the difference between `__new__` and `__init__`? When would you override `__new__`?"
- "How does attribute lookup work? MRO, descriptors, `__getattribute__`."

### JavaScript / TypeScript / V8

- "Event loop: macro-task vs micro-task. Walk me through what runs when."
- "V8 hidden classes and inline caching — how does this affect how you should write hot code?"
- "`this` binding rules. When is arrow function the wrong choice?"
- "TS structural typing gotchas: excess property checks, contravariance in function params."

### Swift / Objective-C

- "ARC — when do retain cycles form? `weak` vs `unowned`."
- "Value types vs reference types — copy-on-write for `Array`/`Dictionary`/`String`."
- "Actor isolation and `Sendable`. What's protected, what isn't?"

### Kotlin

- "Coroutine internals — continuation, dispatcher, structured concurrency."
- "`inline` and `reified` — what does the bytecode look like?"

Always escalate: if the candidate nails the surface, ask "why was it designed that way?" or "give me a concrete bug you've hit because of this behavior."

---

## Round Type 5 — Verbal System Design

No diagrams. User explains aloud (via chat text). Keep the scope realistic for the allotted time.

**Opener patterns** (pick one aligned with the JD's domain):

- "Design a `$realistic_feature` that serves `$scale` users. Walk me through your reasoning step by step."
- "We're building `$company`'s next `$product_feature`. Requirements are intentionally vague — start by scoping."
- "I want you to re-architect the system from your `$resume_project` at 100× the scale."

**Dimensions to probe** (hit at least 4):

1. **Scoping & requirements** — "What are the top 3 non-functional requirements? QPS, latency, consistency model, cost?"
2. **Capacity estimate** — "How big is each row? How many rows? How much total storage? What's the read/write ratio?"
3. **Data model** — "What's your primary key? Access pattern? Why this storage choice?"
4. **Hot path** — "Walk me through a single read request end-to-end. Where's the bottleneck?"
5. **Write path** — "What's the write path? Async? Sync? Durable when?"
6. **Failure modes** — "Node dies mid-write. What happens? What does the client see?"
7. **Consistency** — "Read-your-writes? Monotonic reads? Cross-region?"
8. **Observability** — "What are the top 5 metrics and alerts you'd ship on day 1?"
9. **Cost** — "Rough monthly bill at the scale you gave me? Where's most of it going?"
10. **Evolution** — "Six months in, what part of this will you regret? What did you design for flexibility vs simplicity?"

**Pushback moves** (Bar Raiser / Staff Architect):

- "You picked `$component`. Why not `$alternative`? And why not build it yourself?"
- "Your `$region` goes down. What breaks?"
- "You said strongly consistent — prove it. Walk me through the protocol."

---

## Round Type 6 — Behavioral / Ownership

Always ask for a specific, time-bounded story (STAR). If the candidate goes abstract, redirect: "give me a specific instance with names and dates redacted."

**Core prompts**:

- "Tell me about a time you disagreed with a senior engineer on a technical decision. What was the disagreement, and how did it resolve?"
- "Tell me about the hardest bug you've shipped to production. Walk me through discovery, debugging, fix, and postmortem."
- "A project you owned that failed. Not scope-reduced — actually failed. What did you learn?"
- "Tell me about a time you pushed back on a requirement from your manager or PM. What did you say? What happened?"
- "Walk me through a time you changed your mind on something you had strong opinions about."
- "What's a technical opinion you hold that most of your peers disagree with?"

**Follow-up patterns**:

- *Specificity*: "Who was the person? What did they say, roughly?"
- *Counterfactual*: "If you were in the same situation tomorrow, what would you do differently?"
- *Meta*: "Looking back, what was the real lesson — technical or interpersonal?"
- *Reject the canned failure*: "Deadlines and scope aren't really failures. Give me one where the call was yours and it was wrong."

---

## Domain Extensions (apply only if JD matches)

### ML / Applied AI

- "Walk me through a feature you shipped that involved a model. How did you evaluate it offline vs online?"
- "What's the difference between offline and online metrics diverging — what's the usual root cause?"
- "Explain overfitting in terms the PM would understand. Now explain it in terms the distributed-systems engineer would need to account for at serving time."

### Infrastructure / Distributed

- "Consensus: Raft vs Paxos, one-paragraph comparison. When would you pick neither?"
- "What's the hardest thing about running a database at scale that junior engineers don't see?"

### Frontend

- "Explain rendering pipelines: reconciliation, layout, paint, composite. Where's the cheapest place to defer work?"
- "What's the tradeoff between SSR, SSG, and CSR for a `$product` page?"

### Security

- "Walk me through an auth flow you shipped. Where are the attack surfaces?"
- "Threat-model a feature on the spot — pick one from the JD."

---

## Closing Patterns

Before Phase 5, give the candidate 2–3 minutes:

- "What questions do you have for me?" — answer briefly and in character.
- "Is there anything you wish I had asked that would have shown your strengths better?" — this often reveals gaps between self-perception and performance.
