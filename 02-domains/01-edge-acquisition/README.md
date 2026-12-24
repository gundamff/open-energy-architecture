# 01 · 南向采集与控制平面（Edge Acquisition & Control）

> **核心定位**：面向海量异构能源设备与第三方平台的统一协议无关接入与控制平面。贯彻 **“稳核活边（Stable Core, Mutable Edges）”** 哲学，将采集分解为统一流水线，并将编码/解码拆分为完全独立、可组合、可脱离服务端独立嵌入的插件层。

---

## 1. 为什么需要重新设计采集层？

能源现场的接入形态极度碎片化：TCP/MQTT 直连、集中器/网关透传、工业二进制规约、第三方云端 HTTP 轮询与推送并存。早期常见的“按协议/通道拆分独立采集服务”模式会迅速引发三类问题：
1. **骨架重复**：连接管理、设备鉴权、超时重试、日志追踪、出口分发在每个服务里各写一套。
2. **协议耦合**：字节帧解析与业务框架、消息队列、数据库甚至设备管理 RPC 缠绕在一起，无法复用或单测。
3. **控制脆弱**：被动上报与主动轮询割裂，多步握手协议（如鉴权 → 读数 → 分帧确认）散落在异步回调里，极难排查。

---

## 2. 五层“稳核活边”参考架构

将变化最频繁的 4 个维度推到外围，中央编排骨架保持不可变：

```mermaid
flowchart LR
    subgraph EDGE_IN["外围 · 触发与连接"]
        TRIG["Trigger 层<br/>MQ / API / Cron / RPC"]
        CONN["Connect 层<br/>TCP / MQTT / HTTP<br/>仅负责纯字节收发"]
    end

    subgraph CODEC["独立 · 编解码层"]
        DEC["Decoder<br/>preprocess → decode → postprocess"]
        ENC["Encoder<br/>preEncode → encode → postEncode"]
    end

    subgraph CORE["不可变核心编排骨架"]
        CM["ConnectionManager<br/>会话绑定与上下文"]
        CMD["CommandExecutionService<br/>5阶段下行流水线"]
        CHAIN["CommandChainManager<br/>3档状态机 / 互斥 / FIFO"]
    end

    subgraph EDGE_OUT["外围 · 多出口分发"]
        DIST_DATA["Telemetry Sink<br/>实时流 / 归档"]
        DIST_LOG["ProcessLog Sink<br/>报文轨迹 / 审计"]
    end

    CONN --> CM --> DEC --> DIST_DATA
    TRIG --> CMD --> CHAIN --> ENC --> CONN
    CM -. "交换轨迹" .-> DIST_LOG
    CHAIN -. "步级轨迹" .-> DIST_LOG
```

1. **Connect 层（连接层）**：纯粹的传输机械（Socket / Broker / HTTP 客户端与服务端生命周期及原始字节 I/O）。同一传输类型可通过能力匹配（`supports(config)`）区分角色（如 TCP 入站服务端 vs. TCP 出站主站客户端）。
2. **Codec 层（协议/编解码层）**：在原始字节流与平台标准消息（属性上报、事件上报、指令调用、响应回执）之间做双向翻译。
3. **Core 层（核心编排层）**：冻结不变的执行脊柱——启动装配、连接会话管理、统一指令执行、5 阶段下行流水线、多步指令链状态机与极简运行投影查找。
4. **Trigger 层（触发层）**：消息队列、Web API、定时调度、RPC 流等所有下行入口，统一归一化为标准的 `DownlinkCommandRequest` 后进入核心层。
5. **Distribute 层（分发层）**：可组合的多出口扇出，将**遥测业务结果**与**协议执行过程日志**拆为两条独立 SPI 通道。

---

## 3. 独立可组合的编解码层（Thin Codec SDK）

### 3.1 读写分离与生命周期钩子

`DeviceMessageCodec` 由两个正交接口组合而成，而不是一个动辄上千行的单体 `switch` 类：

- **上行解码器（`DeviceMessageDecoder`）**：
  1. `preprocess(rawData, ctx)`：快速提取路由元数据（如设备标识、帧完整性预检），**避免全量解析即可完成 TCP 通道绑定**；
  2. `decode(ctx)`：解码为标准领域消息集合；
  3. `postprocess(messages, ctx)`：回填连接绑定、补充上下文元数据。
- **下行编码器（`DeviceMessageEncoder`）**：
  1. `preEncode(msg, ctx)`：参数校验与预处理（允许短路终止）；
  2. `encode(msg, ctx)`：编码为线上载荷；
  3. `postEncode(encoded, msg, ctx)`：追加校验和、帧头尾封装与审计钩子。

### 3.2 三件套薄编解码分解（Thin Codec）

```mermaid
classDiagram
    class DeviceMessageCodec {
        <<interface>>
    }
    class DeviceMessageDecoder {
        <<interface>>
        +preprocess(rawData, ctx)
        +decode(ctx)
        +postprocess(messages, ctx)
    }
    class DeviceMessageEncoder {
        <<interface>>
        +preEncode(msg, ctx)
        +encode(msg, ctx)
        +postEncode(encoded, msg, ctx)
    }
    class AbstractThinDeviceMessageCodec~P~ {
        <<abstract>>
    }
    class ProtocolFrameCodec~P~ {
        <<interface>>
        +decodeFrames(raw)
        +encodeFrame(pdu)
    }
    class UplinkRouteRegistry~P~ {
        +dispatch(pdu, ctx)
    }
    class DownlinkCommandHandler {
        <<interface>>
        +supports(commandTag)
        +buildCommandSteps(req)
        +encodeStep(step, req, state)
    }

    DeviceMessageCodec --|> DeviceMessageDecoder
    DeviceMessageCodec --|> DeviceMessageEncoder
    AbstractThinDeviceMessageCodec~P~ ..|> DeviceMessageCodec
    AbstractThinDeviceMessageCodec~P~ o-- ProtocolFrameCodec~P~
    AbstractThinDeviceMessageCodec~P~ o-- UplinkRouteRegistry~P~
    AbstractThinDeviceMessageCodec~P~ o-- DownlinkCommandHandler
```

针对复杂的工业规约，进一步将单体编解码器拆解为 3 个可自由组合的构件：
1. **`ProtocolFrameCodec<P>`**：纯无状态的字节流帧编解码（`byte[] ↔ PDU`），零外部框架依赖，最易进行单元测试与离线回放。
2. **`UplinkRouteRegistry<P>` + `UplinkHandler`**：按消息类型/功能码/APDU 注册独立处理器，并支持通过声明式路由清单（YAML）装配，新增报文类型只需追加一个 handler。
3. **`AbstractThinDeviceMessageCodec<P>`**：极薄外壳——上行串联 `FrameCodec → UplinkRouteRegistry`，下行按指令路由给独立的 `DownlinkCommandHandler` 插件。

### 3.3 零基础设施污染的独立嵌入边界

建立严格的无环依赖分层：
```text
model  ←  connect-api  ←  protocol-api  ←  protocol-* (各具体协议插件)
```
- `connect-api` 与 `protocol-api` **零传递依赖**核心服务端、RPC、MQ、缓存或特定网络框架；
- 编解码器运行所需的回调（设备状态通知、身份缓存查询、交换步骤记录）通过窄端口接口反转注入；
- **收益**：任何一个协议插件 JAR 都可以直接被外部系统独立嵌入，作为纯“字节进 / 标准对象出”的编解码库使用。

---

## 4. 主被动采集的统一建模

架构上拒绝为“被动推流”和“主动轮询”维护两套管道，而是让二者最终收敛到**同一条标准消息与分发管线**：

```mermaid
flowchart LR
    subgraph PASSIVE["路径 A · 被动推流"]
        P_DEV["TCP / MQTT / 被动 HTTP 批量入口"]
        P_CM["ConnectionManager 会话上下文"]
        P_DEV --> P_CM
    end

    subgraph ACTIVE["路径 B · 主动轮询 (一等下行指令)"]
        A_CRON["Cron 定时器按连接枚举设备"]
        A_CMD["CommandExecutionService"]
        A_INLINE["INLINE 多步链 (Token -> 拉取数据)"]
        A_CRON --> A_CMD --> A_INLINE
    end

    DEC["统一上行解码器 (DeviceMessageDecoder)"]
    MSG["标准消息 (Property / Event)"]
    DIST["多出口隔离分发 (Distribute)"]

    P_CM --> DEC
    A_INLINE -->|"响应直接喂回"| DEC
    DEC --> MSG --> DIST
```

### 路径 A：被动推流（TCP Server / MQTT / 被动 HTTP）
- 设备/第三方平台主动发送 → `ConnectionManager` → `Codec` 解码 → 标准消息 → 多出口 `Distribute`。
- **标准化被动 HTTP 批量入口范式**：
  - 鉴权采用失败关闭（fail-closed `401`）；
  - 严格区分**结构级错误**（整批 `400`）与**单设备数据级错误**（HTTP `200` 内返回 `accepted`/`rejected` 部分容错计数）；
  - 通过可选的毫秒级时间戳字段 `ts` 统一承载**实时上报与历史补传**，无需拆出两套接口。

### 路径 B：主动轮询（出站 HTTP / 出站 TCP 主站）
- **关键抽象**：将主动轮询建模为一条**一等下行指令**！
- 定时器按连接范围枚举目标设备 → 走统一 `CommandExecutionService` 与 5 阶段下行流水线 → 在指令链中使用 `INLINE` 步骤模式执行同步 HTTP 拉取（例如：`获取 Token → 拉取业务数据`） → 直接将响应体喂回统一上行解码器 → 进入同一套多出口 `Distribute`。
- 连通性状态不依赖 TCP 断连事件，而是基于连续轮询失败次数做统计推断。

---

## 5. 不可变 5 阶段下行流水线与 3 档指令链状态机

### 5.1 固定骨架：`preEncode → encode → postEncode → route → send`

核心层以不可变流水线强制执行 5 个阶段，并将**拓扑寻址（`DownlinkRouter`）**从编码和底层字节发送（`DownlinkTransport`）中彻底剥离：
- 直连设备使用透传路由器；
- 网关/集中器子设备使用拓扑路由器补充父网关寻址，协议编码器无需关心物理组网方式。

### 5.2 透明的多步交互：3 档渐进式 `CommandChain`

对于需要多轮握手的协议，协议开发者只需按复杂度选择对应档位，**互斥、排队与重试全部由核心层统一兜底**：

| 档位 | 适用场景 | 开发者只需提供 |
| :--- | :--- | :--- |
| **Tier 1 · 单步** | 简单设点 / 一次性查询 | `encode()` |
| **Tier 2 · 线性链** | 固定顺序多步（如 Token 获取 → 数据拉取） | 步骤描述符列表（超时、重试、`SEND` / `INLINE`）+ `encodeStep()` |
| **Tier 3 · 状态机** | 条件分支 / 多帧循环确认 / 动态翻页 | `buildCommandSteps()` 动态推进逻辑 |

核心 `CommandChainManager` 透明保障：

```mermaid
stateDiagram-v2
    state "排队等待 (QUEUED)" as QUEUED
    state "已获设备互斥锁 (MUTEX_ACQUIRED)" as MUTEX_ACQUIRED
    state "发送/执行当前步 (STEP_DISPATCHING)" as STEP_DISPATCHING
    state "等待设备回执 (AWAITING_RESPONSE)" as AWAITING_RESPONSE
    state "步级重试 (RETRYING)" as RETRYING
    state "推进下一步 (NEXT_STEP)" as NEXT_STEP
    state "执行完成 (COMPLETED)" as COMPLETED
    state "执行失败 (FAILED)" as FAILED

    [*] --> QUEUED : 提交指令
    QUEUED --> MUTEX_ACQUIRED : FIFO 轮到当前指令
    MUTEX_ACQUIRED --> STEP_DISPATCHING : 取当前步骤
    STEP_DISPATCHING --> AWAITING_RESPONSE : SEND 异步发出
    STEP_DISPATCHING --> NEXT_STEP : INLINE 同步成功
    STEP_DISPATCHING --> RETRYING : INLINE 超时或临时失败
    AWAITING_RESPONSE --> NEXT_STEP : 收到有效响应
    AWAITING_RESPONSE --> RETRYING : 等待超时
    RETRYING --> STEP_DISPATCHING : 未超最大重试次数
    RETRYING --> FAILED : 重试耗尽
    NEXT_STEP --> STEP_DISPATCHING : 仍有后续步骤
    NEXT_STEP --> COMPLETED : 全部步骤结束
    COMPLETED --> [*] : 释放互斥锁
    FAILED --> [*] : 释放互斥锁
```

- **单设备互斥**（避免半双工总线或网关通道冲突）与 **FIFO 指令排队**；
- **步级超时与重试**；
- **响应驱动推进**（`onResponse`）；
- **派发确认（Dispatch ACK）与异步业务完成（Completion）显式分离**，支持流式推送中间进度事件；
- **全链路脱敏交换追踪**：传入 `executionId` 即可按步骤记录脱敏后的 HTTP 往返或 TCP 十六进制帧。

---

## 6. 控制面依赖倒置与连接/协议单账本分离

```mermaid
sequenceDiagram
    participant DM as 设备管理服务 (DM)
    participant EDGE as 采集与控制平面
    participant DB as 采集自有连接账本
    participant NET as 网络监听器 (TCP/MQTT/HTTP)

    Note over DM,EDGE: 控制面依赖倒置: 采集对 DM 零编译/零热路径 RPC 依赖
    DM->>EDGE: 推送连接配置 (仅含传输参数)
    EDGE->>DB: 写入 connection_config
    DM->>EDGE: 推送瘦运行时投影 (鉴权码/标识码/测点与指令 ID)
    EDGE->>DB: 事务性 replace 映射 (fail-closed)
    EDGE->>EDGE: 校验: 已启用连接 且 至少绑定一种数据协议
    EDGE->>NET: 激活网络监听 (支持单连接复用多协议)
    Note over EDGE,NET: 运行期零 RPC 回调 DM，直接查本地投影鉴权解码
```

详见 [ADR-001 控制面依赖倒置](../../03-adr/ADR-001-control-plane-dependency-inversion.md)，核心要点：
1. **谁建连接，谁持账本**：采集侧自有持久化连接账本，对设备管理服务零编译/运行依赖。
2. **连接配置与数据协议分离**：`connection_config` 只描述传输参数；`data_protocol` 仅绑定在产品/设备映射表上。只有“已启用连接 + 至少绑定一种数据协议”时监听才会激活，原生支持**单连接复用多协议**。
3. **瘦运行时投影（CQRS Push）**：上游设备服务发生映射变更时，以事务性全量替换（fail-closed）向采集侧推送极简运行时快照（鉴权码、标识码、属性点号/ID 列表、指令 ID 列表），杜绝热路径 RPC 回调。
4. **自发现协议目录**：已加载的协议模块自动向只读目录服务注册自身支持的协议、连接表单 Schema 与指令描述符，供上游 UI 动态渲染表单。

---

## 7. 多出口故障隔离分发

- **双独立 SPI**：结果出口（`IMessageDistributeHandler`）与过程日志出口（`IProcessLogDistributeHandler`）解耦。
- **不透明命名空间上下文（`SinkDispatchContext`）**：不在公共 DTO 中塞入特定出口的路由字段（如消息队列回复主题），调用方按命名空间附着属性，各出口各取所需。
- **单出口故障隔离 + 双门控加载**：聚合分发器对每个出口独立捕获异常，确保辅助出口（如本地审计库磁盘满）绝不影响主遥测链路；可选出口同时受“依赖不进默认构建”与“显式配置开关”双门控控制，未启用时零资源初始化。

---

## 8. 演进反思（Gen-1 → Gen-2）

| 维度 | Gen-1（早期分通道应用） | Gen-2（本蓝图） | 权衡与经验 |
| :--- | :--- | :--- | :--- |
| 模块化 | 按通道拆多应用，帧解析与路由重复 | 5 层统一架构 + 可选装配 Profile | 前期抽象成本略高，但新增协议边际成本断崖式下降 |
| 扩展方式 | 运行期外部 JAR 热加载 + 数据库 JSONPath 规则 | 编译期独立插件 JAR + 声明式路由 YAML | 放弃运行期热丢包，换取类型安全、可测试性、确定性依赖与独立嵌入能力 |
| 控制面耦合 | 采集侧热路径拉取设备管理配置 | 依赖倒置 + 瘦运行时投影推送 | 彻底消除发布锁步与级联故障 |
| 下行控制 | 同步阻塞等待 + 分布式锁 + 轮询回读 | 异步 5 阶段流水线 + 指令链状态机 | 并发与多步握手扩展性大幅提升；调用方需接受异步完成语义 |
| 历史亮点保留 | 闭环控制回读校验（发指令→等 ACK→轮询实时库确认物理量收敛）；网关串行限速抄表 | 可作为上层可选增强策略复用 | 物理控制安全验证永远值得在关键场景保留 |
