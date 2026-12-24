# 04 · 端到端场景演练（Playbooks · 🚧 Wave 2）

本目录将在 **Wave 2** 发布完整的端到端链路走查剧本，帮助架构师和 AI Agent 直观验证各域契约如何咬合工作。

## 规划中的演练剧本

1. **Playbook 01 · 一次 96 点 VPP 出清指令如何穿透全部 8 层完成物理闭环与结算**
   - 覆盖：事件隔离树克隆 → 利润最大化拆解 → `DecomposedTarget` → `deliverySemantics` 适配与风险审批 → 跨实例异步转同步 → `CommandChain` 多步下发与脱敏追踪 → 实测回收与偏差评估 → 账期 `DRAFT` / `CONFIRMED` 账单。
2. **Playbook 02 · 使用 Thin Codec SDK 零侵入新增一款工业协议**
   - 覆盖：`ProtocolFrameCodec` 纯字节测试 → `UplinkRouteRegistry` 路由声明 → 3 档 `CommandChain` 选型 → 自动注册目录与动态前端表单渲染 → 脱离服务端独立嵌入验证。
3. **Playbook 03 · 历史补采重算与级联公式 DAG 复跑**
   - 覆盖：补传报文触发双时钟保护 → `access.batch` 切片回放 → 同一 `TaskRouter` 执行 → 跳数上限保护与流式进度回传 → 幂等覆写下游账单草稿。
