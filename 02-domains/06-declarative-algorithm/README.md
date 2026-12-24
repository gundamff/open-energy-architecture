# 06 · 声明式算法目录与统一运行平台（Declarative Algorithm Platform）

> **核心定位**：贯彻 **“接入标准即产品，而非模型动物园”** 的自底向上声明式范式。通过 **目录面（Catalog）与运行面（Runtime）双平面分离**、**同构 OpenAPI 外部引擎契约**以及**声明式因果防泄露规则（`InfoSetRule`）**，让任何合规的新预测或优化算法都能零业务代码改动地接入平台。

---

## 1. 核心理念：为什么“接入标准”比“堆砌模型”更值钱？

算法团队与工程团队长期存在严重摩擦：每上一个新预测模型（电价、负荷、新能源出力）或优化求解器，后端都要改接口、前端都要重写参数表单、数据团队还要人工核对是否混入了未来信息。

本蓝图的解法是**让算法提供方自描述一切**，平台只维护一套稳定的发现、渲染、路由、隔离与评估契约（完整权衡见 [ADR-006](../../03-adr/ADR-006-algorithm-access-standard-over-model-zoo.md)）。

---

## 2. 双平面参考架构（Catalog Plane vs. Runtime Plane）

```mermaid
flowchart TB
    subgraph CONSUMERS["上层业务与前端"]
        UI["零代码参数/特征表单"]
        ORCH["业务编排层（拥有调度/拉数/落库）"]
    end

    subgraph CATALOG["目录面 · Catalog Plane"]
        REG["AlgorithmRegistry<br/>有序多源聚合 + TTL 快照缓存"]
        S1["LocalAlgorithmSource<br/>(order=1)"]
        S2["HttpProviderSource<br/>(order=2, 可覆写同名算法)"]
    end

    subgraph RUNTIME["运行面 · Runtime Plane"]
        ROUTER["AlgorithmRuntimeRouter<br/>统一入口 · 按 providerId 透明路由"]
        A1["LocalRuntimeAdapter"]
        A2["HttpProviderRuntimeAdapter<br/>同构 OpenAPI 契约"]
    end

    subgraph PROVIDERS["算法提供方"]
        LOCAL["内置模型 / 统计基线 / 优化求解器"]
        EXT["外部 Python / ML 微服务<br/>（纯配置热接入）"]
    end

    UI --> REG
    ORCH --> REG
    ORCH --> ROUTER
    REG --> S1 & S2
    S1 --> LOCAL
    S2 --> EXT
    ROUTER --> A1 & A2
    A1 --> LOCAL
    A2 --> EXT
```

- **职责红线**：算法平台**不拥有**业务编排、定时调度、跨层级聚合拉数或长期业务结果存储；外部编排层负责数据组装、调用与落库。
- **有序多源聚合**：多个 `AlgorithmSource` 按优先级叠合并做短周期 TTL 快照缓存，高优先级远程源可平滑覆写或并存同名算法（下游通过 `algorithmName + providerId` 消歧）。

---

## 3. 两套正交的自描述声明契约

```mermaid
erDiagram
    AlgorithmDescriptor ||--|| ConfigSchema : "hyperparams (KV/YAML)"
    AlgorithmDescriptor ||--o| FeatureSchema : "features (KV/YAML)"
    AlgorithmDescriptor ||--|{ DataRequirement : "unit-aligned inputs"
    AlgorithmDescriptor ||--|| AlgorithmManifest : "pairs causal contract"
    AlgorithmManifest ||--|{ InfoSetRule : "anti-leakage offsets"
    AlgorithmDescriptor ||--o{ ModelInstance : "isolated by targetId"
```

### 3.1 发现与配置描述器（`AlgorithmDescriptor`）

面向**目录发现、零代码表单渲染与标量曲线调用**：
- **基础身份**：稳定 `algorithmName`、显示名、分类（`PRICE` / `LOAD` / `ENERGY` / `STORAGE` / `WEATHER` / `BASELINE`，可扩展）、版本、`providerId`、`requireTraining`（支持无训练静态/外部 API 算法）、声明的评估指标清单 `evaluationMetrics[]`。
- **多态自描述 Schema（对称覆盖超参数 `configSchema` 与特征 `featureSchema`）**：
  - `KV_PARAM`：强类型参数条目清单（名称、语义数据类型、默认值、必填、可编辑、范围/枚举、示例、说明），**直接驱动前端零代码表单渲染**；
  - `YAML`：完整默认 YAML 文档，满足复杂嵌套配置诉求。
- **量纲化数据需求（`DataRequirement[]`）**：声明 `requirementCode`、相对日期偏移窗口 `[startOffsetDays, endOffsetDays]`、数据类型、是否必填以及**物理单位 `valueUnit`**，迫使调用方在打包统一标量序列 `Map<requirementCode, List<TimePoint>>` 前完成量纲归一化。

### 3.2 因果防泄露运行清单（`AlgorithmManifest`）

与参数表单正交，**跨预测与优化共用**，从契约层根除机器学习在能源时序中最致命的**未来信息泄露（Lookahead Leakage）**：
- `dataSources`：明确区分主数据源（Primary）与辅助数据源及属性规格；
- **`infoSetRules`（因果信息集规则）**：相对目标交付日 `D` 显式声明每类数据源的角色（特征 / 标签 / 可选历史）与合法可见偏移上限/下限：

```mermaid
flowchart LR
    D2["D-2 结算清算数据 (maxOffset = -2)"] --> D1["D-1 电网实际曲线 (maxOffset = -1)"] --> D0["D 日前披露信息 (maxOffset = 0)"] --> CUT["预测截断线"] --> DPLUS["D+1 目标交付窗口 (严禁特征越界!)"]
```

  - 例如：日前市场披露信息 `≤ D (offset = 0)`；
  - 电网实际出清/实测曲线 `≤ D - 1 (offset = -1)`；
  - 结算清算数据 `≤ D - 2 (offset = -2)`。
- `output`（元素类型、每日点数、时段对齐约定）与 `validationPolicy`。
- **研产同源**：离线 Walk-Forward 回测实验室与线上推理共享完全相同的 `InfoSetRule` 与节假日历契约，杜绝“回测收益惊人、实盘一塌糊涂”。

---

## 4. 同构 OpenAPI 外部引擎接入契约

外部 Python / ML 团队只需按固定 REST 语义实现以下端点，即可通过纯配置（`id`、`baseUrl`、`apiVersion`、`timeoutMs`）热接入平台，无需改一行核心代码：

| 端点 | 语义 |
| :--- | :--- |
| `GET /{apiVersion}/algorithms` | 算法发现、参数/特征 Schema 与数据需求 |
| `POST /{apiVersion}/algorithms/{name}/train` | 同步训练 |
| `POST /{apiVersion}/algorithms/{name}/train/async` | 异步训练 |
| `GET /{apiVersion}/algorithms/{name}/models/{targetId}` | 查询模型状态与版本元数据 |
| `DELETE /{apiVersion}/algorithms/{name}/models/{targetId}` | 删除指定目标模型 |
| `POST /{apiVersion}/algorithms/{name}/models/{targetId}/cancel` | 取消训练任务 |
| `POST /{apiVersion}/algorithms/{name}/predict` | 执行预测/推理 |

工程细节：
- `apiVersion` 由配置驱动，支持平滑协议升级；
- 外部查询模型状态返回 HTTP `404` 时，统一归一化为 `PENDING` 状态而非泄漏 RPC 异常；
- 大规模时序载荷在日志中自动摘要化（仅记录条数与首部样本），防止打爆日志系统；
- 若外部提供方未暴露组合端点，由 Runtime 路由层自动串联 `train` + `predict`。

---

## 5. 特征管线、模型生命周期与目录驱动评估

1. **可组合特征管线（`FeaturePipeline`）**：通过通用 `FeatureProvider` 链式拼接日历/节假日、滞后项、多源市场与气象特征，支持按运行上下文声明的 `featureNames` 动态裁剪子集。
2. **模型隔离与状态机**：模型严格按 **`(targetId, algorithmName)`** 租户/对象隔离，统一追踪状态机：

```mermaid
stateDiagram-v2
    state "待训练 (PENDING)" as PENDING
    state "训练中 (TRAINING)" as TRAINING
    state "已就绪 (TRAINED)" as TRAINED
    state "训练失败 (FAILED)" as FAILED
    state "已取消 (CANCELLED)" as CANCELLED
    state "免训练直用 (READY)" as READY

    [*] --> PENDING : requireTraining = true
    [*] --> READY : requireTraining = false
    PENDING --> TRAINING : 发起训练 (本地/远程)
    TRAINING --> TRAINED : 训练收敛并存盘
    TRAINING --> FAILED : 训练异常
    TRAINING --> CANCELLED : 收到 cancel 请求
    FAILED --> TRAINING : 重新发起训练
    CANCELLED --> TRAINING : 重新发起训练
    TRAINED --> PENDING : 删除模型
    READY --> [*]
```

   附带版本号、训练窗口、样本量、耗时、评估指标与制品引用。无训练算法通过 `requireTraining = false` 声明并立即可用。
3. **目录驱动评估**：评估服务直接对照 `AlgorithmDescriptor.evaluationMetrics` 校验指标合法性与参考基准语义（对比实测 `ACTUAL` 还是对比参考基线 `BASELINE_REFERENCE`），避免评估口径与模型定位错配。

---

## 6. 优化求解器组合与“零开销不可行性诊断”

针对储能套利、多站联合调峰等运筹优化场景，设计了统一的可插拔求解框架：
- **多求解器共存**：同一策略管理接口下支持 CP-SAT、多目标进化算法（如 NSGA-II）、动态规划/束搜索、规则枚举以及**远程 HTTP 优化求解代理**。
- **分阶段约束与打分**：约束器声明执行阶段（`EARLY_FILTER` 早筛 → `SCORING` 打分 → `FINAL_VALIDATION` 终验）与优先级，配合动态时段规则（爬坡率、禁充禁放窗口）和可插拔加权打分器。
- **零开销不可行性诊断（Infeasibility Diagnostics）**：诊断器**仅在求解无解/被拒绝路径上触发**（热路径零性能开销），系统性拆解耦合约束冲突（如 SOC 边界、日循环次数上限、时段预算、禁止窗口与爬坡几何形状冲突），直接输出运维人员能看懂的可操作原因说明。

---

## 7. 诚实的抽象边界：什么时候不该强行统一？

并非所有算法都适合塞进标量曲线 `Map<code, TimePoint[]>` 运行时。**对于高度依赖宽表特征、多源结构化矩阵或特定商业规则的复杂模型（如特定现货多因子模型、结算类算法、强定制储能优化），架构上显式保留“旁路通道（Bypass）”**，避免为了形式统一制造千疮百孔的泄漏抽象。
