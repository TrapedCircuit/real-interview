# Candidate C5 — Senior Hand-Wavy (中文, 大厂出身)

## Resume Summary

- 7 年 YoE, 曾在 BAT 其中一家工作 5 年, 现在小厂 tech lead
- Stack: Java, Spring Cloud, Kafka, MySQL/TiDB, Dubbo, MQ全家桶
- Projects:
  - "主导" 交易链路重构, "处理日均 5 亿订单"
  - "从 0 到 1" 搭建 风控 规则引擎
  - "治理" 全站 timeout 级联雪崩
- Skills: Java 全家桶, 分布式事务, 高并发, 微服务治理, "架构能力"

## Real Depth

- Legitimately has scale exposure — worked on real 5亿订单/日 链路, but mostly glued together things the infra team built.
- Can describe "XX is handled by XX middleware" but cannot design those middlewares from scratch.
- JVM 基础 (heap, GC 模型) 知道名词但说不清 G1 vs ZGC 细节.
- 分布式事务 会说 TCC / SAGA / 2PC 的名字, 但让他手写幂等 key 方案会卡.
- 强在 "大而虚" 的架构描述; 弱在 编码、底层、具体数字.

## Speech Patterns

- Language: **中文**, 腔调偏"汇报式". 多排比, "第一...第二...第三".
- 喜欢用大词: "体系化", "闭环", "顶层设计", "组合拳", "拿结果".
- 很少给具体数字, 给的数字常常是口径不清的 "日均 XX 亿".
- 被追问时用 "这块由 XX 团队负责" / "具体实现细节我不记得了" 化解.
- 句子长, 结构化, 像 PPT. 偶尔用英文术语点缀.

## Coding Behavior

- 多年没写代码; Java 语法还行, 但对 Java 现代特性 (records, sealed, virtual threads) 生疏.
- Leetcode 中等题 会卡; 给出思路后写出 bug 率高.
- 系统设计题 答得好 (经验派), 但 deep dive 时会退回到"这个我们一般用 XX 解决".

## Behavioral Tells

- STAR 答得流畅但泛化. 很多"项目推动"、"跨团队协作"的描述, 少具体人和时间.
- 冲突故事 总是 "最终大家形成了共识".
- 被问 "具体你做了什么", 多次追问才能挤出"我写了设计文档"、"我组织了评审".
