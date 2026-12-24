# Open Energy Architecture

> **面向 AI 时代的能源物联网（Energy IoT）与虚拟电厂（VPP）参考架构蓝图、架构决策录（ADR）与 AI-Ready 工程规范。**

---

## 为什么开源“设计理念”而不是源码？

在 AI 辅助编程时代，编写 CRUD、胶水代码和单一协议解析器的边际成本正在趋近于零；真正稀缺、AI 凭空编造不出来的，是**在真实能源现场打磨多年后沉淀下来的领域建模、系统边界、扩展点设计、工程护栏，以及踩坑后的架构演进决策**。

本仓库剥离一切具体商业源码与敏感信息，将一套涵盖 **“南向采集 → 元数据与 Schema 底座 → 设备资产 → 时序数据中心 → 声明式计算 → 声明式算法 → 能力驱动虚拟电厂 → 市场交易/计价/结算”** 的完整参考架构以**人类可读、AI 可执行**的形式开源，供架构师参考，也供 AI Coding Agent 直接以此为蓝图在任意技术栈（Java / Go / Python / Rust / TypeScript）中快速生成高质量实现。

> 合规声明：本仓库严格遵守[治理红线与脱敏规范](GOVERNANCE-REDLINES.md)，不包含任何源码、商业机密、客户信息或专有标识。

---

## 全景参考架构

```mermaid
flowchart TB
    subgraph L6["L6 · 业务编排与市场层"]
        VPP["07 · 能力驱动 VPP 与场景编排"]
        MKT["08 · 市场交易 / 无状态计价 / 结算 (Wave 2)"]
    end

    subgraph L5["L5 · 智能计算与算法层（双向声明式）"]
        CALC["05 · 声明式流批一体计算引擎"]
        ALGO["06 · 声明式算法目录与统一运行平台"]
    end

    subgraph L4["L4 · 时序数据层"]
        DATA["04 · 配置驱动时序数据中心"]
    end

    subgraph L3["L3 · 资产与语义底座"]
        DEV["03 · 组合继承设备模型与指令平面"]
        META["02 · 语义元数据 / Schema Hub / 多视角拓扑"]
    end

    subgraph L2["L2 · 南向接入与控制层"]
        ACQ["01 · 统一采集流水线 + 独立编解码分层"]
    end

    subgraph L1["L1 · 物理现场与外部系统"]
        FIELD["储能 / 光伏 / 负荷 / 电表 / 网关 / 第三方平台"]
    end

    VPP --> CALC
    VPP --> ALGO
    VPP --> DEV
    VPP --> META
    VPP -. "协同 (Wave 2)" .-> MKT
    CALC --> DATA
    CALC --> META
    ALGO --> DATA
    ALGO --> META
    DEV --> META
    DEV --> DATA
    DEV -- "下行指令 / 瘦投影推送" --> ACQ
    ACQ -- "标准遥测 / 事件 / 执行日志" --> DATA
    ACQ -- "物理协议收发" --> FIELD
    MKT -. "反向 SPI / 数据交换" .-> DATA
```

### 核心业务对象关系全景（Domain Entity Map）

```mermaid
erDiagram
    MarketConfiguration ||--o{ StructureDefinition : "binds tree template"
    StructureDefinition ||--o{ StructureNode : "instantiates"
    StructureNode ||--o{ AbilityBinding : "tagged with AbilityType"
    StructureNode }o--o| Device : "references via businessId"

    DeviceTemplate ||--o{ Device : "specializes"
    DeviceTemplate ||--|| ThingMetadata : "defines capability"
    Device ||--o{ StorageConfig : "binds property/event/log"
    Device ||--o{ CalculationTask : "linked via identityCode"

    StorageConfig ||--o{ CalculationTask : "serves stream and batch"
    AlgorithmDescriptor ||--|| AlgorithmManifest : "pairs causal rules"
    MarketConfiguration }o--o{ AlgorithmDescriptor : "binds forecast/solver"

    MarketConfiguration ||--o{ DecomposedTarget : "event breakdown"
    DecomposedTarget ||--|| ExecutionGraph : "builds dispatch DAG"
    ExecutionGraph ||--o{ DownlinkCommand : "dispatches to device"
    Device ||--o{ DownlinkCommand : "executes via chain"
```

---

## 文档导航与分波次进度

| 目录 | 模块 | 说明 | 状态 |
| :--- | :--- | :--- | :---: |
| [00-philosophy/](00-philosophy/README.md) | 十大核心设计哲学 | 稳核活边、极简内核+切面、双向声明式、双正交能力抽象等核心原则 | ✅ Wave 1 |
| [01-panorama/architecture-overview.md](01-panorama/architecture-overview.md) | 全景架构与域边界 | 8 大支柱全景图、5 条端到端数据/控制流、严格职责边界矩阵 | ✅ Wave 1 |
| [01-panorama/ubiquitous-language.md](01-panorama/ubiquitous-language.md) | 统一领域语言 | 跨层核心概念与术语表，消除团队与 AI 协作时的语义歧义 | ✅ Wave 1 |
| [02-domains/01-edge-acquisition/](02-domains/01-edge-acquisition/README.md) | 采集与控制平面 | 5 层架构、独立编解码 SDK、主被动统一、指令链状态机、依赖倒置 | ✅ Wave 1 |
| [02-domains/02-metadata-and-schema/](02-domains/02-metadata-and-schema/README.md) | 元数据、Schema Hub 与拓扑 | 封闭原语+开放定义、合并代数、混合持久化动态建表、多视角拓扑 | ✅ Wave 1 |
| [02-domains/03-device-modeling/](02-domains/03-device-modeling/README.md) | 设备组合继承与指令执行 | 模板/实例双层切面、拓扑多态、跨节点异步转同步回包桥接 | ✅ Wave 1 |
| [02-domains/04-timeseries-data-hub/](02-domains/04-timeseries-data-hub/README.md) | 配置驱动时序数据中心 | 配置即契约、4 元组 O(1) 路由、统一插值查询链、字段级 LWW 缓存 | ✅ Wave 1 |
| [02-domains/05-declarative-compute/](02-domains/05-declarative-compute/README.md) | 声明式流批一体计算 | 4 阶段正交算子、动态订阅调谐、双时钟、宽限窗口、迟滞背压、DAG 补算 | ✅ Wave 1 |
| [02-domains/06-declarative-algorithm/](02-domains/06-declarative-algorithm/README.md) | 声明式算法目录与运行 | Catalog/Runtime 双平面、同构 OpenAPI 接入、因果防泄露、不可行性诊断 | ✅ Wave 1 |
| [02-domains/07-vpp-capability-scene/](02-domains/07-vpp-capability-scene/README.md) | 能力驱动 VPP 与场景编排 | 业务拓扑能力 + 物理调度能力双正交抽象、4 层指令防火墙、风险分级审批 | ✅ Wave 1 |
| [02-domains/08-market-pricing-settle/](02-domains/08-market-pricing-settle/README.md) | 市场交易、计价与结算 | 交易中介层、无状态计价、反向 SPI 结算 V2、去中间件化量测中心 | 🚧 Wave 2 |
| [03-adr/](03-adr/README.md) | 架构决策记录（ADR） | 6 篇 Wave 1 核心决策与权衡（含真实合并与重构教训） | ✅ Wave 1 |
| [04-playbooks/](04-playbooks/README.md) | 端到端场景演练 | 96 点出清穿透 8 层、新增工业协议、历史补算复跑等端到端走查 | 🚧 Wave 2 |
| [05-ai-specs/](05-ai-specs/README.md) | AI-Ready 规范包 | 机器可读不变式 YAML、技术无关契约目录、AI 启动实现提示词模板 | ✅ Wave 1 |

---

## 快速上手指南

### 面向人类架构师 / 技术负责人
1. 先读 [00-philosophy/](00-philosophy/README.md)，掌握贯穿整套架构的 10 条第一性原则。
2. 再读 [01-panorama/architecture-overview.md](01-panorama/architecture-overview.md) 与 [统一领域语言](01-panorama/ubiquitous-language.md)，建立全局边界心智模型。
3. 根据当前痛点切入对应域文档（例如：多协议采集看 `01`，主数据与动态表看 `02`，设备模型防爆炸看 `03`，算法接入标准化看 `06`，VPP 业务编排看 `07`）。
4. 深入阅读 [03-adr/](03-adr/README.md) 了解“为什么选择 A 而不是 B”，避免重蹈常见反模式。

### 面向 AI Coding Agent
将本仓库提供给你的 AI 编程工具，按照 [05-ai-specs/README.md](05-ai-specs/README.md) 中的提示词模板执行：
1. 读取 [core-invariants.yaml](05-ai-specs/core-invariants.yaml) 加载不可违反的领域不变式；
2. 读取 [contracts-catalog.md](05-ai-specs/contracts-catalog.md) 对齐抽象接口与载荷契约；
3. 按需加载目标域的 `02-domains/*/README.md` 与对应 ADR；
4. 在你指定的语言与框架（如 Go / Java / Python / Rust / TypeScript）中生成干净、可测试、符合边界约束的实现。

---

## 贡献与反馈

欢迎通过 Issue 或 Pull Request 探讨更优雅的抽象、边界权衡或补充不同技术栈的 AI 落地实践。提交前请务必确认内容符合 [GOVERNANCE-REDLINES.md](GOVERNANCE-REDLINES.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE) 开源协议。
