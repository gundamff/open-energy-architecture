# 07 · 能力驱动的虚拟电厂与场景编排（Capability-Driven VPP & Scene Orchestration）

> **核心定位**：虚拟电厂（VPP）与综合能源业务最大的痛点在于**“区域市场规则千差万别”**与**“物理设备控制语义极度异构”**。本蓝图通过 **“业务拓扑能力（`AbilityType`）”与“物理调度能力（`deliverySemantics`）”双正交抽象**，在零硬编码的前提下打通“市场事件 → 拓扑拆解 → 风险审批 → 物理下发 → 评估考核 → 结算”全闭环。

---

## 1. 核心突破：双正交“能力（Capability）”抽象

```mermaid
flowchart TB
    subgraph BIZ_CAP["正交平面 A · 业务拓扑能力（AbilityType）"]
        MKT["MarketConfiguration<br/>（市场规则 + 流程时间窗 + 算法绑定）"]
        TREE["可配置结构树模板<br/>聚合商 / 主体 / 企业 / 场站 / 户号 / 资源"]
        TAG["能力标签：DECLARE | RESPOND_INVITATION<br/>ADJUST | MONITORING | SETTLEMENT ..."]
        CLONE["事件隔离树（深拷贝 + 剪枝 + OLD_NODE_ID 血缘）"]
        MKT --> TREE --> TAG --> CLONE
    end

    subgraph BRIDGE["显式防火墙 · DecomposedTarget"]
        DT["目标曲线/值 + 参与设备分配比例<br/>（严格隔离“业务发布确认”与“物理指令下发”）"]
    end

    subgraph PHY_CAP["正交平面 B · 物理调度能力（deliverySemantics）"]
        SEM["6种交付语义（按物模型 inputs 形态划分）<br/>原生曲线 | 原生计划 | 定时点位 | 持续任务 | 云端随动 | 手动时间轴"]
        CON["正交设备约束<br/>保持行为 | 前置波次切换 | 刷新策略 | 并发策略 | 曲线适配"]
        DAG["ExecutionGraph（DAG 优先 · 波次仅作只读拓扑层）"]
        RISK["可解释风险评分与分级审批<br/>LOW 自动 | MED 单审 | HIGH 双审+倒计时"]
        SEM --> CON --> DAG --> RISK
    end

    CLONE -->|"平均 / 利润最大化拆解"| DT --> SEM
```

完整权衡与反模式对比见 [ADR-005](../../03-adr/ADR-005-dual-capability-abstraction-for-vpp.md)。

---

## 2. 业务拓扑能力层：零代码适配多区域电力市场

### 2.0 业务对象全景关系图

```mermaid
erDiagram
    Market ||--o{ MarketConfiguration : "defines trading rules"
    MarketConfiguration ||--|| StructureTemplate : "binds tree blueprint"
    StructureTemplate ||--o{ AbilityBinding : "assigns AbilityType"
    MarketConfiguration ||--o{ EventTreeSnapshot : "clones and prunes"
    EventTreeSnapshot ||--o{ DecomposedTarget : "breaks down curve"
    DecomposedTarget ||--|| ExecutionGraph : "builds dispatch DAG"
    ExecutionGraph ||--|{ ExecutionNode : "ordered by condition edge"
    ExecutionNode }o--o| CommandTemplate : "binds functionTag"
    ExecutionGraph ||--|| RiskApproval : "evaluates weighted score"
```

### 2.1 按能力寻址，而非按写死层级寻址

同一套业务代码无需任何 `if (market == ...)` 分支，即可通过 `collectAbilityNodes(project, abilityType)` 零代码适配截然不同的市场组织层级：

```mermaid
flowchart TB
    subgraph MKTA["区域市场 A (户号级结算)"]
        A1["聚合商 [DECLARE]"] --> A2["企业 [RESPOND_INVITATION]"] --> A3["场站 [ADJUST]"] --> A4["户号 [SETTLEMENT]"]
    end

    subgraph MKTB["区域市场 B (场站级结算)"]
        B1["聚合商 [DECLARE, RESPOND_INVITATION]"] --> B2["场站 [ADJUST, SETTLEMENT]"]
    end

    CODE["同一套业务流程引擎: collectAbilityNodes(abilityType)"]
    MKTA -. "按标签动态寻址" .-> CODE
    MKTB -. "按标签动态寻址" .-> CODE
```

不同区域电力市场的聚合与结算粒度差异极大：
- 市场 A 在**户号层**结算、在**企业层**响应邀约；
- 市场 B 在**场站层**结算、在**聚合商层**统一申报与出清。

解法：**流程阶段静态声明所需 `AbilityType`，拓扑树模板自由决定把能力标签贴在哪一层节点上**：

| 典型流程阶段 | 所需能力标签 | 挂载的业务档案类型（`ArchiveType`） |
| :--- | :--- | :--- |
| 邀约/出清拆解 | `ADJUST` | 可调档案（额定容量、爬坡、表计绑定） |
| 申报 / 竞价 | `DECLARE` | 仅流程能力标签 |
| 邀约响应 / 确认 | `RESPOND_INVITATION` / `INVITATION_CONFIRM` | 仅流程能力标签 |
| 出清录入 / 响应 / 确认 | `INPUT_CLEARANCE` / `RESPOND_CLEARANCE` / `CLEARANCE_CONFIRM` | 仅流程能力标签 |
| 监测评估 | `MONITORING` / `ADJUST` | 监测档案 |
| 结算 | `SETTLEMENT` | 结算档案（计费户号/费率规则） |

业务代码**永远不判断 `if (nodeType == STATION)`**，只调用 `collectAbilityNodes(project, abilityType)`。

### 2.2 跨域多态能力解析
随着虚拟电厂、售电零售、综合能源管理、碳核算等业务分化，共享一个巨型枚举会导致命名冲突与条件混乱。将 `AbilityType` 与 `ArchiveType` 提升为**接口**，存储层仅保存字符串编码，运行时按业务域类型（`ProjectType`）通过解析器分发各自领域词表——实现共享底座、各自演化。

### 2.3 事件隔离树（Event-Scoped Tree Cloning & Pruning）
当一次市场邀约或出清事件发生时，系统绝不直接修改项目主档案树，而是：
1. **深拷贝**项目主结构树；
2. **剪枝**不包含参与叶子资源的无关分支；
3. 为每个克隆节点打上 **`OLD_NODE_ID` 血缘指针**。

**收益**：单次事件的拆解曲线、参与方确认状态、事后评估与结算全部天然隔离在快照树内，即使主档案后续调整（增删电站或换绑户号），历史市场事件依然严格可追溯。

---

## 3. 物理调度能力层：4 层指令编排防火墙

### 3.1 显式 `DecomposedTarget` 桥接
VPP 系统中最常见的致命混同，是把业务侧的“发布/确认目标曲线”直接等价为“向设备发指令”。引入显式 `DecomposedTarget` 契约作为边界：业务流程完成拆解与确认后仅产出 `DecomposedTarget`，是否以及如何转化为物理控制由指令编排层独立负责。

### 3.2 按“物模型输入形态”抽象 6 种交付语义
能否下发一条 96 点功率曲线，**不取决于设备叫“储能”还是“充电桩”，而取决于其物模型功能的 `inputs` 形态**：

| 交付语义 | 含义 | 适用设备特征 |
| :--- | :--- | :--- |
| `NATIVE_CURVE` | 原生整条曲线下发 | 控制器原生接受数组曲线 |
| `NATIVE_PLAN` | 原生计划包下发 | 控制器支持带起止时间的计划结构 |
| `SCHEDULED_POINTS` | 定时点位序列 | 支持下发未来时刻单点目标 |
| `DURATION_TASK` | 持续时长任务 | 按功率+持续时间执行 |
| `CURVE_FOLLOW` | 云端随动 | 设备仅接受瞬时设点，由云端按周期推送跟踪曲线 |
| `MANUAL_TIMELINE` | 人工多步时间轴 | 运维编排的多阶段操作序列 |

与交付语义**正交**的 5 类设备约束独立配置：
- `holdBehavior`（目标结束后保持/归零/回退默认模式）
- `preconditions`（自动前置注入第 0 波次的模式切换指令，如远程/就地或并离网模式）
- `refreshPolicy`（心跳刷新/AGC 轮询策略）
- `concurrencyPolicy`（`SINGLE_FLIGHT` / `OVERWRITE` / `QUEUE`）
- `curveAdaptStrategy`（曲线点数重采样与幅值裁剪策略）

### 3.3 DAG 优先执行图（`ExecutionGraph`）
- 将指令间依赖建模为**有向无环图**，支持条件边（`ON_SUCCESS` / `ON_FAILURE` / `ALWAYS` / 表达式）；
- **波次/阶段（Wave）只是 DAG 的只读拓扑分层派生视图**，而不是僵硬的串行编辑盒子；
- **并发限流策略（`IMMEDIATE` / `BATCHED`）与逻辑依赖完全正交**，避免“为了限流强行把无关设备串行化”。

### 3.4 指令模板库与应急逃生舱
- **版本化 `CommandTemplate`**：严格绑定到物模型 `functionTag`（绝不绑定数据库主键），内置厂商参数/单位适配器与回滚模板；
- **`AdHocCommandSpec`**：为现场应急保留临时指令逃生舱，事后验证可靠即可沉淀晋升进模板库。

### 3.5 可解释风险评分与分级审批
下发前计算确定性加权风险分（综合考量：影响设备数、最大功率变化幅度、场景关键度、执行时段、回滚模板覆盖率），并叠加硬性覆盖规则（如“无回滚且高功率变化 → 强制 `HIGH`”），持久化 `riskFactors` 快照驱动分级审批：
- **`LOW`**：自动放行；
- **`MED`**：单人审批；
- **`HIGH`**：双人审批 + 执行前倒计时二次确认。

---

## 4. 全生命周期编排与场景扩展

### 端到端走查：96 点出清曲线从业务确认到物理设备执行

```mermaid
sequenceDiagram
    participant MKT as 市场出清 / 调度员
    participant TREE as 事件隔离树
    participant SOLVER as 拆解优化求解器
    participant RISK as 风险评分与审批
    participant GRAPH as ExecutionGraph (DAG)
    participant DEV as 设备与采集平面
    participant FIELD as 现场储能/负荷设备

    MKT->>TREE: 下发 96 点出清曲线事件
    TREE->>TREE: 深拷贝主树 + 剪枝无关分支 + 标记 OLD_NODE_ID
    TREE->>SOLVER: 按 ADJUST 能力收集目标节点
    SOLVER-->>TREE: 生成显式 DecomposedTarget (含设备分配比例)
    TREE->>RISK: 提交执行图并计算风险分 (影响面/功率变化/回滚覆盖)
    alt HIGH 风险
        RISK-->>RISK: 双人审批 + 倒计时二次确认
    else LOW 风险
        RISK-->>RISK: 自动放行
    end
    RISK->>GRAPH: 批准执行
    GRAPH->>DEV: Wave 0: 自动注入前置模式切换 (preconditions)
    DEV->>FIELD: 切换至远程控制模式
    FIELD-->>DEV: 前置确认 (ON_SUCCESS)
    GRAPH->>DEV: Wave 1: 按 deliverySemantics 适配并下发曲线
    DEV->>FIELD: 物理执行并回传执行轨迹
```

1. **配置大于编码**：新增一个 VPP 场景（需求响应、削峰填谷、现货交易、备用、调频、储能套利）主要通过装配 `MarketConfiguration`（树模板 + 能力分布 + `ProcessConfig` 时间窗 + 算法绑定）完成。
2. **全链路可插拔策略注册表**：拆解（平均 / 现货 / 多站利润最大化求解器：枚举、梯度下降、分段分析、遗传算法）、评估对比、市场考核惩罚规则（偏差率、阶梯惩罚、分时区间规则）、档案 UI/BO 转换与结算单模板均通过策略工厂动态扩展。
3. **零代码统一预测编排**：通过“市场树 / 项目树”两条标准数据路径 + 自底向上聚合 + 统一 `[begin, end)` 时间窗 + 统一标量曲线存储契约，使新增普通预测品类无需修改编排代码；同时用显式旁路白名单隔离异构非标模型。
