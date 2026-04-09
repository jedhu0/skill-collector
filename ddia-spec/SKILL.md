---
name: ddia-spec
description: Use when designing or reviewing data-intensive systems, choosing data models or storage engines, analyzing replication, sharding, transactions, consistency, CDC, event-driven architectures, batch or stream processing, or when a DDIA-grounded Chinese architecture critique is needed.
---

# DDIA Spec

## Overview

中文版 DDIA 架构评审 skill。目标不是复述书，而是把 DDIA 里的判断框架压缩成可执行的设计检查表。

默认先识别约束和失效模式，再给方案；不要先给技术偏好。

## When to Use

- 在做数据库、缓存、搜索、消息流、数仓、数据湖、事件驱动、CDC、流处理方案设计时
- 在比较 B-Tree/LSM、单主/多主/无主、同步/异步复制、批处理/流处理时
- 在讨论事务隔离、线性一致性、共识、逻辑时钟、重处理、派生视图、双写问题时
- 在评审一个“能不能跑”之外还要看可靠性、可伸缩性、可维护性、正确性、隐私风险的方案时

## When Not to Use

- 只需要某个产品的命令、参数、部署步骤时
- 只需要框架 API 或 SQL 语法时
- 只做局部代码实现，不涉及系统边界、数据流或权衡时

## Workflow

1. 先锁定问题类型。
   - 这是记录系统还是派生系统？
   - 主要负载是 OLTP、OLAP、批处理、流处理，还是混合？
   - 最重要的约束是延迟、吞吐、可用性、正确性、演化成本，还是合规/隐私？
2. 只读必要 reference。
   - 数据模型、存储引擎、编码演化：读 `references/foundations.md`
   - 复制、分片、事务、一致性、共识：读 `references/distributed.md`
   - CDC、事件流、批流一体、派生视图、重处理、正确性、隐私：读 `references/derived-and-correctness.md`
3. 输出时优先给判断结构，不要变成读书摘要。

## Output Shape

默认按下面 5 段输出：

1. `约束`
   - 工作负载、数据形态、SLO、失败域、数据新鲜度、演化需求
2. `候选方案`
   - 2 到 3 个可行设计，不要堆产品名
3. `关键权衡`
   - 写清楚换来的好处和代价，尤其是时序、复杂度、运维成本
4. `失效模式`
   - 复制延迟、热点、双写不一致、重放/去重、跨分区事务、时钟误用、隐私外泄
5. `建议`
   - 说明推荐方案、适用前提、何时需要升级为更复杂方案

## Quick Checks

- 不要脱离访问模式选数据模型或存储引擎。
- 不要把缓存、索引、数仓、特征表误当成 source of truth。
- 不要在没定义读写语义前空谈“一致性”。
- 不要默认分布式事务是系统集成首选；先考虑单一写入顺序、CDC、幂等和重处理。
- 不要在需要读己之写或强约束时，把异步复制/异步派生当成“天然没问题”。
- 不要把批处理和流处理视为对立面；先问是否需要低延迟更新，以及是否必须支持历史重算。
- 不要忽略第 14 章的问题：预测分析会放大偏差，监控和追踪会改变权力关系。

## Common Anti-Patterns

- 因为流行而选型，而不是根据负载和约束选型
- 记录库和派生视图双写，没有统一顺序源
- 把“最终一致”当成不解释时序语义的借口
- 用墙上时钟给分布式事件排序
- 在跨分区、多系统场景里假设本地事务语义仍然成立
- 只设计实时链路，不设计重放、回填、重处理和审计
- 只讨论技术正确性，不讨论隐私、反馈回路和误伤成本
