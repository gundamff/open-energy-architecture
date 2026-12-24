# 08 · 市场交易、无状态计价、结算与工业量测中心

> **核心定位**：补齐能源物联网与虚拟电厂（VPP）从“场内调控”走向“电力市场商业闭环”与“电网级量测底座”的最后一块拼图——涵盖 **Hub-and-Spoke 市场数据交易中介层**、**条件集电价与三层分离无状态计价引擎**、**反向 SPI 倒置的声明式结算引擎 V2**，以及面向十万点规模做减法的 **去中间件化电网量测标准化中心**。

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

---

## 4. 去中间件化的电网量测标准化中心

针对 **1 万 ~ 20 万点规模** 的区域电网或园区量测场景，照搬互联网超大并发的“重型全家桶（Kafka + Redis + 重型微服务框架 + Prometheus + ELK）”往往导致运维成本远远超过业务本身（完整反思见 [ADR-010](../../03-adr/ADR-010-right-sized-middleware-free-measurement-center.md)）。

### 4.1 适度架构与双轨建模全景

明确做减法：**用时序数据库原生能力（内置最新值缓存、原生发布订阅、自监控库、批量预处理旁路）+ 关系型数据库（元数据、版本化归属、`LISTEN/NOTIFY`）+ 轻量异步 API** 承载完整量测底座。

```mermaid
flowchart TB
    subgraph Z1["安全一区 (源端 SCADA / 计量)"]
        SRC["SCADA / 采集主站 / DT 文件"]
    end

    subgraph DIODE["跨区单向同步 (Zone I -> Zone III 只读)"]
        SYNC["TMQ 增量文件 / 定时增量备份 / @头驱动 DT 文件导入"]
    end

    subgraph Z3["安全三区 · 去中间件化量测中心"]
        direction TB
        subgraph TSDB["时序引擎 (内置最新值缓存 + 原生 Pub/Sub + STMT2)"]
            WIDE["设备宽表轨 (6类超级表: 线路/母线/主变/机组/开关/通用)"]
            NARROW["测点窄表轨 (遥测 analog / 遥信 discrete)"]
            ENERGY["电能量语义三分 (标准冻结 / 即时读数 / 区间电量)"]
            FCST["双时间戳预测表 (issue_tm x target_tm)"]
        end
        subgraph PG["关系数据库 (元数据 + LISTEN/NOTIFY)"]
            MAP["版本化映射 (customer_mapping / meter_change_log)"]
            EVT["统一运行事件 (new->confirmed->handling->recovered->closed)"]
            KPI["治理指标 (draft->reviewing->published->deprecated)"]
        end
        API["轻量异步 API (严格只做汇聚/存储/映射/服务)"]
    end

    SRC --> SYNC
    SYNC --> WIDE & NARROW & ENERGY & FCST
    SYNC --> MAP & EVT
    WIDE -. "每日离线对账校验" .-> NARROW
    TSDB --> API
    PG --> API
```

### 4.2 教科书级工业时序建模 6 招

1. **双轨冗余建模（设备宽表 + 测点窄表）**：
   - **设备轨（主高频）**：按拓扑设备类别拆为 6 张类型化宽超级表（线路 / 母线 / 主变 / 机组 / 开关 / 通用），将模拟量列与 4 个统一离散状态列（开关态 / 接地态 / 保护态 / 运行模式）共置，`LAST(col)` 毫秒级重建完整设备断面；
   - **测点轨（辅全量）**：窄超级表承接包括非设备点（电网频率、虚拟信号）在内的全部原始测点。两轨之间**每日离线对账**，而非强行实时合成。
2. **遥信（YX）三段式快照防静默**：
   - 解决“纯变位写入”导致数日无数据时无法区分“状态没变”还是“链路断了”的经典难题：
     1. **变位即写**：状态跃迁立即落库；
     2. **15 分钟心跳补帧**：若近 15 分钟无记录则补写一条标记为 `SUBSTITUTED` 的快照行；
     3. **每日午夜全量审计**：与源端 SCADA 当前状态比对，有漂移则补写修正行。
3. **电能量语义三分与物理表号隔离换表**：
   - 严格区分**累计标准冻结表码**、**即时随机读数**与**已做差分的区间电量**，杜绝表码与差分电量混用；
   - 子表严格按**物理表号（`physical_meter_no`）**建表（换表自然开启新子表），而易变的商业归属（户号、费率、馈线）**严禁放进不可变的时序 TAG**，而是落在版本化关系表（`customer_mapping`、`meter_change_log`）中——确保过户与换表绝不污染历史电量归属。
4. **三时间视角与双时间戳预测表**：
   - 统一支撑**实时运行视角**、**历史审计视角**（支持 `revision` 修订号、月度 `frozen_at` 冻结快照与 `audit_log`）与**预测仿真视角**（预测表以 `issue_tm × target_tm` 双时间戳键控，多版本预测结果和平共存、可回溯评估）。
5. **跨安全区单向同步与弹性 DT 文件解析**：
   - 严格遵守安全一区 → 安全三区只读单向同步；文件导入（`watch` / `backfill` / `replay`）共享一条管道：
     - **`@`-表头动态绑定列**（零硬编码列下标）；
     - UTF-8 / GBK 自动编码回退；
     - **双层幂等**：文件级 SHA256 去重 + 行级 `(meas_id, tm, revision)` 幂等；
     - 拓扑属性丰富采用 **fail-open**（查不到扩展属性不阻断主数据入库）。
6. **8-bit 标准质量位图 + 批量元数据节点旁路**：
   - 对齐 IEC 60870-5-104 QDS，用单个 `TINYINT` 8-bit 位图紧凑表达 `OV / BL / SB / NT / IV / LT / ES` 质量位，消灭多状态列膨胀；
   - 批量写入时可选启用**预处理参数绑定（`STMT2`）**旁路单节点元数据串行锁，数千子表批量入库吞吐量提升 **5~10 倍**。

### 4.3 共置运行事件与受治理动态指标
- **统一运行事件生命周期**：将 SOE、告警、故障、停电统一收敛为 `new → confirmed → handling → recovered → closed` 状态机并附带因果关系图（`evt_*`），通过关系库原生 `LISTEN/NOTIFY` 实时推送；明确将外部工单系统视为只读证据而非自身职责。
- **指标四态治理**：关键运行 KPI 显式经历 `draft → reviewing → published → deprecated` 生命周期并支持不可变快照物化。
