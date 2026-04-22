候选人 C3 面试报告 — 华为 2012 实验室 操作系统内核高级工程师 (J6)

总体推荐：Lean Hire

一、各维度评分

维度 1 — 技术深度：4 / 5

优势明显。write amp 数字有出处（rocksdb.bytes.written / user bytes written），不是拍的。compaction 失败案例有完整链路：监控告警 → L0 积压 → 自己写 adaptive threshold 修复。编码题诊断了两个独立 bug（unordered_map 并发 UB + relaxed ordering 可见性），并在 follow-up 中自己补充了 acquire/release 之间的 version-store window 竞争，这个没被问出来是自发补的——信号强。

不足：kernel 层以下完全停住。"调度器源码级别的定位步骤我没做过"——对于 JD 要求的 openEuler 内核模块研发，这是 hard gap。

维度 2 — 解题思路与表达：3 / 5

在域内表达清晰、有条理（direct I/O 排查路径：iostat r_await → blktrace 确认，两步完整）。超出域外（内核抖动排查）立刻缩短答案、明确说不确定，这是诚实但也是上限暴露。表达方式偏技术流水，不会主动构建论点，缺少"先说结论"习惯。

维度 3 — 项目所有权与影响：3 / 5

compaction_picker 和 compaction_job 的贡献边界说得清楚，adaptive threshold 明确是自己写的，canary 测试是自己推的，rollback 脚本是自己设的——所有权是实的。但没有任何业务 narrative，"write amp 降了 30%" 之后没有接"对业务意味着什么"——对于华为 17/18 级看重技术影响力的标准，这里有缺口。Envoy patch 被一句话带过，没有展开说影响范围。

维度 4 — 语言 / 运行时掌握：4 / 5

C++ memory model 讲得准确：acquire/release 的 happens-before 边界、relaxed 的风险、iterator invalidation 的 UB 成因，全部正确且自发补充了 TOCTOU window。TSan 使用经验真实（"CI 里跑还是本地"没有一下子回答，但答案是真实的）。PMR allocator 和 std::move/std::forward 层级没有被探到，但从答题质量来看水位是够的。

不足：kernel-level C（内核 C、内存屏障、汇编）未被探到，但按简历"没动过内核源码"推断，这里是 gap。

维度 5 — 系统设计：2 / 5

本次面试未单独跑 system design round（时间有限、JD 更重 internals）。从零散信号看：KV 网关 500k QPS 的背后架构没有被自发展开，direct I/O 的对齐问题是单机存储层面的思考。没有任何跨服务、跨节点、一致性或容灾维度的表达。对于 openEuler 内核架构设计（调度器模块边界、内存子系统交互）完全没有触及。

单维度 2 分不触发 Lean No Hire cap（因为 JD critical dimension 是 Technical Depth + Language Mastery，均 ≥ 3），但设计能力弱是升级路径的长期风险。

维度 6 — 行为信号 / 资历匹配：2 / 5

故事具体（canary 1% 流量、rollback alert threshold），但扁平。没有描述谁反对、如何说服的过程细节（"数据出来他就接受了"——中间发生了什么？），没有冲突升级或跨团队协调。回答长度是 3–4 句，明显处于短答模式。对于华为 17/18 级需要具备一定的技术领导力信号，这里偏弱。

二、主要弱点（规范格式）

弱点 1
Area：Technical Depth — OS kernel internals
What was observed："内存管理那块知道基本原理，但没动过源码"；内核抖动排查停在用户态工具，无法描述 scheduler/mm 层的 debug 路径。
Where it mattered：第 10 对话轮，kernel jitter probe。
Why it matters for this JD：JD 要求 5+ 年 Linux 内核开发经验，精通进程调度 / 虚拟内存 / 同步原语。C3 实际年限是 4 年，且全在用户态存储层。这是硬缺口，不是可在短期内弥补的认知盲点。
How to close the gap in 30 days：(1) 读 Robert Love《Linux Kernel Development》第 4 章（进程调度）和第 15 章（内存管理），目标：能不看资料说清楚 CFS vruntime 更新路径和 kswapd 触发条件；(2) 在本地 QEMU + openEuler 环境写一个 kernel module，用 kprobe 挂 schedule() 和 do_page_fault()，打印 caller 信息，实际编译加载——这个必须亲手做，不能只读；(3) 用 ftrace function_graph tracer 跟一次 page fault 从 user trap 到 handle_mm_fault 的完整调用链，截图存档。

弱点 2
Area：Behavioral — influence and leadership narrative
What was observed：disagreement 故事只有"给他看了数据，他就接受了"，没有任何中间过程，没有说服策略，没有反转或升级。
Where it mattered：第 12–13 对话轮，behavioral probe 和 rollback follow-up。
Why it matters for this JD：华为 17/18 级需要展示技术判断影响团队和 review 委员会的能力，仅有"数据说服"没有"如何推动认同"的信号不够。
How to close the gap in 30 days：选 2 个真实经历，用 STAR 框架写成文字稿（Situation 1–2 句、Task 1 句、Action 重点 3–5 句含谁说了什么、Result 1–2 句含数字或后续影响）。练习口头复述控制在 90 秒内，让朋友追问"为什么你而不是 lead 来推"，能顺畅回答。

弱点 3
Area：System Design — cross-service and kernel architecture thinking
What was observed：设计思考停留在单服务内部（compaction picker、I/O alignment），没有任何多节点或模块边界的自发表达。
Where it mattered：无独立设计 round，但从全场答题模式一致推断。
Why it matters for this JD：openEuler 内核各子系统（mm / sched / fs / net）有复杂的模块交互，内核高级工程师需要在 architecture review 中对全局路径有判断力。
How to close the gap in 30 days：读 openEuler 或 upstream kernel 的一个 patchset review 记录（LKML 上找 mm 或 sched 的 RFC thread），重点看 maintainer 在问什么。目标不是读懂全部代码，而是理解"architecture-level 的 concern 是什么"，能在面试中用这个视角说话。

三、30 天学习计划

Gap 1 — kernel internals
Action：QEMU + openEuler 环境搭建，写 kprobe module 追 schedule() + do_page_fault()；读 LKD 第 4 / 15 章。
Success criteria：不看资料能说清 CFS runqueue 的更新路径和 kswapd 触发条件；能在聊天里演示一次 ftrace function_graph 输出并解读。
Time budget：15 天，每天约 1.5 小时。

Gap 2 — behavioral narrative
Action：写 2 个 STAR 文字稿，每个 300 字以内，含具体对话和数字，找人模拟追问 "为什么是你推动这件事"。
Success criteria：90 秒内流畅复述，被追问两层仍有内容。
Time budget：5 天，总计约 6 小时。

Gap 3 — kernel architecture awareness
Action：在 LKML 找 2024–2025 年内 openEuler 或 upstream 的 mm_reclaim 或 CFS 相关 RFC thread，读完主 thread 及 maintainer 回复，整理出被质疑的 3 个 architecture concern。
Success criteria：能用自己的话解释 maintainer 的顾虑是什么，不需要完全理解实现。
Time budget：10 天，每天 1 小时。

四、真实面试官可能追问的 3 个问题（供下次复盘用）

1. 你 cpuset 没有推广开——如果当时有权限推，你打算怎么设计一个对 operator 友好的接口？写代码还是配置文件，参数怎么暴露，监控怎么接？

2. 你说 write stall 信号用来触发 adaptive threshold——这个信号的读取和 threshold 的更新之间有没有并发问题？两个 compaction thread 同时触发会怎样？

3. 你在 canary 上做了 1% 测试，但你怎么知道 1% 流量的 key distribution 跟全量一致？有没有可能 canary 的那批 key 恰好不是 hot range，导致结论不可靠？