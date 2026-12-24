# 系统全景参考架构与域边界矩阵

本文给出 Open Energy Architecture 的**分层全景视图、5 条端到端核心链路**以及**严格的域职责边界矩阵**，明确每个子系统“拥有什么、不拥有什么、如何协作”。

---

## 1. 八大架构支柱全景图

```mermaid
flowchart TB
    subgraph L6["L6 · 业务编排与市场结算层"]
        SCENE["07 · VPP 与场景编排<br/>AbilityType · 事件隔离树 · 4层指令防火墙"]
        MARKET["08 · 市场/计价/结算/量测<br/>交易中介 · 无状态计价 · 反向SPI结算 · 双轨量测"]
    end

    subgraph L5["L5 · 双向声明式智能层"]
        CALC["05 · 声明式计算引擎<br/>Source/Trigger/Transform/Sink · DAG · 补算"]
        ALGO["06 · 声明式算法平台<br/>Catalog/Runtime双平面 · OpenAPI · InfoSetRule"]
    end

    subgraph L4["L4 · 统一时序数据层"]
        DATA["04 · 时序数据中心<br/>StorageConfig契约 · 4元组路由 · LWW缓存"]
    end

    subgraph L3["L3 · 资产与语义底座"]
        DEV["03 · 设备资产与指令平面<br/>极简内核 · 平行切面 · 跨节点异步转同步"]
        META["02 · 语义元数据 & Schema Hub<br/>封闭原语 · 合并代数 · 动态表 · 多视角拓扑"]
    end

    subgraph L2["L2 · 南向采集与控制层"]
        EDGE["01 · 采集与控制平面<br/>稳核活边 · Thin Codec · 指令链状态机"]
    end

    SCENE -->|"注册计算任务 / 查询结果"| CALC
    SCENE -->|"目录发现 / 统一预测优化"| ALGO
    SCENE -->|"引用树模板 / 能力档案"| META
    SCENE -->|"读设备能力 / 下发控制意图"| DEV
    SCENE -. "市场出清 / 计费结算" .-> MARKET

    CALC -->|"流批双源读写"| DATA
    CALC -->|"类型与量纲校验"| META
    CALC -. "触发事件 / 告警" .-> DEV

    ALGO -->|"拉取历史曲线 / 写回预测"| DATA
    ALGO -->|"量纲归一化"| META

    DEV -->|"物模型继承"| META
    DEV -->|"独立存储绑定"| DATA
    DEV -->|"推送瘦运行时投影 / 下发指令"| EDGE

    EDGE -->|"遥测 / 事件 / 执行轨迹"| DATA
    MARKET -. "拉取区间计量数据" .-> DATA
```

---

## 2. 五条端到端核心数据与控制流

### 流 1：遥测上行采集与存储流（Telemetry Uplink）
```mermaid
sequenceDiagram
    participant DEV as 物理设备 / 第三方平台
    participant CONN as Connect 连接层
    participant CODEC as Thin Codec 编解码
    participant DIST as Distribute 多出口
    participant DH as 时序数据中心
    participant CALC as 声明式计算引擎

    DEV->>CONN: 发送原始字节 / 批量 JSON
    CONN->>CODEC: preprocess 快速预检与通道绑定
    CODEC->>CODEC: FrameCodec + UplinkRouteRegistry 解码
    CODEC->>DIST: 标准消息 (Property / Event)
    par 主遥测链路
        DIST->>DH: 按 StorageConfig 4元组路由落库
        DH->>DH: 写入字段级 LWW 热缓存
        DH-->>CALC: 增量变更流
        CALC->>CALC: 动态订阅 + 双时钟触发 + DAG 级联
    and 审计轨迹链路
        DIST-->>DIST: ProcessLog Sink 独立容错写入
    end
```

### 流 2：物理控制下行闭环流（Physical Control Downlink）
```mermaid
sequenceDiagram
    participant MKT as 市场事件 / 调度员
    participant VPP as VPP 编排层
    participant DEVSVC as 设备资产与指令平面
    participant REDIS as 共享状态 + Pub/Sub
    participant ACQ as 采集与控制平面
    participant DEV as 物理设备

    MKT->>VPP: 触发出清 / 调控事件
    VPP->>VPP: 克隆剪枝事件隔离树 -> 拆解生成 DecomposedTarget
    VPP->>VPP: ExecutionGraph + deliverySemantics + 风险分级审批
    VPP->>DEVSVC: 提交已批准指令
    DEVSVC->>DEVSVC: 实例 A 校验物模型并挂起 Future
    DEVSVC->>ACQ: 下行请求 (DownlinkCommandRequest)
    ACQ->>ACQ: 5阶段流水线 + CommandChain 单设备互斥/排队
    ACQ->>DEV: 发送协议指令帧 (多步握手/重试)
    DEV-->>ACQ: 返回执行回执
    ACQ-->>DEVSVC: 异步回执路由至实例 B
    DEVSVC->>REDIS: 实例 B 写入终态并发布唤醒事件
    REDIS-->>DEVSVC: 实例 A 收到唤醒并完成 Future
    DEVSVC-->>VPP: 返回最终执行结果
```

### 流 3：声明式实时计算与历史补算流（Stream & Batch Compute）
```text
业务服务声明 CalculationTask（access.streaming + access.batch + trigger + transform + sink）
  → 准入校验（结构 → 沙箱编译 → DAG 环检测与深度限制 → 干跑预览）
  → 实时态：K8s 风格 SubscriptionReconciler 聚合订阅 → 双时钟触发 → 宽限重试 → 算子执行 → 级联重注入（限跳数）
  → 补算态：TaskRecomputeService 按时间窗口切片 → 走完全相同的 TaskRouter 与算子链 → 流式回传进度
```

### 流 4：声明式算法预测与优化流（Algorithm Orchestration）
```text
算法提供方（本地模块 / 远程 Python 或 ML 服务）注册 Descriptor 与 Manifest（含 InfoSetRule 因果边界）
  → [06 算法平台] Catalog 平面聚合与快照缓存（按 providerId 透明路由）
  → [07 VPP 编排] 按需拉取数据、按量纲归一化为统一 TimePoint 序列
  → [06 算法平台] Runtime 平面通过同构 OpenAPI 调用训练 / 异步训练 / 预测 / 优化求解
  → 不可行优化路径零开销触发约束拆解诊断；结果按标准单元策略写回 [04 数据中心]
```

### 流 5：市场事件到结算闭环流（VPP Market-to-Settlement）
```text
市场规则模板（MarketConfiguration：树模板 + AbilityType + 流程时间窗 + 算法绑定）
  → 事件触发（邀约 / 申报 / 出清）→ 深拷贝并剪枝主拓扑树，打上 OLD_NODE_ID 血缘指针
  → 按 AbilityType 寻址对应层级节点执行拆解（平均 / 利润最大化求解器）
  → 生成显式 DecomposedTarget → 走流 2 执行物理调控
  → 实测曲线与基线/出清曲线对比评估 → 按考核规则计算偏差惩罚 → 进入结算中心生成 DRAFT/CONFIRMED 账单
```

---

## 3. 严格的域职责边界矩阵

| 子系统域 | 核心职责（Owns） | 明确不拥有（Does NOT Own） | 主要协作模式 |
| :--- | :--- | :--- | :--- |
| **01 · 采集与控制平面** | 连接账本、传输生命周期、协议编解码、指令链互斥/排队/重试、交换轨迹、多出口分发 | 完整设备档案、业务物模型语义、历史时序长期存储、告警规则 | 接收上游瘦投影推送；多出口发布标准消息；独立 API 对外暴露目录与指令入口 |
| **02 · 语义元数据 & Schema Hub** | 封闭原语（类型/量纲/换算）、开放对象定义与合并代数、统一 `Definition→Instance→Node` 动态表与版本快照、多视角树拓扑 | 物理设备状态、实时遥测曲线、商业合同审批流、统计汇总业务计算 | 静态原语经 Starter/SDK 嵌入；动态结构提供统一 RPC/REST；用外部指针引用业务对象 |
| **03 · 设备资产与指令平面** | 设备模板与实例极简内核、平行切面档案、接入拓扑多态、资产与计算/存储的绑定关系、分布式指令编排与异步转同步 | 底层协议字节解析、连接池、公式/告警执行引擎、时序存储引擎实现 | 继承元数据对象契约；向采集推送瘦投影；按 ID 绑定数据中心与计算中心任务 |
| **04 · 时序数据中心** | `StorageConfig` 聚合根、物理引擎与行/列分表路由、统一查询 DSL 与插值、字段级 LWW 热缓存、动态 MQ 入库与数据修复 | 业务语义计算、设备台账关系、告警判定规则、协议报文解析 | 配置先行注册契约；统一读写 API + 变更订阅推送 |
| **05 · 声明式计算引擎** | 计算任务注册、依赖 DAG、动态订阅调谐、双时钟触发、宽限重试、毒丸与迟滞背压、沙箱表达式执行、切片补算 | 资产主数据、设备与任务绑定关系、复杂机器学习训练、物理控制指令编排 | 通过稳定 `(identityCode, subjectKey)` 解耦资产；流批双源接入数据中心 |
| **06 · 声明式算法平台** | 算法目录聚合、统一运行时路由、同构 OpenAPI 外部引擎契约、模型生命周期与隔离、因果规则声明、优化约束与不可行诊断 | 业务编排调度、跨层聚合拉数逻辑、前端业务流程、长期业务台账 | 双平面分离（Catalog / Runtime）；外部引擎纯配置热接入；宽表异构模型显式旁路 |
| **07 · VPP 与场景编排** | 市场配置、业务拓扑能力绑定、事件隔离树、统一预测编排、目标拆解、`DecomposedTarget`、DAG 指令图、风险评分与审批、评估考核 | 底层协议帧格式、具体存储分表、通用计费账期状态机、单个算法的内部公式实现 | 按 `AbilityType` 寻址；通过 4 层指令防火墙连接设备/采集；经策略注册表扩展场景 |
| **08 · 市场 / 计价 / 结算 / 量测** | 区域交易中心协议隔离与多路转发、无状态条件集计价引擎、账期状态机、不可变账单、公式参数绑定 DAG、去中间件化双轨量测中心 | 业务主体主数据、现场设备控制、复杂流式衍生计算 | Hub-and-Spoke 转发；反向 SPI 向业务域拉取计费主体与区间事实数据；跨安全区单向同步 |
