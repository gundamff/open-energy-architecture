# 08 · 市场交易、无状态计价与结算中心

> **核心定位**：补齐能源物联网与虚拟电厂（VPP）从“场内调控”走向“电力市场商业闭环”的关键拼图——涵盖 **Hub-and-Spoke 市场数据交易中介层**、**条件集电价与三层分离无状态计价引擎**，以及 **反向 SPI 倒置的声明式结算引擎 V2**。

---

## 1. Hub-and-Spoke 市场数据交易中介层

不同区域电力交易中心（现货、辅助服务、需求响应、中长期）的认证机制、加解密标准（非对称/对称加密、签名 Token）与报文格式千差万别。若让预测、计算、结算等下游服务直接对接交易中心接口，区域差异会迅速污染整个平台。

### 1.1 参考架构与多路扇出

```mermaid
flowchart LR
    subgraph EXCH["区域电力交易中心 (异构)"]
        E1["交易中心 A (Token + 签名)"]
        E2["交易中心 B (SM2/AES 加密)"]
        E3["交易中心 N (自定义 HTTP)"]
    end

    subgraph PLUGINS["独立插件子模块 (TradingCenterClient)"]
        C1["ExchangeClient A"]
        C2["ExchangeClient B"]
        C3["ExchangeClient N"]
    end

    subgraph CORE["中介核心 (零区域依赖 · 零传输依赖)"]
        TRIG["双触发: Cron / 内部 HTTP (并发锁防重入)"]
        ENV["统一信封 RawDataMessage (centerId, dataType)"]
        PROV["ForwardTargetProvider (local.* + market.*)"]
    end

    subgraph FWD["可插拔转发器 (Forwarder)"]
        F1["Kafka Forwarder (按 Topic 路由)"]
        F2["HTTP Webhook Forwarder"]
        F3["RPC Callback Forwarder"]
    end

    E1 --> C1
    E2 --> C2
    E3 --> C3
    TRIG --> C1 & C2 & C3
    C1 & C2 & C3 --> ENV
    PROV --> ENV
    ENV -->|"centerIdFilter + dataTypeFilter"| F1 & F2 & F3
```

### 1.2 核心设计要点
1. **中介核心零污染**：核心模块仅定义 SPI 与编排流程，对任何具体区域交易中心实现或传输协议（Kafka / HTTP / RPC）均保持**零编译依赖**。
2. **采集插件 SPI（`TradingCenterClient`）**：每个区域交易中心独立成一个插件子模块，实现 `supports(centerId)` 与 `fetch(config, dataType, params) → List<RawDataMessage>`，将鉴权、加密解密、报文解析完全封闭在插件内部。
3. **统一消息信封（`RawDataMessage`）**：将系统负荷预测、出清电价、联络线计划、新能源出力、备用信息、检修计划与节点电价归一化为带 `(centerId, dataType)` 的标准信封。
4. **多源命名空间路由目标（`ForwardTargetProvider`）**：聚合静态配置（`local.*`）与动态市场服务 RPC（`market.*`）提供的转发目标，每个目标通过 `centerIdFilter` 与 `dataTypeFilter` 纯配置决定接收哪些数据（例如：中心 A 负荷 → Kafka Topic，中心 A 出清电价 → 合作方 HTTP Webhook）。
5. **运维护栏**：支持定时触发与内部 HTTP 手动补拉双入口，配备并发防重入锁（并发冲突直接返回 `SKIPPED_ALREADY_RUNNING`），且每个转发目标**故障隔离**——单一目标超时或报错绝不阻塞其他目标分发。

---

## 2. 条件集电价元模型与三层分离无状态计价引擎

### 2.1 `PriceCombo` 条件集电价元模型

电力与多能源（水、气、热、冷）的计价规则极其复杂：分时电价（峰平谷尖）、阶梯电量、季节/月份切换、电压等级、区域差异、容量/需量费。与其为每种费率结构建一张专用表，不如将其抽象为**带生命周期的条件-价格映射元模型**：

```mermaid
erDiagram
    PricingProgramme ||--o{ PriceCombo : "versions and activates"
    PriceCombo ||--|{ ConditionPricePair : "maps predicate to rate"
    ConditionPricePair ||--|| PriceConditionSet : "AND/OR composite"
    PriceConditionSet ||--|{ PriceCondition : "typed predicate"
    ConditionPricePair ||--|| Price : "unit rate and base"
```

- **生命周期管理**：`PENDING → ACTIVE → EXPIRED`，按业务系统、主体与生效时间窗隔离。
- **双策略注册表**：每条 `PriceCondition` 携带语义 `DataType` 与 `ValueUnit`，由两套正交策略分派：
  - **`ConditionType` 策略**：`RANGE`（开闭区间，覆盖时段窗口、电量阶梯、功率/电压档位） vs. `ENUMERATION`（离散枚举，覆盖区域、季节、用电类别）；
  - **`DataTypeStrategy` 策略**：可插拔比较器（如 `DateTime`、`Int`、`Decimal`）。
- 同一元模型无需改表即可表达目录电价、市场分时电价、阶梯水气价以及现货加权结算价。

### 2.2 严格的三层分离架构

早期系统常把“去时序库查电量”“算衍生指标（如负荷率、季节判定）”“按费率表算电费”“管账期和保存账单”混写在一起，导致规则无法独立单测和试算。完整权衡见 [ADR-009](../../03-adr/ADR-009-three-layer-stateless-pricing-engine.md)。

```mermaid
flowchart TB
    L3["第 3 层 · 结算任务编排层 (Settlement Task Layer)<br/>管理账期 (OPEN/CLOSED)、计费主体、触发调度与账单持久化"]
    L2["第 2 层 · 数据装配与算法层 (Data Assembly Layer)<br/>拉取时序电量、计算衍生指标、组装标准 PriceRequest"]
    L1["第 1 层 · 纯无状态计价引擎 (Stateless Pricing Engine)<br/>calculate / simulate: FLAT | TIERED | COMPOSITE<br/>严禁查时序库 · 严禁感知资产拓扑"]

    L3 -->|"触发计算周期"| L2
    L2 -->|"businessId + programmeCode + asOfTime + context + quantities"| L1
    L1 -->|"totalAmount + breakdown + explain"| L2
    L2 --> L3
```

- **核心约束**：计价引擎是纯粹的函数式规则求值器，给定同一份 `PriceRequest` 必得同一份可解释明细 `(totalAmount, breakdown, explain)`，既服务生产出账，也可无缝用于**报价试算与策略仿真（`simulate`）**。

---

## 3. 反向 SPI 倒置的声明式结算引擎 V2

从 V1（任务绑定 + 标准数据形状 `entityId → timestamp → Map<metricTag, BigDecimal>` + 可插拔 `IAlgorithmEngine`）演进到 V2 后，结算平台彻底解决了**“基础平台不断吞并业务主数据”**与**“RPC 重试引发重复出账”**两大顽疾（详见 [ADR-008](../../03-adr/ADR-008-reverse-spi-settlement-v2.md)）。

### 3.1 反向 SPI 倒置执行流程

结算中心**不保存**任何业务主数据（电站、户号、合同），而是在独立 RPC 分组上定义反向 SPI，由各业务域自行实现并提供：
- **`SubjectTree`**：返回分层计费主体树（叶子节点 `leaf=true` 成为最小计费单元 `subjectId`）；
- **`CollectedDataPull`**：按账期与 `subjectId` 批量拉取以标准 `dataKey` 键控的事实数据；
- **`ParamSourceMetadataProvider`**：向前端返回参数源目录与选择器类型，驱动动态表单渲染，避免前端硬编码枚举。

```mermaid
sequenceDiagram
    participant SCHED as 账期调度 / 运营人员
    participant SC as 结算中心 V2
    participant BIZ as 业务域 (反向 SPI 宿主)
    participant PE as 无状态计价引擎
    participant DB as 结算账单库

    Note over SCHED,SC: 强制约束: 结算触发 RPC 必须 retries = 0
    SCHED->>SC: 触发账期结算 (periodId, taskId)
    SC->>BIZ: SPI: SubjectTree 拉取计费主体树
    BIZ-->>SC: 返回层级主体 (leaf=true 为 subjectId)
    SC->>BIZ: SPI: CollectedDataPull 拉取区间事实数据
    BIZ-->>SC: 返回按 dataKey 键控的 factual metrics
    SC->>PE: 调用 calculate (按账单模板频率切片, 如每 60min)
    PE-->>SC: 返回各切片费用与可解释明细
    SC->>SC: 解析 5 类参数源绑定并按依赖 DAG 求值 (已做环检测)
    SC->>DB: 幂等覆写生成 DRAFT 账单
    SCHED->>SC: 人工复核并执行确认 (confirmBill)
    SC->>DB: 账单锁定为不可变 CONFIRMED 状态
```

### 3.2 五类标准参数源与公式依赖 DAG

费用项公式中的每个变量可声明绑定到 5 类标准参数源之一：
1. **`COLLECTED`**：反向 SPI 拉取的业务事实量（如上网电量、响应电量）；
2. **`FEE_ITEM`**：引用同任务下的其他费用项计算结果；
3. **`PRICE`**：来自无状态计价引擎的电价/费率输出；
4. **`SYS_CONFIG`**：系统/账期级参数；
5. **`MARKET`**：来自交易中介层的市场参考量（如出清价、节点价）。

费用项之间允许互相引用（`FEE_ITEM`），注册与保存期强制执行**依赖环检测（`FEE_DEP_CYCLE`）**；同时账单模板（`SettlementBillTemplate`）同时控制**展示布局**与**计价时间切片频率**（如将月度账期按小时切片，逐片以 `asOfTime` 调用计价引擎再汇总）。

### 3.3 账期与双态账单不可变状态机

```mermaid
stateDiagram-v2
    state "账期开放 (PERIOD_OPEN)" as OPEN
    state "账期关闭 (PERIOD_CLOSED)" as CLOSED
    state "草稿账单 (DRAFT - 可幂等覆写)" as DRAFT
    state "已确认账单 (CONFIRMED - 严格不可变)" as CONFIRMED

    [*] --> OPEN : 开启新账期
    OPEN --> DRAFT : 触发结算 (retries=0)
    DRAFT --> DRAFT : 补采重算 / 幂等覆写
    DRAFT --> CONFIRMED : 人工复核确认 (confirmBill)
    CONFIRMED --> CLOSED : 全部主体确认后封账
    OPEN --> CLOSED : 日批到期关闭 (禁止继续覆写草稿)
    CLOSED --> [*]
```
