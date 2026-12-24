# Playbook 01 · 96 点 VPP 出清曲线穿透全部 8 层闭环

本剧本走查一次**区域电力市场下发 96 点（15 分钟粒度）削峰出清曲线**后，如何在不破坏任何域边界的前提下，穿透全部 8 个架构支柱完成拆解、审批、物理控制、实测回收、偏差评估与最终结算。

---

## 1. 端到端 8 层时序总览

```mermaid
sequenceDiagram
    participant EXCH as 08 市场交易中介
    participant VPP as 07 VPP 场景编排
    participant META as 02 Schema Hub / 拓扑
    participant ALGO as 06 声明式算法平台
    participant DEV as 03 设备与指令平面
    participant ACQ as 01 采集与控制平面
    participant DH as 04 时序数据中心
    participant CALC as 05 声明式计算引擎
    participant SET as 08 结算中心 V2

    EXCH->>VPP: 1. 转发标准 RawDataMessage (96点出清曲线)
    VPP->>META: 2. 深拷贝主拓扑树 + 剪枝 + 标记 OLD_NODE_ID
    VPP->>VPP: 3. 按 AbilityType=ADJUST 收集参与节点
    VPP->>ALGO: 4. 调用多站利润最大化拆解求解器 (含约束诊断)
    ALGO-->>VPP: 返回各节点与设备目标分配 (DecomposedTarget)
    VPP->>VPP: 5. 构建 ExecutionGraph DAG + 风险评分分级审批
    VPP->>DEV: 6. 提交已批准波次 (Wave 0 前置模式 -> Wave 1 曲线)
    DEV->>ACQ: 7. 校验物模型与 functionTag -> 发起下行指令 (实例 A 挂起 Future)
    ACQ->>ACQ: 8. 5阶段流水线 + CommandChain 互斥/排队/脱敏轨迹
    ACQ-->>DEV: 9. 异步回执路由至实例 B -> Redis + Pub/Sub 唤醒实例 A
    ACQ->>DH: 10. 持续回传现场实测遥测与执行日志 (4元组路由 + LWW)
    DH-->>CALC: 11. 增量触发聚合总出力与偏差率公式任务
    VPP->>DH: 12. 对比实测与出清/基线完成评估考核
    SET->>VPP: 13. 反向 SPI: 拉取 SubjectTree 与 CollectedDataPull
    SET->>SET: 14. 按模板切片计价 -> 生成可覆写 DRAFT -> 确认后锁定 CONFIRMED
```

---

## 2. 分阶段关键动作与不变量校验

### 阶段 A · 市场事件进入与事件隔离树（层 08 → 07 → 02）
1. 交易中介层通过对应区域的 `TradingCenterClient` 解密并封装 96 点出清曲线为 `RawDataMessage`，经路由过滤器投递至 VPP 编排层。
2. VPP 编排层**绝不修改项目主结构树**，而是克隆并剪枝不含参与资源的分支，生成带 `OLD_NODE_ID` 血缘指针的事件隔离树（守住 `VPP-002`）。
3. 业务代码仅调用 `collectAbilityNodes(eventTree, ADJUST)` 获取可调节点，**零硬编码节点层级**（守住 `VPP-001`）。

### 阶段 B · 拆解优化与 `DecomposedTarget` 防火墙（层 07 → 06）
1. 调用利润最大化求解器（或降级使用平均/比例拆解）；若物理约束耦合导致无解，仅在该拒绝路径零开销触发 `InfeasibilityDiagnoser` 输出冲突原因（守住 `ALG-004`）。
2. 产出的目标曲线与设备分配比例封装为显式 `DecomposedTarget`——此时业务层“确认发布”**并未**触发任何物理设备动作（守住 `VPP-003`）。

### 阶段 C · `ExecutionGraph` 构建与风险分级审批（层 07）

```mermaid
flowchart LR
    DT["DecomposedTarget (96点目标 + 分配比例)"] --> ADAPT["按物模型 inputs 适配 deliverySemantics"]
    ADAPT --> W0["Wave 0 (自动前置注入): 切换远程控制模式"]
    W0 -->|"ON_SUCCESS"| W1_A["Wave 1: 储能设备 A (NATIVE_CURVE)"]
    W0 -->|"ON_SUCCESS"| W1_B["Wave 1: 负荷网关 B (CURVE_FOLLOW)"]
    W1_A & W1_B --> RISK{"可解释风险评分"}
    RISK -->|"LOW"| AUTO["自动放行"]
    RISK -->|"MED"| ONE["单人审批"]
    RISK -->|"HIGH (如无回滚+高功率)"| TWO["双人审批 + 倒计时确认"]
```

- 指令模板按语义 `functionTag` 绑定，不依赖设备数据库主键（守住 `VPP-004`）；
- 若并发策略为 `BATCHED` 限流分批下发，与 `ON_SUCCESS` 逻辑依赖保持正交。

### 阶段 D · 物理控制闭环（层 03 → 01）
1. 设备平面 `CommandOrchestrator` 校验 `Auto/Manual` 属性与功能定义后，由实例 A 挂起 `CompletableFuture` 并发出下行指令。
2. 采集平面执行 5 阶段不可变流水线（`preEncode → encode → postEncode → route → send`），经 `CommandChain` 保障单设备互斥、FIFO 排队与步级重试，同时通过独立过程日志出口记录脱敏报文轨迹（守住 `ACQ-005`、`ACQ-006`）。
3. 设备回包由消息队列投递至实例 B，实例 B 写共享缓存并发布 Pub/Sub 唤醒实例 A，毫秒级完成同步闭环（守住 `DEV-003`）。

### 阶段 E · 实测回收、评估与反向 SPI 结算（层 04 → 05 → 08）
1. 现场 15 分钟实测曲线经采集多出口落入时序数据中心（按 `StorageConfig` 路由并更新字段级 LWW 缓存），同时流式触发声明式计算引擎聚合实际响应曲线。
2. 结算中心在开放账期下触发结算（强制 `retries = 0`），通过反向 SPI 向 VPP 业务域拉取计费主体树与核定响应电量（守住 `MPS-003`、`MPS-004`）。
3. 计价引擎作为纯无状态函数计算各时段电价/补偿金额，生成可幂等覆写的 `DRAFT` 账单；运营复核确认后锁定为不可变的 `CONFIRMED` 账单。
