# Playbook 02 · 使用 Thin Codec SDK 零侵入新增工业协议

本剧本演示如何严格按照“稳核活边”与“无环依赖边界”，零修改采集核心、零修改设备管理核心，新增一款全新的工业协议插件（同时支持被动上报与主动多步轮询）。

---

## 1. 严格无环模块依赖边界

```mermaid
flowchart LR
    M["model (标准消息定义)"] --> C["connect-api (传输窄端口)"]
    C --> P["protocol-api (Thin Codec API)"]
    P --> NEW["protocol-new-vendor (新增协议插件 JAR)"]
    NEW -. "独立嵌入外部 JVM 单测/复用" .-> EXT["任意外部系统 (零服务端依赖)"]
    NEW --> SERVER["采集服务端 (通过自动装配挂载)"]
```

**核心门禁（`ACQ-001`）**：`protocol-new-vendor` 绝不允许传递依赖服务端核心、RPC、消息队列、缓存或特定网络引擎。

---

## 2. 五步落地与运行时验证流程

```mermaid
sequenceDiagram
    participant DEV as 协议开发者
    participant FRAME as 1. ProtocolFrameCodec
    participant ROUTE as 2. UplinkRouteRegistry
    participant CMD as 3. DownlinkCommandHandler
    participant CAT as 4. ProtocolCatalog
    participant DM as 设备管理 / 前端 UI
    participant EDGE as 5. 采集运行账本

    DEV->>FRAME: 编写纯无状态 byte[] <-> PDU 编解码
    DEV->>FRAME: 运行离线 Hex 帧单元测试 (无需启动服务端)
    DEV->>ROUTE: 注册各 APDU/功能码 UplinkHandler + 声明 YAML 路由表
    DEV->>CMD: 按复杂度选择 Tier 1/2/3 (主动轮询用 INLINE 步骤)
    DEV->>CAT: 随插件注册连接 JSON Schema 与指令描述符
    DM->>CAT: 读取只读目录 -> 动态渲染新增协议表单 (零改前端代码)
    DM->>EDGE: 写入 connection_config 并绑定产品 data_protocol
    EDGE->>EDGE: 校验 "连接启用 且 已绑协议" -> 自动激活监听
```

### 第 1 步：实现纯无状态帧编解码器（`ProtocolFrameCodec<P>`）
- 仅关注帧头、长度、转义、校验和与 PDU 字段拆装；
- 用真实抓包的 Hex 报文构造全覆盖单元测试（粘包、半包、CRC 错误、边界值），在无 Spring/无网络的纯单元测试中毫秒级跑通。

### 第 2 步：拆分上行路由与声明式清单（`UplinkRouteRegistry`）
- 避免写出千行 `switch-case`：按功能码/消息类型拆成独立的 `UplinkHandler`；
- 通过声明式路由 YAML 建立 `帧类型 → Handler` 映射，并通过 `preprocess` 快速提取设备标识用于通道绑定。

### 第 3 步：按复杂度选择 3 档 `DownlinkCommandHandler`
- **Tier 1（单步）**：单帧设点或遥信召测，仅实现 `encode()`；
- **Tier 2（线性多步链）**：如“鉴权 Token → 拉取历史数据”或“选择 → 执行 → 确认”，声明步骤描述符与每步超时/重试；主动轮询将步骤标记为 `INLINE`，同步拉取结果直接喂回第 2 步解码器（守住 `ACQ-004`）；
- **Tier 3（分支循环状态机）**：面向多帧续传或条件跳转协议，实现 `buildCommandSteps()` 动态推进。

### 第 4 步：自发现目录注册
- 随插件暴露协议元信息、连接参数 JSON Schema 与支持的指令清单；
- 上游设备管理 UI 读取只读目录接口即可**零前端发版**动态渲染连接表单。

### 第 5 步：连接/协议单账本分离激活（守住 `ACQ-002`）
- 在运行账本中创建传输层 `connection_config`（若需复用已有 HTTP/TCP 端口，则无需新建连接）；
- 在产品/设备映射上绑定新 `data_protocol` 并推送瘦运行时投影；
- 采集侧检测到“连接已启用 **且** 至少绑定一种协议”后自动激活监听并接受流量。
