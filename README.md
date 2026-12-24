# Open Energy Architecture

> **架构设计的本质是预判变化。**  
> 面向 AI 时代的能源物联网（Energy IoT）与虚拟电厂（VPP）参考架构蓝图、架构决策录（ADR）与 AI-Ready 工程规范。

---

## 为什么不能“直接向 AI 许愿”？

在 AI 编程时代，出现了一种越来越普遍的幻觉：**只要业务懂行，就不需要软件工程基本原则，直接用自然语言“向 AI 许愿”，就能做出一套能上生产的平台。**

现实中，这种做法几乎注定走向同一个结局——**上线即失控，小改即崩盘，永远在推倒重写。**

原因很简单：

1. **“许愿”只能描述当下的静态需求**，无法描述未来一定会发生的演化。AI 很擅长在你给出的模糊需求上快速拼出一份“今天能跑”的演示代码，但默认会选择耦合度最高、最短路径的实现。
2. **没有边界、解耦与扩展点的系统，对任何变化都零抵抗力。** 能源物联网与虚拟电厂又是变化极其剧烈的行业——协议会新增、设备形态会交叉叠加、区域电力市场规则各不相同、计价与结算口径年年调整、算法模型月月迭代、现场数据永远存在乱序/缺失/补传。
3. **预判变化，正是架构设计存在的意义。** 真正稀缺的从来不是 CRUD 胶水代码，而是提前识别**“什么会高频变化、什么必须保持稳定”**，把易变维度关进清晰的边界与契约里，把核心不变式守死。AI 可以极其高效地**在边界内写实现**，但无法替你承担**设计边界与预判变化**的责任。

| 一定会发生的现实变化 | “直接向 AI 许愿”的典型后果 | 本蓝图的架构解药（预判变化） |
| :--- | :--- | :--- |
| 新增工业协议或第三方云接入 | 复制一套采集服务，或写出千行 `switch-case`，改协议动核心 | **稳核活边 + Thin Codec SDK**：帧编解码、上行路由、下行指令链独立分层，零服务端依赖可单测、可嵌入 |
| 新业务给设备叠加专属属性与能力 | 疯狂往设备主表加字段变成“上帝表”，或类继承呈 $2^N$ 爆炸 | **极简内核 + 平行正交切面**：下游只需新增切面接口与独立存储，核心模型零修改 |
| 拓展新区域电力市场（聚合/结算层级变化） | 代码里塞满 `if (market == A && nodeType == STATION)` | **双正交能力抽象**：业务流程只按 `AbilityType` 寻址，不写死组织层级；用事件隔离树保护历史快照 |
| 新增派生公式、阈值告警与历史补采重算 | 公式、告警、补算各写一套脚本，口径漂移、补传触发“上线即掉线” | **声明式流批一体计算**：4 阶段正交算子 + 双时钟分离 + 宽限重试 + 毒丸/背压分离 + 同路径切片补算 |
| 高频接入或替换预测与优化算法 | 每换一个模型就改接口、重写前端表单，离线回测混入未来信息泄露 | **Catalog/Runtime 双平面 + 同构 OpenAPI + `InfoSetRule`**：算法自描述契约，外部引擎纯配置热接入 |
| 切换时序数据库或扩展多能源计价结算 | 业务代码直接拼表名/查库算账，RPC 重试引发重复出账 | **`StorageConfig` 契约 + 三层无状态计价 + 反向 SPI 结算**：配置即契约，账单双态不可变 |

---

## 这个仓库能指导你做什么？

本仓库剥离一切具体商业源码与敏感信息，将一套历经真实能源现场多代演进验证的 **8 大架构支柱、9 篇实战 ADR、3 篇端到端演练剧本、44 张 Mermaid 图谱与 37 条机器可读不变式** 沉淀为可直接落地的蓝图。它可以指导你：

1. **从 0 到 1 搭起可演进的能源 IoT / VPP 平台**：不再凭感觉切微服务，直接对齐经过验证的域边界、实体关系、状态机与流控护栏。
2. **用规范“约束”AI，而不是向 AI “许愿”**：将 [core-invariants.yaml](05-ai-specs/core-invariants.yaml) 与 [contracts-catalog.md](05-ai-specs/contracts-catalog.md) 喂给 AI Coding Agent，在 Java / Go / Python / Rust / TypeScript 任意技术栈中净室生成经得起变化考验的实现。
3. **做架构评审、重构诊断与避坑**：通过 [03-adr/](03-adr/README.md) 看清“为什么必须这么做、曾经踩过哪些坑”（如将独立告警引擎并入声明式计算、用 Schema Hub 收口字典/配置/拓扑、放弃万能关系边回归业务聚合）。
4. **对齐业务、算法与工程团队的共同语言**：用 [统一领域语言](01-panorama/ubiquitous-language.md) 与 [端到端剧本](04-playbooks/README.md) 消除跨角色理解偏差，让需求讨论落在明确的边界与契约上。

> 合规声明：本仓库严格遵守[治理红线与脱敏规范](GOVERNANCE-REDLINES.md)，不包含任何源码、商业机密、客户信息或专有标识。

---

## 全景参考架构

```mermaid
flowchart TB
    subgraph L6["L6 · 业务编排与市场层"]
        VPP["07 · 能力驱动 VPP 与场景编排"]
        MKT["08 · 市场交易 / 无状态计价 / 结算"]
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
    VPP -. "协同与结算" .-> MKT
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

## 文档导航

| 目录 | 模块 | 核心内容与抵御的变化维度 |
| :--- | :--- | :--- |
| [00-philosophy/](00-philosophy/README.md) | 十大核心设计哲学 | 稳核活边、极简内核+切面、双向声明式、双正交能力抽象等第一性原则 |
| [01-panorama/architecture-overview.md](01-panorama/architecture-overview.md) | 全景架构与域边界 | 8 大支柱全景图、5 条端到端数据/控制流、严格域职责边界矩阵 |
| [01-panorama/ubiquitous-language.md](01-panorama/ubiquitous-language.md) | 统一领域语言 | 跨层核心概念与术语表，消除团队与 AI 协作时的语义歧义 |
| [02-domains/01-edge-acquisition/](02-domains/01-edge-acquisition/README.md) | 采集与控制平面 | 5 层稳核活边、Thin Codec 独立编解码 SDK、主被动统一、指令链状态机、依赖倒置 |
| [02-domains/02-metadata-and-schema/](02-domains/02-metadata-and-schema/README.md) | 元数据、Schema Hub 与拓扑 | 封闭原语+开放定义、合并代数、混合持久化动态建表、多视角拓扑 |
| [02-domains/03-device-modeling/](02-domains/03-device-modeling/README.md) | 设备组合继承与指令执行 | 模板/实例双层平行切面、拓扑多态、跨节点异步转同步回包桥接 |
| [02-domains/04-timeseries-data-hub/](02-domains/04-timeseries-data-hub/README.md) | 配置驱动时序数据中心 | 配置即契约、4 元组 O(1) 路由、统一插值查询链、字段级 LWW + 负缓存短路 |
| [02-domains/05-declarative-compute/](02-domains/05-declarative-compute/README.md) | 声明式流批一体计算 | 4 阶段正交算子、动态订阅调谐、双时钟、宽限窗口、毒丸与迟滞背压、DAG 补算 |
| [02-domains/06-declarative-algorithm/](02-domains/06-declarative-algorithm/README.md) | 声明式算法目录与运行 | Catalog/Runtime 双平面、同构 OpenAPI 接入、因果防泄露、零开销不可行性诊断 |
| [02-domains/07-vpp-capability-scene/](02-domains/07-vpp-capability-scene/README.md) | 能力驱动 VPP 与场景编排 | `AbilityType` 业务拓扑能力 + `deliverySemantics` 物理调度能力、4 层指令防火墙、风险分级审批 |
| [02-domains/08-market-pricing-settle/](02-domains/08-market-pricing-settle/README.md) | 市场交易、计价与结算 | Hub-and-Spoke 交易中介、无状态三层计价引擎、反向 SPI 结算 V2 |
| [03-adr/](03-adr/README.md) | 架构决策记录（ADR） | 9 篇实战决策与权衡（含合并告警、收口 Schema Hub、放弃万能边等反思） |
| [04-playbooks/](04-playbooks/README.md) | 端到端场景演练 | 96 点出清穿透 8 层、新增工业协议、历史补算复跑 3 大完整剧本 |
| [05-ai-specs/](05-ai-specs/README.md) | AI-Ready 规范包 | 8 大域 37 条机器可读不变式 YAML、全栈抽象契约与提示词模板 |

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
