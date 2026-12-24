# ADR-008：结算引擎 V2 的反向 SPI 倒置设计

- **状态**：已采纳（Verified）
- **相关域**：[08-market-pricing-settle](../02-domains/08-market-pricing-settle/README.md)

## 上下文（Context）

结算引擎 V1 已经把输入归一化为 `entityId → timestamp → Map<metricTag, BigDecimal>` 并支持可插拔算法，但在面对多业务线（VPP 响应、售电零售、储能收益分成）时仍面临三类瓶颈：
1. **主数据边界模糊**：结算引擎为了展示计费对象和筛选参数，不得不复制或感知各业务域的主数据表；
2. **非幂等 RPC 重试风暴**：一次结算牵涉远程拉数、逐切片计价与账单写入，一旦触发 RPC 自动重试，极易产生重复出账与并发脏写；
3. **可变账单破坏财务审计**：重新跑批直接覆盖已对外确认的账单，缺乏明确的封账与不可变边界。

## 决策（Decision）

1. **反向 SPI 倒置**：结算中心定义窄反向 SPI（`SubjectTree`、`CollectedDataPull`、`ParamSourceMetadataProvider`）并放在独立 RPC 分组中，由业务域自行实现暴露；结算中心**零吞并业务主数据**。
2. **五类标准参数源 + 公式依赖 DAG**：费用项公式声明式绑定 `COLLECTED / FEE_ITEM / PRICE / SYS_CONFIG / MARKET`，保存期强制执行 `FEE_DEP_CYCLE` 环检测。
3. **账期状态机与双态账单不可变**：账期 `OPEN → CLOSED`；未确认的 `DRAFT` 账单支持**幂等覆写**；显式执行 `confirmBill` 后进入严格不可变的 `CONFIRMED` 状态。
4. **防重试风暴铁律**：触发结算的 RPC 强制配置 **`retries = 0`** 与充足超时时间。

## 后果与权衡（Consequences）

- **正面收益**：多业务线接入结算中心只需实现 2~3 个反向 SPI 接口与配置费用项公式，彻底守住结算平台作为通用引擎的边界；账单全流程可追溯、防重算污染。
- **需要付出的代价**：相比进程内直接嵌入业务 JAR，远程反向 SPI 对跨团队契约治理、超时与熔断降级提出了更高要求（需避免把业务方大事务拖入拉数接口）。
