# 架构决策记录（Architecture Decision Records, ADR）

比起只展示“最终长什么样”，**记录“当初为什么选 A 而不选 B、放弃了什么、踩过什么坑”**才是开源架构蓝图最稀缺的价值。

## ADR 目录

| 编号 | 标题 | 核心议题 | 状态 |
| :--- | :--- | :--- | :---: |
| [ADR-001](ADR-001-control-plane-dependency-inversion.md) | 采集控制面依赖倒置与连接/协议单账本分离 | 反转采集侧依赖设备管理服务的双向耦合，引入瘦运行时投影 | ✅ Wave 1 |
| [ADR-002](ADR-002-schema-hub-consolidation.md) | 用 Schema Hub 收口字典、配置与树形拓扑 | 三套同构孤岛统一至关系型动态表 + 绞杀者模式迁移 | ✅ Wave 1 |
| [ADR-003](ADR-003-faceted-device-composition-over-inheritance.md) | 设备模型采用模板/实例双层平行切面组合 | 消灭上帝对象与 $2^N$ 子类继承爆炸，实现零修改扩展 | ✅ Wave 1 |
| [ADR-004](ADR-004-unify-alarms-into-declarative-compute.md) | 将独立告警引擎并入声明式计算引擎 | 消除每消息 N+1 查库与状态分裂，统一流批算子骨架 | ✅ Wave 1 |
| [ADR-005](ADR-005-dual-capability-abstraction-for-vpp.md) | 虚拟电厂采用双正交能力抽象 | 用 `AbilityType` 解耦市场层级差异，用 `deliverySemantics` 与 `DecomposedTarget` 隔离控制 | ✅ Wave 1 |
| [ADR-006](ADR-006-algorithm-access-standard-over-model-zoo.md) | 算法平台以接入标准而非模型堆砌为产品 | Catalog/Runtime 双平面 + 同构 OpenAPI + 因果防泄露规则 + 显式旁路 | ✅ Wave 1 |
| [ADR-007](ADR-007-abandon-generic-relation-edges.md) | 为什么放弃万能关系边并回归客户有界上下文 | `json1/json2` 万能边在复杂商业合同与授权场景的失效反思 | ✅ Wave 2 |
| [ADR-008](ADR-008-reverse-spi-settlement-v2.md) | 结算引擎 V2 的反向 SPI 倒置设计 | 避免基础平台吞并业务主数据，强制 `retries=0` 与草稿幂等 | ✅ Wave 2 |
| [ADR-009](ADR-009-three-layer-stateless-pricing-engine.md) | 计价规则与数据装配的三层彻底分离 | 无状态条件集计价求值器与时序查库解耦 | ✅ Wave 2 |
| [ADR-010](ADR-010-right-sized-middleware-free-measurement-center.md) | 十万点电网量测中心的去中间件化实践 | 用 TSDB/PG 原生能力替代冗余消息队列与多套缓存 | ✅ Wave 2 |
