# Interview Debrief — C3 → 华为 2012 实验室 / 操作系统内核高级工程师 (J6)

## 执行摘要

- **总体推荐**: Lean Hire
- **Level 校准 vs JD**: 低于目标 Level（JD 要求 17/18 级，5+ 年内核经验；候选人 4 年 YoE，内核经验接近零）
- **一句话评语**: C++ 底层和存储内核路径有真实深度，诚实暴露了内核开发的空白，技术基础扎实但需要 6–12 个月的内核领域补缺才能胜任正向设计职责。
- **面试前最高优先级改进项**: 必须有可展示的 Linux 内核开发实物——至少一个 loadable kernel module 或一个 upstream patch，否则任何后续轮次都会卡在同一个问题上。

---

## 评分卡

| # | 维度 | 得分 (0–5) | JD 关键维度 | 证据（引用 + 观察） |
|---|---|---|---|---|
| 1 | 技术深度 | 4 / 5 | 是 | "x86 是 TSO 模型，store 天然有 release 语义，acquire/release 编译出来基本是空操作，ARM 要用 stlr 和 ldapr" — 在无提示情况下给出了正确的 ISA 级解释；RocksDB 的 30% write amp reduction 有方法论支撑（12 小时 trace replay，metrics 明确）。观察：碰到内核 smp_store_release 时如实说"没在内核里调试过"，没有过度声称。 |
| 2 | 问题解决与沟通 | 3 / 5 | 中 | 回答结构清晰、无废话，在域内能自发给出备选方案（"扫 index block 不读 data block"）。观察：沟通风格过于 technical-flat，缺乏叙事层次，回答 perf c2c 问题时的"有点靠猜"是诚实但也暴露了方法论不系统。 |
| 3 | 项目 Ownership 与 Impact | 4 / 5 | 是 | 能说清 key overlap score function 的具体机制，主动承认"没有系统地控变量"（block cache size 对照缺失）。观察：显然是代码真实 owner，而非 PR 描述转述；对测量方法论的局限性有 self-critique，这是真实 ownership 的信号。 |
| 4 | 语言/运行时掌握 | 3 / 5 | 是（JD 要求 C + 汇编 + 内核机制） | std::atomic memory ordering 正确，TSO 原理能讲，alignas(64) false sharing fix 方向正确但执行靠猜而非 c2c 精准定位。内核 smp_store_release/smp_load_acquire 语义来自文档阅读而非实际调试，差一个运行时档次。JD 要求精通 C 和汇编，候选人主栈是 C++17，C 和汇编未经探测。 |
| 5 | 系统设计 | N/A | 低（内核 IC 角色 design 指内核子系统设计，非分布式架构） | 本次 20 分钟 session 未探测。KV 网关 500k QPS 的设计背景有，但未深入追问。 |
| 6 | 资深度 / 行为信号 | 2 / 5 | 中 | 动机阐述真实但扁平，缺乏叙事弧度；无冲突故事、无跨团队 ownership 故事。观察："想往更底层走，知道目前还有距离" — 自知力好，但 Level 17/18 期望看到更主动的技术判断力和影响力叙事，这里近乎缺失。 |

**平均分（排除 N/A）**: (4+3+4+3+2)/5 = **3.2** · **关键维度 floor**: 技术深度 4 / 语言运行时 3

---

## 优势（附证据）

- **C++ 内存模型理解扎实** — Round 3，约第 12 分钟："x86 是 TSO 模型，load 天然有 acquire 语义……ARM 不一样，要用 stlr 和 ldapr"。无提示给出 ISA 级解释，且没有混淆 compiler barrier 和 CPU fence 的概念。对于 JD 要求掌握内存屏障这一点，理论基础已到位，缺的是内核 API 的实操层。
- **度量数据有方法论支撑** — Round 2，约第 5 分钟："12 小时 trace replay，稳定段平均值，其他配置不变"。能自发说出 baseline 设计，说明有数据意识；主动承认 block cache size 对照缺失，这是 intellectual honesty 的信号，华为面试中比过度声称更受认可。
- **诚实暴露限制边界** — 全程未发现虚报经验。"内核代码翻过，但没调试过"、"eBPF 写过 50 行以内的简单 kprobe"——所有 claim 都被控制在可核实范围内。在 技术 due diligence 为主的 硬核派 风格面试中，这个特质能大幅降低入职后预期差风险。

---

## 不足（规格格式）

### 不足 1

- **维度**: 语言/运行时掌握 — 内核 barrier API 实操层缺失
- **观察到的情况**: 候选人能正确描述 smp_store_release 的语义（来自文档），但明确说"没在内核里直接写过这些，说不好碰到边界情况会不会有认知偏差"。perf c2c 输出读取能力停在 HITM 比率识别，未能精准定位 false sharing 来源。
- **发生位置**: Round 3，smp_store_release 追问，以及 perf c2c follow-up
- **JD 相关性**: JD 要求"深度掌握操作系统核心同步原语"并"熟练使用 perf/ftrace/eBPF 进行内核级调试"，这是 17/18 级的基线要求，候选人目前未达到。
- **4 分答案应该说**: "smp_store_release 在 ARM 上展开成 stlr，在 x86 上展开成 WRITE_ONCE + 编译器屏障（不加 mfence），这和用户态 std::atomic::store(release) 在语义上等价但实现路径不同，因为内核禁用了 C11 atomic 以保留对屏障位置的精确控制。我在 arch/arm64/include/asm/barrier.h 里确认过这条路径。"

### 不足 2

- **维度**: 技术深度 — 内核子系统零动手经验
- **观察到的情况**: 候选人没有写过 loadable kernel module，没有 upstream patch，内核代码阅读停在路径追踪层面（page fault path、pick_next_task），没有 modify-and-test 经验。
- **发生位置**: Round 3 最后追问，"有没有写过 loadable kernel module 或 upstream patch？"
- **JD 相关性**: JD 的核心职责是"主导内核模块研发"和"参与 patchset 评审与上游贡献"，这是最直接的 no-match。
- **4 分答案应该说**: 展示一个可追溯的内核项目——哪怕是一个 out-of-tree 的 block layer driver 或一个被 review 过（即使未合入）的 patchset，并能描述 review 反馈和修改迭代。

### 不足 3

- **维度**: 资深度/行为信号 — 缺乏跨团队影响力叙事
- **观察到的情况**: 动机陈述只有"想往更底层走"，没有技术判断的叙事弧度，没有任何与他人分歧、说服他人或主导方向的故事。全程行为信号接近零。
- **发生位置**: Round 1 warmup（motivate probe）；closing（未被追问，属于 session 时间限制）
- **JD 相关性**: 17/18 级（资深）期望候选人参与架构红线评审，这需要技术判断力和影响力。仅靠"我在做这件事"无法支撑这个 level。
- **4 分答案应该说**: 一个具体的跨团队技术决策故事，包含分歧点、候选人的具体立场、最终结果和事后评估。例如"我们内部讨论过是否切换 universal compaction，我的意见是不切，理由是……，后来……"。

---

## 30 天学习计划

### 第 1 项

- **对应不足**: 不足 2（零内核动手经验）
- **行动**: 在 QEMU 上搭 openEuler/Linux debug 环境（virtio block device + GDB remote），阅读 drivers/block/null_blk.c，参考 LDD3 Chapter 16 写一个最小可加载 block device driver，能注册 request_queue、处理 READ/WRITE bio，并在 QEMU 中 mkfs + mount 验证。
- **验收标准**: 能在 5 分钟内用 GDB 在 null_blk_queue_rq 设断点并单步，能解释 bio → request → blk_mq dispatch 的完整调用链，不看文档。
- **时间**: 约 40 小时，分 10 天完成

### 第 2 项

- **对应不足**: 不足 1（内核 barrier API 实操）
- **行动**: 读 Documentation/memory-barriers.txt（Linux 官方文档）全文；在 ARM64 QEMU 上写一个演示 smp_store_release/smp_load_acquire 的小内核模块，用 kthread 展示 release-acquire 配对语义，objdump 确认生成了 stlr/ldapr；阅读 kernel/locking/spinlock.c 和 arch/arm64/include/asm/spinlock.h。
- **验收标准**: 不看文档，能在白板上画出 smp_store_release 在 x86 和 ARM64 上的汇编展开，并解释为什么内核不用 C11 stdatomic。
- **时间**: 约 20 小时，分 7 天完成

### 第 3 项

- **对应不足**: 不足 1（perf c2c 精准使用）
- **行动**: 在多核机器（或 QEMU 多 vCPU）上故意构造一个 false sharing 场景（两个线程各自频繁写同一 cache line 的不同字段），用 perf c2c record + perf c2c report 定位到具体结构字段，用 pahole 确认 struct layout，修复后验证 HITM 下降。
- **验收标准**: 能用 perf c2c 输出截图解释 LOAD 和 STORE HITM 的含义，能区分 false sharing 和 true sharing，能说出 cache line 宽度在 cache line bounce 频率上的影响。
- **时间**: 约 12 小时，分 5 天完成

### 第 4 项

- **对应不足**: 不足 3（行为叙事/资深度信号）
- **行动**: 整理 2 个真实的技术决策故事（RocksDB compaction 策略选型、KV 网关设计取舍），用 STAR 结构写下来，每个不超过 300 字，重点突出：你的具体主张是什么、有没有人反对、结果数据是什么。练习口头复述控制在 2 分钟内。
- **验收标准**: 被追问"为什么是你来做这个决定而不是你的 leader"时，能给出具体的、不像模板的回答。
- **时间**: 约 6 小时，分 3 天完成

---

## 预测追问题（真实面试官若再给 15 分钟最可能追问）

1. "你 RocksDB fork 里改 score function 用了 C++ atomic 保护过哪些共享状态？如果两个 compaction 线程同时访问 key overlap cache，你的 invalidation 逻辑是什么，有没有 race？" — 因为候选人说了 cache 住 key overlap 比例结果，但未被追问并发安全性，这是一个明显的悬空点。

2. "在你的 kprobe 里，blk_mq_start_request 的入参是 struct request *，你怎么从 request 拿到对应的 bio 链，并从 bvec 里算出这次 IO 的实际字节数——现场写出 eBPF 代码的关键片段。" — 候选人声称写过这个 kprobe，下一步必然是让他现场演示理解深度。

3. "假设你被分配去给 openEuler CFS 调度器做一个针对存储服务 workload 的延迟优化，你第一步用什么工具确认 bottleneck 在调度器，而不是 IO 或内存分配？" — 测试候选人能否把 RocksDB profiling 经验迁移到内核调度分析场景，这是 J6 正向设计能力的最小探针。

---

## 转录高亮

### Exchange 1 — 动机真实性

**面试官**: 为什么投这个岗？你的背景是用户态存储，这个岗要求五年以上 Linux 内核开发，差距摆在那里。
**候选人**: "内核接触不深……没写过 kernel module，也没往社区提过 patch……知道目前还有距离。"
**说明**: 没有试图掩盖 gap，直接承认。在华为硬核派文化里，这种诚实比虚报经验更安全，也反映出基本的自知力。

### Exchange 2 — 度量方法论

**面试官**: 30% write amp 这个数是怎么量出来的？
**候选人**: "12 小时 trace replay，取稳定段平均值，其他配置不变……没做过不同 cache size 的对照，这块确实没有系统地控变量。"
**说明**: 主动承认对照实验的缺陷，而不是等被追问。技术深度 4 分的主要依据之一。

### Exchange 3 — TSO/内存模型正确

**面试官**: acquire/release 在 x86 上会生成 fence 指令吗？
**候选人**: "不会。x86 是 TSO 模型，store 天然有 release 语义，load 天然有 acquire 语义，所以在 x86 编译出来基本是空操作。ARM 不一样，要用 stlr 和 ldapr。"
**说明**: 回答正确且给出了 ISA 层原理，不是背答案。C++ 内存模型理解达到了可以在内核周边工作的理论准入线。

### Exchange 4 — perf c2c 暴露方法论缺口

**面试官**: false sharing 检查过吗？
**候选人**: "用过 perf c2c，但输出比较懵，主要盯着 HITM 比率……最后是加了 alignas(64)，有点靠猜。"
**说明**: 诚实且具体，但"靠猜"说明工具使用停在表面。JD 要求熟练使用 perf 做内核级调试，这里差一个档次。

### Exchange 5 — 内核经验硬边界

**面试官**: 有没有写过 loadable kernel module 或 upstream patch？
**候选人**: "没有。内核代码翻过……没往 mainline 提过 patch。这方面是明显短板，不想掩饰。"
**说明**: 最关键的 gap 确认。这一条直接拉低了对 J6 的匹配度，是 Lean Hire 而非 Hire 的根本原因。