# Playbook 03 · 历史补采重算与级联公式 DAG 复跑

本剧本演示当某场站因网络中断 3 小时导致数据缺失、并在恢复后一次性补传历史报文时，整套系统如何**防抖动、防覆盖新值、同口径切片重算并安全更新草稿账单**。

---

## 1. 补传保护机制：双时钟 + 字段级 LWW

```mermaid
flowchart TD
    PUSH["场站恢复网络 -> 被动 HTTP 批量补传 3 小时历史报文 (含历史 ts)"]
    VAL{"结构校验与单设备容错"}
    VAL -->|"结构非法"| E400["整批返回 400"]
    VAL -->|"部分设备异常"| PART["HTTP 200 返回 accepted / rejected 计数"]
    PART --> DATA["写入时序数据中心 (按历史 ts 路由对应分表)"]
    DATA --> LWW{"字段级 LWW 缓存合并"}
    LWW -->|"补传旧 ts < 现有实时 ts"| KEEP["保留热缓存中的最新实时值 (禁止回退)"]
    LWW -->|"补传新 ts >= 现有 ts"| UPDATE["更新热缓存"]
    PART --> CLK{"双时钟触发判定"}
    CLK -->|"连通性心跳 (到达墙钟)"| ONLINE["保持在线 (无上线即掉线震荡)"]
    CLK -->|"属性超时告警 (采样事件钟)"| NOFLAP["准确反映采样时间线"]
```

---

## 2. 同口径切片补算与账单幂等覆写

```mermaid
sequenceDiagram
    participant OPS as 运维 / 补采调度
    participant RECOMP as 05 TaskRecomputeService
    participant ROUTER as 05 统一 TaskRouter
    participant DH as 04 时序数据中心
    participant REINJ as 05 级联重注入器
    participant SET as 08 结算中心 V2

    OPS->>RECOMP: 发起区间补算 [t_disconnect, t_recover]
    RECOMP->>RECOMP: 校验所有输入源均已声明 access.batch
    loop 按任务周期切片 (例如每 15 分钟一片)
        RECOMP->>ROUTER: 派发切片任务 (附带窗口头信息)
        ROUTER->>DH: 按 batch 配置读取补传后的原始区间数据
        ROUTER->>ROUTER: 执行与实时流完全相同的无状态算子链
        ROUTER->>DH: 覆盖写回衍生测点 (如场站净功率/累计响应量)
        opt 存在下游依赖任务 (如总加 -> 偏差率)
            REINJ->>REINJ: 校验 hop < maxHop (防死循环)
            REINJ-->>ROUTER: 级联触发下游切片重算
        end
        RECOMP-->>OPS: StreamObserver 流式汇报切片完成进度
    end
    OPS->>SET: 检查对应账期状态
    alt 账期处于 OPEN 且账单仍为 DRAFT
        OPS->>SET: 触发重新结算 (retries=0)
        SET->>SET: 幂等覆写 DRAFT 账单 (无脏数据残留)
    else 账期已 CLOSED 或账单已 CONFIRMED
        SET-->>OPS: 拒绝覆写已确认账单 -> 走修订/下期调整流程
    end
```

---

## 3. 演练核对清单（对应核心不变式）

- **`CMP-002`（流批同源）**：补算与实时计算严格走同一 `TaskRouter` 与无状态算子（`CMP-001`），对比“正常实时跑出的值”与“切片重算出的值”误差为零。
- **`CMP-003`（双时钟分离）**：重放 3 小时前的历史报文时，设备在线状态不会瞬间闪断再恢复。
- **`DH-003`（字段级 LWW）**：若当前实时时刻是 `12:00`，补传 `09:00` 的历史点绝不会让热缓存中的最新值倒退回 `09:00`。
- **`CMP-005`（DAG 防环与跳数上限）**：级联重注入严格受注册期环检测与运行期 `maxHop` 保护。
- **`MPS-004`（双态账单安全）**：`DRAFT` 账单可安全重算覆写；一旦 `CONFIRMED`，绝不允许补采重算静默篡改历史财务凭证。
