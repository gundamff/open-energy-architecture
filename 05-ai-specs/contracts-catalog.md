# 技术无关抽象契约目录（Contracts Catalog）

本文以**语言无关的伪代码接口与结构化信封**呈现 Wave 1 七大核心域的关键契约，方便 AI Agent 或研发团队直接映射为 Java / Go / Python / Rust / TypeScript 接口、Protobuf 或 OpenAPI 定义。

---

## 1. 采集与控制域（Edge Acquisition）

### 1.1 Thin Codec 组合接口
```text
interface ProtocolFrameCodec<PDU> {
  decodeFrames(raw: bytes) -> List<PDU>
  encodeFrame(pdu: PDU) -> bytes
}

interface DeviceMessageDecoder {
  preprocess(raw: RawData, ctx: DecodeContext) -> PreDecodeMeta   // 快速提取设备标识/预检
  decode(ctx: DecodeContext) -> List<StandardMessage>
  postprocess(messages: List<StandardMessage>, ctx: DecodeContext) -> void
}

interface DeviceMessageEncoder {
  preEncode(msg: StandardMessage, ctx: EncodeContext) -> ControlDecision
  encode(msg: StandardMessage, ctx: EncodeContext) -> EncodedPayload
  postEncode(encoded: EncodedPayload, msg: StandardMessage, ctx: EncodeContext) -> EncodedPayload
}

interface DownlinkCommandHandler {
  supports(commandTag: string) -> bool
  buildCommandSteps(req: DownlinkCommandRequest) -> List<CommandStepDescriptor>
  encodeStep(stepName: string, req: DownlinkCommandRequest, state: ChainState) -> StepOutput
}
```

### 1.2 下行指令请求与步骤描述符
```json
{
  "executionId": "exec-001",
  "identityCode": "dev-ess-01",
  "commandTag": "set_active_power_curve",
  "payload": { "points": [/* ... */] },
  "steps": [
    { "name": "auth_token", "mode": "INLINE", "timeoutMs": 3000, "maxRetries": 2 },
    { "name": "push_curve", "mode": "SEND",   "timeoutMs": 5000, "maxRetries": 1 }
  ]
}
```

### 1.3 瘦运行时投影（Thin Runtime Projection）
```json
{
  "authorizationCode": "auth-key-x",
  "identityCode": "dev-ess-01",
  "productId": "prod-ess-v2",
  "properties": [{ "propertyId": "p_soc", "semaphoreId": "40001" }],
  "functions":  [{ "functionId": "set_active_power" }]
}
```

---

## 2. Schema Hub 与多视角拓扑

```json
{
  "StructureDefinition": {
    "code": "energy_org_tree",
    "structureType": "TREE",
    "scopeLevel": "TENANT",
    "propertyTemplate": [
      { "key": "capacity_kw", "dataType": "DECIMAL", "indexed": true, "required": false }
    ],
    "nodeGrammar": {
      "enterprise": { "canRoot": true, "allowedChildren": ["station"] },
      "station":    { "canRoot": false, "allowedChildren": ["meter", "resource"] }
    }
  },
  "StructureNode": {
    "id": "node-101",
    "instanceId": "inst-01",
    "parentId": "node-001",
    "idPath": "/node-001/node-101",
    "businessId": "sta-88",
    "businessType": "STATION",
    "quoteRef": null,
    "indexProperties": { "capacity_kw": 5000.0 },
    "extendProperties": { "note": "west campus" }
  }
}
```

---

## 3. 设备组合继承模型（Faceted Device Model）

```text
interface DeviceTemplate {
  id: string
  name: string
  identityCode: string
  equipmentNo: string
}

interface Device extends DeviceTemplate {
  mainId: string
  deviceTemplateId: string
}

// 平行切面扩展（任意下游业务零修改核心）
interface TemplateBasicInfo extends DeviceTemplate { ... }
interface DeviceBasicInfo   extends TemplateBasicInfo, Device { ... }

interface TemplateThingMetadata extends DeviceTemplate, ObjectMetadata { ... }
interface DeviceThingMetadata   extends TemplateThingMetadata, Device { ... }

interface DeviceStorageConfigs extends Device {
  propertyStorageConfigId: string
  eventStorageConfigId: string
  functionLogStorageConfigId: string
}

// 接入拓扑多态
interface ProtocolSupportConfig { connectionConfig: ConnectionConfig; payloadConfig: PayloadConfig }
interface DirectDeviceProtocolConfig extends ProtocolSupportConfig {}
interface GatewayDeviceProtocolConfig extends ProtocolSupportConfig {}
interface GatewaySubDeviceProtocolConfig extends ProtocolSupportConfig {
  parentGatewayConfigRef: string
}
```

---

## 4. 时序数据中心（Time-Series Data Hub）

```json
{
  "StorageConfigContract": {
    "storageConfigId": "sc-ess-telemetry",
    "objectMetadataRef": "obj-ess-v2",
    "policy": {
      "storePolicy": {
        "engine": "TAOS",
        "storeMode": "ROW",
        "subTablePolicy": "MONTH",
        "isTimeSeries": true
      },
      "saveChannelPolicy": {
        "topic": "telemetry.ess.raw",
        "concurrency": 4
      }
    }
  },
  "ComposableQueryRequest": {
    "storageConfigId": "sc-ess-telemetry",
    "queryType": "STANDARD",
    "businessIds": ["dev-ess-01"],
    "fields": ["active_power", "soc"],
    "timeRange": { "startMs": 1735000000000, "endMs": 1735086400000 },
    "components": {
      "interpolation": { "strategy": "CLOSEST_BEFORE", "intervalMs": 900000 },
      "sortLimit": { "order": "ASC", "limit": 96 }
    }
  }
}
```

---

## 5. 声明式计算引擎（Declarative Compute）

```json
{
  "CalculationTaskSpec": {
    "registrationKey": "station-net-power:sta-88",
    "taskKind": "FORMULA",
    "outputCoord": { "identityCode": "sta-88", "subjectKey": "net_power_kw" },
    "sources": [
      {
        "alias": "p_pv",
        "coord": { "identityCode": "pv-01", "subjectKey": "active_power" },
        "calibration": { "offset": 0.0, "magnification": 1.0 },
        "queryStrategy": "LATEST",
        "access": {
          "streaming": { "accessorId": "kafka", "topicPattern": "telemetry\\.pv\\..*", "groupSuffix": "calc" },
          "batch": { "storageConfigId": "sc-pv-telemetry" }
        }
      }
    ],
    "trigger": {
      "mode": "REGULAR_TIME",
      "period": 15,
      "unit": "MINUTE",
      "graceRetry": { "maxRetries": 3, "delayMs": 5000 }
    },
    "transform": {
      "type": "EXPRESSION",
      "expression": "p_pv - p_load"
    },
    "sinks": [
      { "type": "DATA_HUB", "storageConfigId": "sc-station-derived" }
    ]
  }
}
```

---

## 6. 声明式算法平台（Declarative Algorithm）

### 6.1 `AlgorithmDescriptor` 与 `AlgorithmManifest`
```json
{
  "descriptor": {
    "algorithmName": "load-forecast-gbdt",
    "category": "LOAD",
    "version": "1.2.0",
    "providerId": "ml-provider-http",
    "requireTraining": true,
    "configSchema": {
      "type": "KV_PARAM",
      "items": [
        { "name": "horizon_days", "dataType": "INT", "defaultValue": 1, "required": true }
      ]
    },
    "dataRequirements": [
      { "code": "hist_load", "startOffsetDays": -30, "endOffsetDays": -1, "valueUnit": "kW", "required": true }
    ],
    "evaluationMetrics": [{ "code": "WMAPE", "reference": "ACTUAL" }]
  },
  "manifest": {
    "infoSetRules": [
      { "source": "day_ahead_disclosure", "role": "FEATURE", "maxInclusiveOffsetDays": 0 },
      { "source": "grid_actual_load",     "role": "FEATURE", "maxInclusiveOffsetDays": -1 },
      { "source": "settlement_clearing",  "role": "LABEL",   "maxInclusiveOffsetDays": -2 }
    ],
    "output": { "pointsPerDay": 96, "slotConvention": "END_OF_INTERVAL" }
  }
}
```

### 6.2 同构 OpenAPI HTTP 提供方端点
```text
GET    /{apiVersion}/algorithms
POST   /{apiVersion}/algorithms/{name}/train
POST   /{apiVersion}/algorithms/{name}/train/async
GET    /{apiVersion}/algorithms/{name}/models/{targetId}      # 404 归一化为 PENDING
DELETE /{apiVersion}/algorithms/{name}/models/{targetId}
POST   /{apiVersion}/algorithms/{name}/models/{targetId}/cancel
POST   /{apiVersion}/algorithms/{name}/predict
```

---

## 7. VPP 能力抽象与指令编排（Capability-Driven VPP）

```json
{
  "MarketConfiguration": {
    "marketCode": "market-alpha",
    "projectType": "VIRTUAL_POWER_PLANT",
    "tradingType": "DAY_AHEAD_RESPONSE",
    "curveGranularity": "PT15M",
    "abilityBindings": {
      "aggregator": ["DECLARE", "RESPOND_INVITATION"],
      "station":    ["ADJUST", "MONITORING"],
      "meter_acct": ["SETTLEMENT"]
    }
  },
  "DecomposedTarget": {
    "eventTreeId": "evt-tree-20261224",
    "oldNodeId": "master-sta-88",
    "targetCurve": [/* 96 values */],
    "deviceAllocations": [
      { "identityCode": "dev-ess-01", "ratio": 0.6 },
      { "identityCode": "dev-ess-02", "ratio": 0.4 }
    ]
  },
  "ExecutionGraphNode": {
    "nodeId": "cmd-ess-01",
    "functionTag": "set_active_power_curve",
    "deliverySemantics": "NATIVE_CURVE",
    "constraints": {
      "holdBehavior": "HOLD_LAST",
      "preconditions": ["switch_to_remote_mode"],
      "concurrencyPolicy": "SINGLE_FLIGHT",
      "curveAdaptStrategy": "RESAMPLE_LINEAR"
    },
    "dependsOn": [{ "nodeId": "wave0-mode-ess-01", "condition": "ON_SUCCESS" }],
    "riskSnapshot": { "score": 78, "level": "HIGH", "approvalPolicy": "DUAL_PLUS_COUNTDOWN" }
  }
}
```

---

## 8. 市场交易、无状态计价、反向 SPI 结算与工业量测

### 8.1 交易数据中介层 SPI
```text
interface TradingCenterClient {
  supports(centerId: string) -> bool
  fetch(config: ExchangeConfig, dataType: string, params: Map) -> List<RawDataMessage>
}

interface Forwarder {
  supports(targetType: string) -> bool   // "kafka" | "http" | "rpc"
  forward(target: ForwardTarget, messages: List<RawDataMessage>) -> ForwardResult
}
```

### 8.2 无状态计价引擎契约（严禁查时序库）
```json
{
  "PriceRequest": {
    "businessId": "biz-retail-01",
    "programmeCode": "tou-industrial-2026",
    "asOfTime": "2026-12-24T10:00:00Z",
    "context": { "voltageLevel": "10kV", "season": "WINTER" },
    "quantities": [{ "bucket": "PEAK", "value": 1250.5, "unit": "kWh" }]
  },
  "PriceResult": {
    "totalAmount": 1125.45,
    "breakdown": [{ "bucket": "PEAK", "rate": 0.90, "amount": 1125.45 }],
    "explain": ["Matched RANGE [08:00,11:00) AND ENUM season=WINTER"]
  }
}
```

### 8.3 反向 SPI 结算 V2 与 5 类参数源绑定
```text
// 业务域宿主实现，结算中心调用（触发 RPC 强制 retries = 0）
interface SubjectTreeSPI {
  fetchSubjectTree(periodId: string, scopeRef: string) -> List<SubjectNode> // leaf=true -> subjectId
}
interface CollectedDataPullSPI {
  pullMetrics(periodId: string, subjectIds: List<string>, dataKeys: List<string>) -> Map<subjectId, Map<dataKey, decimal>>
}
// 费用项参数绑定 sourceType ∈ { COLLECTED, FEE_ITEM, PRICE, SYS_CONFIG, MARKET }
```

### 8.4 双轨工业量测与 8-bit 质量位图
```json
{
  "DeviceWideSnapshot": {
    "table": "st_dev_xfmr",
    "ts": "2026-12-24T10:00:00Z",
    "deviceId": "xfmr-01",
    "p_mw": 42.3,
    "q_mvar": 5.1,
    "sw_state": 1,
    "qds_bitmap": 0
  },
  "ForecastDualTimestamp": {
    "issue_tm": "2026-12-23T16:00:00Z",
    "target_tm": "2026-12-24T10:00:00Z",
    "series": "system_load_mw",
    "value": 3180.5
  }
}
```
> `qds_bitmap`（8-bit `TINYINT`）位语义对齐 IEC 60870-5-104 QDS：`OV`（溢出）/ `BL`（闭锁）/ `SB`（替代）/ `NT`（非当前）/ `IV`（无效）/ `LT`（本地）/ `ES`（估算）。
