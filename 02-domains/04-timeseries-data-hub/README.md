# 04 · 配置驱动的统一时序数据中心（Time-Series Data Hub）

> **核心定位**：以 **`StorageConfig`（存储配置聚合根）** 为唯一契约入口，彻底抽象所有时序数据的写入、查询、更新、删除、重采样插值、热缓存与异步入库，让上层业务永远无需感知底层时序引擎、物理表名与分表策略。

---

## 1. 核心理念：配置即契约（Configuration-First）

传统时序接入方式往往让业务服务直接拼表名、选数据库驱动、写分表逻辑，导致一旦更换底层存储（如文档库 ↔ 关系库 ↔ 专用时序库）或调整行/列存储布局，就要改动十几个上游服务。

在本蓝图中，所有操作都围绕唯一的契约聚合根展开：
1. **一次性注册**：业务域注册 `(StorageConfig, ObjectMetadata, DataHubPolicy)`，获得全局唯一的 `storageConfigId`；
2. **契约化调用**：后续所有读写删查、历史修复、异步消息入库与变更订阅，**仅传 `storageConfigId` 与标准业务坐标**。

---

## 2. 双轴正交配置与 4 元组 O(1) 路由矩阵

```mermaid
erDiagram
    StorageConfig ||--|| ObjectMetadata : "binds schema"
    StorageConfig ||--|| StorePolicy : "4-tuple routing"
    StorageConfig ||--o| SaveChannelPolicy : "async MQ ingest"
    StorageConfig ||--o{ DataSubscribeConfig : "change push"
    StorePolicy ||--|| SubTableStrategy : "resolves shard table"
```

### 2.1 实例级正交解耦

在部署实例级别，将两个独立决策彻底解耦：
- **底层时序引擎轴**：单实例激活一种时序后端（如 MongoDB / PostgreSQL / TDengine 等），通过条件自动装配加载；
- **策略元数据存储轴**：配置与订阅元数据独立选择持久化方式（数据库 或 本地配置文件），可自由组合（例如：专用时序库 + 本地 JSON 声明式配置目录）。
- 启动期与注册期强制校验业务策略与当前激活后端的一致性，不支持的能力快速失败（Fail-Fast），绝不静默降级。

### 2.2 业务级策略组合（`DataHubPolicy`）

- **`StorePolicy`**：由 4 元组 `(engine, storeMode [ROW|COLUMN], subTablePolicy [NONE|DAY|MONTH|YEAR], isTimeSeries)` 构成；
- **`SaveChannelPolicy`**：绑定异步消息入库通道（Topic、并发度、锚定 `storageConfigId`）；
- **`CachePolicy` & `ArchivePolicy`**：热缓存与冷归档策略扩展槽位。

### 2.3 启动期 O(1) 处理器路由矩阵

持久化操作拆分为 5 个正交接口：`DDL`、`Save`、`Query`、`Modify`、`Remove`。每个实现自声明支持的 `StorePolicy` 集合。系统启动时将其索引为以 `"engine:storeMode:subTablePolicy:timeSeries"` 为键的内存映射表，运行时实现 **O(1) 无分支精准分派**；同时由正交的 `SubTableStrategy` 统一计算物理表名（结合要素类型：`PROPERTY` / `EVENT` / `FUNCTION_LOG`）。

### 2.4 行存 vs. 列存的物理权衡

| 模式 | 物理布局 | 优势 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **行存（ROW）** | `(ts, businessId, businessType, col1, col2, ...)` | 整对象读取与多列聚合极快 | 固定宽指标、采集帧完整上报（如电表/逆变器常规遥测） |
| **列存（COLUMN）** | `(ts, businessId, businessType, key, value)` | 稀疏/动态 Schema 零空值浪费，高并发局部更新友好 | 高度异构指标、单点异步补传、频繁新增测点 |

---

## 3. 统一查询 DSL、阶段化责任链与插值分发

### 3.1 可组合查询 DSL

拒绝为每种查询场景堆砌爆炸式方法签名。统一定义 5 类基础查询请求（`Standard` / `Latest` / `Page` / `Count` / `GroupAggregation`），并按需挂载模块化 **`QueryComponent`**：
- 时间与值谓词（精确时刻、多时刻列表、时间区间、值过滤）；
- `InterpolationComponent`（重采样与插值）；
- `SortLimitComponent`（排序截断）；
- `PaginationComponent`（分页）；
- `AggregationComponent`（分组聚合）。

### 3.2 阶段排序的查询责任链（`QueryChainFactory`）

处理器自注册 `(QueryType, HandlerType, Stage)`，运行时动态编排成有序链条，例如：

```mermaid
flowchart LR
    subgraph LATEST["最新值查询链"]
        L1["1 · Cache<br/>字段级 LWW 热缓存"] --> L2["2 · SubTable<br/>分表定位"] --> L3["3 · DirectQuery<br/>仅补查缺失字段"] --> L4["4 · PostConvert<br/>量纲与类型转换"]
    end

    subgraph RANGE["区间曲线查询链"]
        R1["1 · SubTable<br/>多表路由"] --> R2["2 · DirectQuery<br/>后端原生读取"] --> R3["3 · Interpolation<br/>统一时间网格对齐"] --> R4["4 · PostConvert<br/>标准格式输出"]
    end
```

### 3.3 跨后端统一重采样与插值

`QueryInterpolationDispatcher` 在统一查询链中提供与底层引擎无关的时间对齐语义：
- `ORIGINAL`（原始点）
- `NON_COMPLEMENTARY`（仅对齐、不补值）
- `CLOSEST_BEFORE`（前向填充 / 阶跃保持）
- `CLOSEST_AFTER`（后向填充）
- `CLOSEST`（最近邻）
- `LINEAR_INTERPOLATION`（线性插值）

同时通过能力门控禁止在分页/计数等不兼容查询上启用插值。

---

## 4. 热路径核心护栏：字段级 LWW + 负缓存短路

```mermaid
flowchart TD
    subgraph READ["读取最新值路径"]
        RQ["请求 (businessId, fields)"] --> RC{"查询字段级热缓存"}
        RC -->|"全部命中 (complete=true)"| RET["直接返回 (短路数据库)"]
        RC -->|"部分未命中"| DBQ["仅回源查询缺失的 (bizId, col)"]
        DBQ --> BF["真实值回填缓存; 仍缺失项写负缓存"]
        BF --> RET
    end

    subgraph WRITE["写入合并策略 (LatestFieldMergePolicy)"]
        NW["新到字段值 (candidate.ts)"] --> CHK{"比较现有缓存条目"}
        CHK -->|"新=真实, 旧=负缓存"| OVER["覆盖为真实值"]
        CHK -->|"新=负缓存, 旧=真实"| KEEP["忽略 (禁止负缓存覆盖真实值)"]
        CHK -->|"同类型条目"| TS{"candidate.ts >= existing.ts?"}
        TS -->|"是"| OVER
        TS -->|"否 (乱序迟到)"| KEEP
    end
```

在物联网最新值查询场景中，常见三大痛点：**部分字段上报冲刷其他字段**、**网络乱序迟到包覆盖新值**、**不存在/稀疏测点反复穿透数据库**。

**解法：字段级 LWW（Last-Write-Wins）合并策略 + 负缓存短路**：
- **写入合并原则**：
  1. 真实值永远覆盖负缓存占位；
  2. 负缓存占位永远不得覆盖已有真实值；
  3. 同类型条目按 `candidate.ts >= existing.ts` 胜出，杜绝乱序旧包覆盖新值。
- **批量读取短路**：一次多设备/多指标读取返回 `(complete, hits, unknownColumnsByBiz)`：
  - 若 `complete == true`，**完全跳过数据库查询**；
  - 否则仅将未命中的 `(businessId, column)` 精准回源，并将仍缺失的字段写入负缓存。

---

## 5. 写入管线、动态 MQ 接入与数据自愈

```mermaid
flowchart LR
    IN["API / 动态 MQ 批量入库"] --> VAL["校验并加载 StorageConfig"]
    VAL --> FLT["按 ObjectMetadata 过滤非法列"]
    FLT --> ROUTE["4元组 O(1) 处理器路由"]
    ROUTE --> GRP["按目标分表分组批量落库"]
    GRP --> LWW["更新字段级 LWW 热缓存"]
    GRP --> PUSH["触发 DataSubscribeConfig 变更推送"]
```

- **标准化写入管线**：校验 → 加载配置契约 → 按 `ObjectMetadata` 过滤字段（防止脏列污染） → 按目标分表分组批量落库 → 触发独立的变更订阅通道（如消息队列推送）。
- **动态消息监听生命周期**：按已注册的 `SaveChannelPolicy` 运行期动态创建、启停批量确认（batch-ack）消费容器，并配备可选的死信队列（DLQ）自动持久化毒丸消息以便重放审计。
- **内建运维级时序数据修复**：
  - 历史窗口覆盖修复（用于补采重灌）；
  - 可插拔数值异常修复策略（均值、随机扰动、增量平滑等）。
- **多态类型信封（Type-Tagged Envelope）**：对类似“枚举值 vs. 自定义对象”在文档库反序列化丢失类型的问题，采用 `_type + _data` 信封封装并保留向后兼容读取回退。

---

## 6. 显式权衡与 Wave 2 预告

- **单实例单活跃后端**：大幅降低运维复杂度与事务心智负担；若需同时运营多种引擎（如冷热跨库），通过独立部署多实例在接入路由层隔离。
- **显式能力声明优于静默模拟**：非默认后端对暂未支持的复杂聚合或分页直接抛出不支持异常，避免悄无声息的性能灾难或语义偏差。
- **适度架构延伸**：在特定规模（如 10 万~20 万点区域电网）下，我们进一步总结了**“去中间件化量测标准化中心”**实战经验——如何用设备宽表 + 测点窄表双轨校验、遥信三段式心跳、物理表号隔离换表与 8-bit 质量位图精简整个技术栈（详见 [08-market-pricing-settle 第 4 节](../08-market-pricing-settle/README.md#4-去中间件化的电网量测标准化中心)）。
