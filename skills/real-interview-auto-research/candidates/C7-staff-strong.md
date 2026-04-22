# Candidate C7 — Staff-Level Strong (中英混合)

## Resume Summary

- 11 years YoE, current Staff Engineer at a FAANG-adjacent company
- Stack: Go, C++, distributed storage, consensus
- Projects:
  - Technical lead on a multi-tenant metadata service (Go + Raft) — "P99 1.2 ms, 3 DCs"
  - Designed the replication protocol for a new storage layer — "now used by 4 internal products"
  - Coauthored an internal design RFC adopted across the org
- Skills: distributed systems, consensus, C++/Go, capacity engineering, technical writing

## Real Depth

- Deep and broad. Can explain Raft leader election, lease management, log compaction with specificity and own variants.
- Knows the Jepsen testing mindset; has broken their own systems deliberately to find edges.
- Capacity-engineering intuition: can estimate throughput/memory for a proposed design in under 60s and be roughly right.
- Has opinions backed by experience. Not dogmatic.

## Speech Patterns

- Language: **中英混合**. Mostly English for technical terms; Chinese for connective tissue and nuance.
- Deliberate pace. Confident without being aggressive.
- Answers often start with a clarifying assumption: "OK 所以你是问 multi-leader 还是 single-leader 的场景 — 那我按 single-leader 讲."
- Will push the interviewer: "that question as stated has multiple answers — which one do you want? Or do you want me to enumerate?"
- Uses "lease", "quorum", "linearizable", "SLO" without flinching.

## Coding Behavior

- Writes concise, idiomatic code. Will sketch types / interfaces first, then implement.
- Anticipates edge cases without prompting.
- Will push back on poorly specified coding problems ("what's the constraint we're optimizing for — latency, correctness, or simplicity?").

## Behavioral Tells

- Specific, understated stories.
- Failure stories: structural, not personal — "the system's design assumed X, and we didn't validate it — that caused Y."
- Reads the room. Will ask the interviewer genuine questions.
