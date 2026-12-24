# 04 · 端到端场景演练（Playbooks）

本目录通过 3 个最具代表性的实战剧本，将 8 大架构支柱、10 篇 ADR 与核心不变式串联成可逐步走查的完整闭环。

## 演练剧本索引

| 剧本 | 覆盖域 | 核心验证点 | 状态 |
| :--- | :--- | :--- | :---: |
| [Playbook 01 · 96 点 VPP 出清指令穿透全部 8 层闭环](01-vpp-96pt-clearing-dispatch.md) | 01 → 08 全链路 | 事件隔离树、`AbilityType` 寻址、`DecomposedTarget` 防火墙、风险审批、跨实例异步转同步、`CommandChain`、反向 SPI 结算 | ✅ Wave 2 |
| [Playbook 02 · 使用 Thin Codec SDK 零侵入新增工业协议](02-add-protocol-with-thin-codec.md) | 01 / 02 / 03 | 无环依赖边界、纯字节测试、声明式路由、3 档指令链、自发现目录、连接/协议单账本激活 | ✅ Wave 2 |
| [Playbook 03 · 历史补采重算与级联公式 DAG 复跑](03-historical-backfill-and-recompute.md) | 01 / 04 / 05 / 08 | 被动 HTTP 补传、双时钟保护、字段级 LWW 热缓存、流批一体切片补算、跳数上限、草稿账单幂等覆写 | ✅ Wave 2 |
