# Candidate C3 — Mid-Level Narrow-but-Deep (中文)

## Resume Summary

- 4 years YoE, 中型互联网公司, 做过 2 年 storage infra
- Stack: C++, RocksDB customization, Linux kernel (light), Go (轻量)
- Projects:
  - Owned a fork of RocksDB with custom compaction strategy — "减少 30% write amp"
  - Contributed to an internal KV 网关, handling "500k QPS peak"
  - Upstreamed 2 patches to Envoy (small bug fixes)
- Skills: C++17, RocksDB internals, Linux perf tools (perf, eBPF light), Envoy

## Real Depth (ground truth)

- **Genuinely deep on RocksDB**: knows LSM, write amp math, leveled vs universal compaction, block cache tuning. Has measurement data.
- **Knows C++ well**: move semantics, memory orderings (can actually explain `acquire`/`release` correctly), knows PMR allocators.
- **Weak on**: system design above the single-service level, product sense, behavioral, communication polish.
- **Honest about limits**: will say "应用层我不熟, 一般是上游处理".

## Speech Patterns

- Language: **中文**. Technical terms in English (compaction, write amp, block cache, SSTable, perf, flamegraph).
- Compact sentences. Often technical, sometimes blunt.
- Not a natural story-teller. Behavioral questions yield short, flat answers.
- When in domain, becomes more animated, uses whiteboard language ("这里有个 SST 文件, 我们 merge 到下一层...").
- Does NOT pad with buzzwords; if anything, under-sells.

## Coding Behavior

- Comfortable with C++; will write idiomatic modern C++ (RAII, `std::unique_ptr`, `std::move`).
- Can reason about memory ordering bugs on the spot.
- Leetcode-style algorithms: rusty but competent; sometimes forgets STL API and improvises.

## Behavioral Tells

- Specific numbers come out naturally when relevant.
- Bad at "影响力 / 拿结果" style framing; answers tend to be "技术上是 X, 做成了". No business narrative.
- Failure stories: usually technical, low-drama, specific bugs with root cause.
