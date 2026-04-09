# Distributed Systems

## Replication

### Single Leader

适合：
- 大多数常规业务系统
- 需要清晰写入顺序和较直接的一致性模型

重点问题：
- 同步、异步还是半同步复制
- 故障切换时丢多少数据、停多久
- 哪些读必须回主库

### Multi Leader

适合：
- 多地域独立写入
- 离线客户端回连

重点问题：
- 冲突如何检测和合并
- 是否真的需要多点写入，还是需求被误判

### Leaderless

适合：
- 高可用优先，且应用能处理冲突或陈旧读

重点问题：
- `w + r > n` 只是近似条件，不是正确性万能钥匙
- sloppy quorum、hinted handoff、反熵会让语义更复杂

### Replication Lag

必须显式判断是否需要：
- 读己之写
- 单调读
- 一致前缀读

如果需要这些语义：
- 明确哪些流量必须走主库或会话粘性
- 不要只说“最终一致”

## Partitioning

### Key Range

适合：
- 范围查询重要

风险：
- 单调递增键容易热点

### Hash

适合：
- 更均匀分布负载

风险：
- 范围查询能力差

### Secondary Indexes

- 本地索引：写入简单，读取常常 scatter-gather
- 全局索引：读取更直接，维护和重平衡更复杂

### Routing and Rebalancing

- 需要明确客户端、路由层或节点自身谁知道分片映射
- 重平衡必须说明数据迁移期间的可用性和热点处理

## Transactions and Isolation

### Read Committed

能防：
- 脏读、脏写

不能防：
- 不可重复读、丢失更新、写偏差

### Snapshot Isolation

适合：
- 读多写少，且需要稳定快照

不能自动解决：
- 写偏差
- 所有业务约束

### Serializable

适合：
- 财务、配额、唯一性、复杂业务约束

代价：
- 更高时延、吞吐损失、实现复杂度

### Review Questions

- 这个约束是单记录、单分区，还是跨记录跨分区？
- 如果两个并发请求基于同一旧快照决策，会不会出错？
- 这里需要的是原子提交，还是幂等重试加补偿？

## Distributed Failure Reality

- 网络延迟和节点宕机在表面上都可能表现为超时。
- 墙上时钟会跳变，不能安全地用于跨节点排序。
- GC、页缺失、虚拟机暂停会让进程“活着但失联”。
- 任何依赖“节点自己判断自己是否还持有锁”的设计都值得怀疑。

### Fencing Tokens

涉及分布式锁、leader lease、外部副作用时：
- 优先考虑单调递增 fencing token
- 不要只靠过期时间防止僵尸进程写坏数据

## Consistency and Consensus

### Linearizability

适合：
- 锁、leader 选举、唯一性约束、跨通道协调

代价：
- 分区时可用性受限
- 时延通常更高

### Causal Consistency

适合：
- 要保留因果顺序，但不要求全局强一致

### Eventual Consistency

适合：
- 能容忍暂时不一致，并能清楚定义业务后果

### Consensus

- 共识解决的是“谁来决定顺序/值”，不是一切分布式协调问题
- 不要把 Raft/ZooKeeper/etcd 当数据库替代品；它们更适合小规模协调状态

## Failure Smells

- 把异步副本当强一致数据库读
- 先做分片，再补想跨分片事务和唯一性
- 用墙上时间戳解决并发冲突
- 把 quorum 公式当成完整正确性证明
- 用分布式锁掩盖数据模型或事务设计缺陷
