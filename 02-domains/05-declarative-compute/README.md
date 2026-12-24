# 05 · 声明式流批一体计算引擎（Declarative Compute Engine）

> **核心定位**：贯彻 **“一切皆 Task，一切能力皆 4 阶段正交算子组合”** 的自顶向下声明式范式，将公式计算、阈值告警、统计聚合、连通性推断与事件发射统一收口到同一套高可靠执行骨架中，并使实时流计算与历史切片补算共享同一路由与算子路径。

---

## 1. 为什么用“声明式任务”统一公式、告警与状态推断？

在能源平台早期，常见的反模式是“公式一个服务、告警一个规则引擎、在线离线一个定时脚本、统计汇总又是一个批任务”。这不仅造成四套数据接入与缓存分裂，还会引发严重的性能瓶颈（例如独立告警服务每收到一条消息都要查库拉规则并现场启动脚本引擎）。

关于将独立告警引擎合并入本引擎的完整决策与收益分析，见 [ADR-004](../../03-adr/ADR-004-unify-alarms-into-declarative-compute.md)。

---

## 2. 四阶段正交声明原语（`CalculationTask`）

```mermaid
erDiagram
    CalculationTask ||--|{ ParamDataSource : "declares inputs"
    ParamDataSource ||--o| StreamingAccess : "real-time source"
    ParamDataSource ||--o| BatchAccess : "backfill source"
    CalculationTask ||--|| TriggerPolicy : "decouples trigger"
    CalculationTask ||--|| TransformOperator : "stateless transform"
    CalculationTask ||--|{ SinkConfig : "multi-sink output"
    CalculationTask ||--o{ TaskDependencyEdge : "auto-derived DAG"
```

上层业务无需编写管道代码，只需向计算引擎注册一份可序列化的任务蓝图：

```text
CalculationTask = Identity + Source[] (流批双契约) + Trigger + Transform + Sink[]
```

1. **标识与外部绑定缝隙（Identity & Binding Seam）**
   - `taskId`（执行期唯一真相）+ 自然幂等键 `registrationKey`（支持 upsert）+ `taskKind`（`FORMULA` / `CONDITION` / `STAT` / `CONNECTIVITY` / `EVENT_EMIT` / `GENERIC`）。
   - **稳定坐标解耦**：仅认 `(identityCode, subjectKey)`，引擎内部**不持有任何设备或资产主表**；资产与任务的绑定关系归属上游设备服务维护。
2. **输入与流批双访问契约（Dual-Mode Data Sourcing）**
   - 每个输入变量声明别名、源坐标、读时线性校准 `(raw + offset) × magnification`、元数据契约，以及**双访问配置**：
     - `access.streaming`：实时消息订阅描述符（接入器 ID、Topic 模式、消费组后缀、并发覆写）；
     - `access.batch`：批量历史数据源（锚定时序数据中心配置），支撑历史回溯与补算复跑。
   - 同时声明对齐策略（`LATEST` / `INITIAL` / `INTERVAL_LIST` / `SMOOTH_INITIAL`）。
3. **触发策略（Trigger Policy）**
   - **显式解耦“取数触发”与“计算触发”**。
   - 支持 4 类触发模式：物联网数据到达（`IOT_TRANSMIT`）、周期分桶调度（`REGULAR_TIME`）、距上次上报超时（`ELAPSED_SINCE_LAST_DATA`）、设备生命周期事件（`DEVICE_EVENT`）。
4. **无状态转换算子（Transform）**
   - 公式（沙箱表达式 / 透传缩放）、条件规则树（结构化条件组自动翻译为表达式，支持复用告警模板）、统计聚合、连通性状态机。
   - **铁律**：所有 `Source` / `Transform` / `Sink` 算子必须**无状态**，单次执行上下文通过参数注入，严禁在算子实例中保存可变状态。
5. **多态出口（Sink）**
   - 统一通过 `OperatorRegistry` 解析：时序数据中心、消息队列、告警记录库、设备事件/指令发射器或组合出口。

---

## 3. 五层架构与核心执行链路

```mermaid
flowchart TB
    REG["准入与注册层<br/>结构校验 → 沙箱编译 → DAG 环/深度检测 → 干跑预览"]
    REC["动态订阅调谐器（K8s Reconciliation Loop）<br/>按 RUNNING 任务聚合去重 SubscriptionUnit"]
    ING["Ingress 与双时钟触发<br/>到达墙钟（心跳） vs 采样事件钟（属性超时）"]
    GRACE["宽限延迟重试队列<br/>Redis ZSET + 原子抢占（应对迟到数据）"]
    FAN["有界多通道隔离扇出<br/>FORMULA | ALARM | CONNECTIVITY<br/>80%/50% 迟滞背压 · 毒丸进 DLQ"]
    EXEC["4阶段无状态算子执行 + 级联重注入（限跳数）"]
    BACK["历史补算 TaskRecomputeService<br/>时间切片 → 复用同一 TaskRouter → 流式进度"]

    REG --> REC --> ING --> FAN --> EXEC
    ING -->|"缺迟到输入"| GRACE --> FAN
    EXEC -. "衍生测点下游依赖" .-> ING
    BACK -->|"相同路由与算子"| EXEC
```

---

## 4. 任务依赖 DAG 与流批一体历史补算

### 4.1 自动依赖推导与防死循环保护
- 引擎通过匹配任务的**输出 `(subjectId, subjectKey)`** 与其他任务的**输入坐标**，自动构建生产者 → 消费者有向无环图（显式忽略 `output == input` 的自引用，该情形代表读取同测点原始遥测）。
- **注册期护栏**：强执行环路检测（Cycle Detection）、最大依赖深度限制与 Kahn 拓扑排序。
- **运行期护栏**：衍生公式输出若存在下游依赖，经重注入器重新进入触发总线，并携带**跳数计数器（`maxHop`，如 16）**作为运行时死循环断路器。

### 4.2 同一条路径的历史补算复跑

```mermaid
sequenceDiagram
    participant CALLER as 运维 / 上游服务
    participant RECOMP as TaskRecomputeService
    participant ROUTER as 统一 TaskRouter
    participant OP as 无状态 4阶段算子
    participant DH as 时序数据中心
    participant REINJ as 级联重注入器

    CALLER->>RECOMP: 发起历史补算 [start, end]
    RECOMP->>RECOMP: 校验全部输入已声明 access.batch
    loop 按任务周期切片时间窗口
        RECOMP->>ROUTER: 派发切片 (附带窗口头信息)
        ROUTER->>DH: 按批源读取切片输入
        ROUTER->>OP: 执行与实时流完全相同的算子链
        OP->>DH: 写回衍生计算结果
        opt 存在下游依赖任务
            OP->>REINJ: 检查 hop < maxHop
            REINJ-->>ROUTER: 触发下游重算 (防死循环断路)
        end
        RECOMP-->>CALLER: 流式回传切片进度 (StreamObserver)
    end
```

- 补算前校验所有输入均已声明 `access.batch`；
- 按任务的周期粒度（或出口存储粒度）将 `[start, end]` 切分为有序时间窗；
- 将每个切片送入**与实时流完全相同的 `TaskRouter` 与算子链**，并附带切片窗口头信息；
- 支持同步调用与**流式异步进度回传**（按切片汇报完成/失败状态），彻底杜绝“实时一套公式、补算另一套脚本”的口径漂移。

---

## 5. 工业级生产护栏（最值得抄走的 6 个工程细节）

### 5.1 K8s 风格动态订阅调谐（`SubscriptionReconciler`）
拒绝写死全局 Kafka 监听器扫描全量消息。引擎维护声明式调谐循环，将所有运行中任务的 `access.streaming` 聚合去重为 `SubscriptionUnit(accessorId, topicPattern, groupId)`：
- **防分区饥饿**：对消费组名追加 `topicPattern` 的确定性哈希摘要（`baseGroup-p{digest}`），彻底避免异构正则订阅混用同一消费组导致的分区分配饥饿；
- **增量调谐**：支持单任务级 `reconcile(taskId)` / `releaseForTask(taskId)`，避免批量启停时触发全局监听器震荡重启。

### 5.2 双时钟分离（Dual-Clock Separation）
- **连通性心跳**：严格采用**到达墙钟（Arrival Wall Clock）**；
- **属性超时告警**：严格采用**采样事件钟（Sample/Event Clock）**。
- **解决的痛点**：网络中断恢复后的历史数据补传携带旧时间戳，若共用采样时钟会瞬间误触发“上线 → 立即超时掉线”的震荡风暴。

### 5.3 周期分桶原子抢占
对 `REGULAR_TIME` 定时任务使用原子槽位标记（如并发映射的 `compute` 语义），确保同一时间桶在并发触发器心跳下**至多派发一次**。

### 5.4 迟到数据宽限窗口（Grace Retry Queue）
周期公式触发前预检所有 `LATEST` 输入在回溯窗口内是否齐备。若缺字段，不立即报错也不永久阻塞，而是推入**延迟有序集合重试队列**：
- 多实例通过原子 `ZREM` 抢占到期任务；
- 超过最大重试次数后携带兜底默认值强制派发，确保整条流水线**永不卡死**。

### 5.5 毒丸隔离 vs. 迟滞水位背压

```mermaid
flowchart TD
    MSG["拉取到输入消息"] --> PARSE{"反序列化与类型校验"}
    PARSE -->|"畸形 / 毒丸消息"| DLQ["写入 DLQ 死信库"] --> ACK1["立即 ACK (防分区卡死)"]
    PARSE -->|"正常消息"| LATE{"周期公式是否缺迟到输入?"}
    LATE -->|"缺且未超重试次数"| ZSET["推入 Redis ZSET 宽限延迟队列"] --> CLAIM["多实例原子 ZREM 到期抢占"]
    LATE -->|"超重试次数"| FALLBACK["携兜底默认值强制派发"]
    LATE -->|"齐备 / 非周期任务"| LANE{"投递至有界隔离通道"}
    CLAIM --> LANE
    FALLBACK --> LANE
    LANE -->|"通道未满"| EXEC["执行算子并 ACK"]
    LANE -->|"达高水位 (80%)"| PAUSE["绝不 ACK / 绝不进 DLQ -> NACK 并暂停消费容器"]
    PAUSE --> POLL["独立定时轮询器监控水位"]
    POLL -->|"回落低水位 (50%)"| RESUME["自动恢复消费容器"]
```

严格区分两类截然不同的故障，采取相反的 ACK 策略：

| 故障类型 | 判定特征 | 正确动作 | 原因 |
| :--- | :--- | :--- | :--- |
| **毒丸消息（Poison Pill）** | 格式损坏、非法类型、反序列化失败 | 写入死信队列（DLQ）+ **立即 ACK** | 防止单条脏消息永久阻塞整个分区 |
| **下游饱和（Backpressure）** | 扇出队列达到高水位（如 80%） | **绝不 ACK、绝不进 DLQ**，执行 NACK 并**暂停消费容器** | 保数据不丢；由独立定时轮询器在水位回落至低水位（如 50%）时自动恢复（因为已暂停的监听器不再收到回调） |

### 5.6 沙箱表达式与单一飞行缓存（Single-Flight Cache）
- **准入前沙箱编译**：独立表达式引擎实例禁用类实例化、模块加载、静态字段/方法反射，限制最大循环次数，并仅暴露白名单数学与集合函数。
- **单一飞行缓存加载**：冷启动未命中时使用 `SETNX` 互斥锁防止并发击穿数据库；网络超时等瞬态异常降级直读库，而数据结构错误（如 `WRONGTYPE`）**显式报错**，绝不伪装成缓存未命中；**绝不用陈旧缓存替代实时遥测参与计算**。

---

## 6. 诚实的架构权衡

- **至少一次（At-Least-Once）扇出语义**：多通道隔离扇出中任一通道拒收都会触发整条消息 NACK 重放，因此其他已接受通道可能重复收到同一记录——架构选择依赖**下游幂等性**，而非引入沉重的分布式事务（2PC/Outbox）。
- **条件告警边沿恢复**：对于 `true → false` 的自动恢复事件，需显式建模边沿检测状态机，避免漏发或重复发恢复信号。
- **跨服务协同发布窗口**：任务注册定义与资产绑定分属计算服务与设备服务，涉及契约破坏性变更时需安排协同发布窗口。
