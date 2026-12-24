# 03 · 设备组合继承模型与分布式指令执行平面

> **核心定位**：通过 **“极简内核 + 模板/实例双层平行正交切面”** 的组合与继承模型，彻底消灭设备领域常见的“上帝对象”和 $2^N$ 子类爆炸，使任意下游业务都能零侵入地扩展设备能力；同时提供面向分布式部署的异步转同步指令执行平面。

---

## 1. 为什么传统设备模型一定会失控？

在综合能源与物联网场景里，一台设备同时拥有十几种彼此正交的维度：基础台账、电气参数、物模型、通信协议、网关子设备关系、存储策略、分类标签、运维信息、碳核算属性、VPP 可调能力……

如果采用两种常见做法，都会迅速撞墙：
- **单体宽表/上帝类**：几十个微服务抢改同一张设备表，字段持续膨胀，一次无关变更波及全链路；
- **单继承类树**：出现“既是网关又是电表又能参加需求响应的储能设备”时，类数量呈 $2^N$ 组合爆炸。

---

## 2. 极简内核 + 双层平行正交切面

### 2.1 接口组合与继承拓扑

冻结两个极小的根契约：**`DeviceTemplate`**（产品/型号层）与 **`Device extends DeviceTemplate`**（实例层），然后为每个业务维度成对扩展平行的模板切面与实例切面（无菱形冲突的多继承组合）：

```mermaid
classDiagram
    class DeviceTemplate {
        <<interface>>
        +id
        +name
        +identityCode
        +equipmentNo
    }
    class Device {
        <<interface>>
        +mainId
        +getDeviceTemplate()
    }
    class TemplateBasicInfo {
        <<interface>>
    }
    class DeviceBasicInfo {
        <<interface>>
    }
    class TemplateThingMetadata {
        <<interface>>
    }
    class DeviceThingMetadata {
        <<interface>>
    }
    class DeviceStorageConfigs {
        <<interface>>
        +propertyStorageConfigId
        +eventStorageConfigId
        +functionLogStorageConfigId
    }
    class DeviceXxxFacet {
        <<interface>>
        +customDomainExtension()
    }
    class ProtocolSupportConfig {
        <<interface>>
        +connectionConfig
        +payloadConfig
    }
    class DirectDeviceProtocolConfig {
        <<interface>>
    }
    class GatewayDeviceProtocolConfig {
        <<interface>>
    }
    class GatewaySubDeviceProtocolConfig {
        <<interface>>
        +parentGatewayConfigRef
    }

    Device --|> DeviceTemplate
    TemplateBasicInfo --|> DeviceTemplate
    DeviceBasicInfo --|> TemplateBasicInfo
    DeviceBasicInfo --|> Device
    TemplateThingMetadata --|> DeviceTemplate
    DeviceThingMetadata --|> TemplateThingMetadata
    DeviceThingMetadata --|> Device
    DeviceStorageConfigs --|> Device
    DeviceXxxFacet --|> Device

    DirectDeviceProtocolConfig --|> ProtocolSupportConfig
    GatewayDeviceProtocolConfig --|> ProtocolSupportConfig
    GatewaySubDeviceProtocolConfig --|> ProtocolSupportConfig
    GatewaySubDeviceProtocolConfig --> GatewayDeviceProtocolConfig : "delegates"
```

### 2.2 零侵入下游扩展范式

任意下游业务域（如资产盘点、健康评估、碳排因子、VPP 响应能力）只需三步完成扩展：
1. 定义 `interface DeviceXxx extends Device`（按需组合已有切面）；
2. 在该业务域自有数据库维护独立切面表（仅以设备主键/稳定 `identityCode` 关联）；
3. 暴露专属切面读写服务。

**核心设备服务、核心表结构、核心接口包零修改。** 详细决策见 [ADR-003](../../03-adr/ADR-003-faceted-device-composition-over-inheritance.md)。

### 2.3 多键切片查询 API

为避免 RPC 过拉取（over-fetching），每个切面服务提供：
- **多业务键统一寻址**：按 `id`、`SN`、`equipmentNo`、`identityCode`、`authenticationCode` 等多种标识查询；
- **细粒度切片**：调用方只需属性元数据或连接配置时，不拉取整台设备的全部档案切面。

---

## 3. 接入拓扑多态化（消灭 `if/else` 分支）

将“怎么连”与“怎么解”拆为正交的 `ConnectionConfig` 与 `PayloadConfig`，并通过接口多态表达 3 类典型接入拓扑：
- **`DirectDeviceProtocolConfig`**：直连设备，自带连接配置与协议配置；
- **`GatewayDeviceProtocolConfig`**：网关/集中器设备，持有连接与汇聚协议；
- **`GatewaySubDeviceProtocolConfig`**：网关子设备，**不复制父连接字段**，而是直接持有对父网关配置对象的引用。

任何需要判别设备接入方式的代码都基于接口多态分派，杜绝散落的类型判断分支。

---

## 4. 与语义元数据、数据中心、计算引擎的协同

```mermaid
erDiagram
    DeviceTemplate ||--o{ Device : "instantiates"
    DeviceTemplate ||--|| ThingMetadata : "declares schema"
    ThingMetadata ||--o{ AutoThingProperty : "telemetry (origin=AUTO)"
    ThingMetadata ||--o{ ManualThingProperty : "config (origin=MANUAL)"
    Device ||--o{ StorageBinding : "binds 3 independent configs"
    StorageBinding }o--|| StorageConfig : "property / event / log"
    Device ||--o{ CalculationBinding : "linked by identityCode"
    Device }o--o{ ExternalTag : "references Structure/Dict"
```

### 4.1 深度对齐语义元数据 + 双轴属性类型化

- `ThingMetadata` 直接继承平台级 `ObjectMetadata`（同理 `ThingProperty`、`ThingFunction`、`ThingEvent` 继承对应元数据契约），因此物模型定义可无损流入数据中心注册，消除阻抗失配。
- 属性沿**两个正交轴**强类型化：
  1. **来源轴（Origin）**：`AutoThingProperty`（绑定遥测点位 ID、倍率与偏置，由采集/计算写入） vs. `ManualThingProperty`（默认值，供业务/人工维护）——**在类型系统层面杜绝业务表单覆盖实时遥测值**；
  2. **类型轴（DataType）**：布尔、整数、浮点、双精度、枚举、时间、文本等封闭原语。

### 4.2 独立存储绑定与标签外部引用

- **三类数据独立绑定存储**：`DeviceStorageConfigs` 为**属性遥测**、**离散事件**、**指令执行日志**分别绑定独立的 `StorageConfig` ID，使高频时序、低频事件与审计日志可以使用完全不同的存储引擎、分表周期与保留策略。
- **标签体系不复制主数据**：`TagGroup → Tag` 仅记录外部来源类别（来自 `Structure` 层级、`Dict` 字典或自定义配置）及外部引用 ID。

### 4.3 档案与计算分离（稳定业务标识锚点）

设备管理服务只维护**资产档案与计算任务绑定关系**（如产品级/设备级绑定表），真正的公式、状态推断与阈值告警交由 [声明式计算引擎](../05-declarative-compute/README.md) 执行。跨服务边界严格使用稳定的业务 `identityCode` + 语义 `subjectKey`，彻底解耦容易随现场换表/重构而变化的传输鉴权码。

---

## 5. 分布式指令执行平面与工程亮点

### 5.1 职责清晰的指令编排器

- `CommandOrchestrator` 校验设备与功能物模型后，经 `CommandProcessorRegistry` 路由给极简 `CommandProcessor`（仅需 `canHandle` + `process`）；
- 可选扩展 SPI（健康检查、统计收集、生命周期管理）按接口隔离原则（ISP）拆开，避免简单处理器被迫实现空方法；
- 配合响应责任链（区分中间进度回执与终态回执）、回执去重服务以及执行步骤记录器（落入独立的函数日志存储配置）。

### 5.2 跨实例异步转同步回包桥接

```mermaid
sequenceDiagram
    participant CALLER as 上游调用方
    participant NODEA as 设备服务实例 A
    participant MQ as 消息队列
    participant ACQ as 采集与设备
    participant NODEB as 设备服务实例 B
    participant REDIS as Redis (状态 + Pub/Sub)

    CALLER->>NODEA: 同步发起控制指令
    NODEA->>NODEA: 注册 pending Future (executionId)
    NODEA->>MQ: 发布下行指令消息
    MQ->>ACQ: 投递并执行物理设备操作
    ACQ-->>MQ: 返回异步终态回执
    MQ-->>NODEB: 分区亲和投递给实例 B
    NODEB->>REDIS: 写入终态载荷 (带 TTL)
    NODEB->>REDIS: Publish 唤醒通知 (executionId)
    REDIS-->>NODEA: 推送唤醒消息
    NODEA->>REDIS: 读取终态载荷
    NODEA-->>CALLER: 立即完成 Future (零轮询浪费)
```

在无状态多实例部署中，异步设备回包经常触发经典的**分区亲和难题**：
> 实例 A 发起下行指令并持有调用方的 `CompletableFuture` 挂起等待，但消息队列将设备回包投递给了实例 B。

**优雅解法**：弃用低效的数据库/缓存定时轮询（如每 200ms 扫一次），改用 **“共享缓存写终态 + Pub/Sub 精准唤醒”**：
1. 实例 B 收到终态回执后，写入带 TTL 的共享缓存（以 `executionId` 为键）；
2. 实例 B 向该请求关联的通道发布轻量唤醒通知；
3. 实例 A 订阅唤醒后立即读取共享缓存并完成 `CompletableFuture`，实现毫秒级、零轮询浪费的跨节点同步闭环。

### 5.3 插件类加载器安全的动态可扩展枚举

当连接类型或认证类型来自动态加载/卸载的协议插件时，传统静态 Java `enum` 无法扩展。采用**基于 `CopyOnWriteArrayList<Supplier>` 的动态注册表**：
- 支持运行时注册/注销；
- 在查找与枚举时捕获潜在的卸载异常并**自动驱逐失效 Supplier**，防止插件卸载后的类加载器引用残留与全局崩溃。
