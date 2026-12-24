# ADR-009：计价规则与数据装配的三层彻底分离

- **状态**：已采纳（Verified）
- **相关域**：[08-market-pricing-settle](../02-domains/08-market-pricing-settle/README.md)

## 上下文（Context）

早期电价与计费逻辑往往混杂在同一个服务里：计价代码内部一边查时序数据库取电量，一边算负荷率/判断季节，一边套用分时/阶梯电价，最后直接写回账单表。这种紧耦合导致：
- 无法在不构造假数据库的前提下进行纯单测；
- 无法支持前端“假设用量变化后电费怎么变”的实时试算（Simulation）；
- 每次新增一种能源品类或市场套餐，都会复制整套查库与账期代码。

## 决策（Decision）

建立**严格的三层分离边界**：
1. **第 1 层 · 纯无状态计价引擎**：仅暴露 `calculate` 与 `simulate`，接收 `(businessId, programmeCode, asOfTime, context, quantities)`，返回 `(totalAmount, breakdown, explain)`（支持 `FLAT` / `TIERED` / `COMPOSITE`）。**硬性禁止**该层访问时序数据库或感知资产拓扑。
2. **第 2 层 · 数据装配/算法层**：负责按业务规则拉取时序量、派生上下文指标（如峰谷归类、负荷率），组装标准化 `PriceRequest`。
3. **第 3 层 · 结算任务层**：负责账期调度、主体管理与账单持久化。

同时底层采用 `PriceCombo` 条件集元模型（`RANGE` × `ENUMERATION` 双策略注册表）统一表达多能源、多维度费率规则。

## 后果与权衡（Consequences）

- **正面收益**：计价引擎变得极致纯粹、确定、易测且天生支持实时仿真试算；输出自带 `breakdown` 与 `explain` 方便客户对账核验。
- **需要付出的代价**：调用方（数据装配层）需要承担更多上下文指标准备工作，且跨层需要约定清晰的 `PriceRequest` 字段字典。
