# 02 · 语义元数据、Schema Hub 与多视角拓扑

> **核心定位**：把 **“数据是什么含义（Semantic Metadata）”**、**“结构化数据集怎么定义/存储/版本化（Schema Hub）”** 以及 **“实体如何按多重视角组织（Multi-View Topology）”** 正交拆解，并统一收口在一套高内聚、可扩展的底座上。

---

## 1. 三者的正交分工

| 层次 | 回答的核心问题 | 典型内容 | 演化特征 |
| :--- | :--- | :--- | :--- |
| **语义元数据（Metadata）** | “这个数据/对象代表什么？” | 数据类型、物理量纲、单位换算、标准属性/方法/事件、对象模型 | 低频变更、强一致、全局唯一语义源 |
| **Schema Hub** | “这类结构化主数据怎么建表、校验、存版本与查询？” | 字典、配置项、层级树、区域/引用表 | 运行期动态扩展、多租户/多项目隔离 |
| **多视角拓扑（Topology）** | “同一批业务实体在不同的管理视角下如何组织？” | 组织树、地理树、电气计量树、多标签分类树、VPP 聚合视图 | 轻指针引用、一实体同属多树 |

`Schema Hub` **消费** `Semantic Metadata` 的属性定义作为动态列 Schema 蓝图；而业务实体（电站、设备、企业）本身独立存在，拓扑节点仅以**外部指针**引用之。

---

## 2. 语义元数据：封闭原语 + 开放定义

### 2.1 双层世界观

- **原语层（封闭世界 · 代码权威 · 随版本发布）**
  - 基础数据类型（整数、浮点、文本、布尔、枚举、日期时间、对象、数组）、量纲类别、物理单位与换算规则由代码维护并随平台版本发布。
  - **价值**：下游所有校验、序列化、前端表单映射和单位换算拥有**静态可知性**，避免运行时突然冒出一个数据库里手工插入的“未知数据类型 ID”。
- **定义层（开放世界 · 数据驱动 · 自由扩展）**
  - 业务对象（`ObjectMetadata`）、属性/指标（`PropertyMetadata`）、方法（`FunctionMetadata`）、事件（`EventMetadata`）作为数据配置存在，随场站、设备与行业场景自由演化。

### 2.2 四切面组合与多对多指标复用

```mermaid
erDiagram
    ObjectMetadata ||--o{ MetadataRelation : "links"
    MetadataRelation }o--|| PropertyMetadata : "OBJECT_ATTRIBUTE"
    MetadataRelation }o--|| FunctionMetadata : "OBJECT_METHOD"
    ObjectMetadata ||--o{ EventMetadata : "emits"
    ObjectMetadata }o--o{ TagGroup : "classifies"
    PropertyMetadata }o--|| DataType : "closed-world type"
    PropertyMetadata }o--o| ValueUnit : "physical unit"
    ValueUnit }o--|| UnitCategory : "belongs to"
```

- 每个对象模型由 4 个正交切面组合：**Properties（属性）+ Functions（方法）+ Events（事件）+ TagGroups（关联结构标签组）**，并支持嵌套对象与数组类型。
- 持久化层通过带类型与顺序的多对多关系表复用标准属性定义（如 `有功功率`、`SOC`、`电压` 只需定义一次名称、精度、量纲与上下限，被海量设备与业务对象共同引用，杜绝拷贝粘贴造成语义漂移）。

### 2.3 声明式元数据合并代数（Merge Algebra）

与其用脆弱的面向对象继承表达设备/业务变体，不如为元数据引入可组合的声明式叠加操作：
- `merge(other, MergeOption...)` 支持：
  - `IGNORE_EXISTS` / `OVERWRITE_PROPERTY`（保留或覆盖冲突属性）；
  - `MERGE_EXPANDS` 与细粒度扩展字段策略（忽略指定 key / 删除指定 key）；
  - 谓词过滤（只合并满足条件的子集）。
- **收益**：基础产品模板 + 区域行业扩展 + 现场个性化覆写 + 物联网到业务语义对齐，全部通过纯函数式叠加完成。

### 2.4 DSL 驱动的量纲换算引擎

为消灭 $N \times N$ 单位换算矩阵，每个单位只声明相对本量纲基准单位的紧凑策略字符串：
- **十进制指数策略**：如 `DECIMAL@@exponent`（W=0, kW=3, MW=6），同量纲内任意两点换算退化为指数差计算；
- **时间复合策略**：如 `TIME@@unitType##multiplier`（处理秒级量纲与自然时间倍率）；
- **不可换算标记**：`UNSUPPORTED`（强校验拒绝跨量纲或无意义换算）。
- 同时支持**显式目标单位换算**与**看板自动升降档格式化**（如 `5500 m → 5.5 km`）。

### 2.5 下游扩展与性能保障
- **SPI + 自动装配**：下游模块只需注入自定义 `DataTypeProvider`、`ValueUnitProvider` 或 `HtmlFormDataTypeProvider`（将语义类型直接映射到前端下拉/单选/区间/带单位输入控件），即可零侵入扩展。
- **缓存优先 + RPC 回退瘦 SDK**：高频遥测转换批量查共享缓存，仅未命中时回退中心服务 RPC，彻底隔离中心延迟。

---

## 3. Schema Hub：统一结构化数据平台

在能源平台演进中，历史上极易分裂出三座拥有相同骨架的孤岛：**字典管理**、**配置中心**、**树形拓扑服务**（详见 [ADR-002](../../03-adr/ADR-002-schema-hub-consolidation.md)）。`Schema Hub` 用一套三层元模型将其彻底统一：

```mermaid
flowchart TB
    DEF["StructureDefinition（蓝图）<br/>code · structureType (TREE | ARRAY)<br/>propertyTemplate · scopeLevel (GLOBAL/TENANT/PROJECT)"]
    INST["StructureInstance（数据集实例）<br/>tableName / mainId · storageConfig · extProps"]
    NODE["StructureNode（业务记录）<br/>固定结构列 + 动态业务列<br/>外部指针 (businessId, businessType)"]
    VER["StructureNodeVersion（审计快照）<br/>versionNo · operationType · JSON snapshot"]

    DEF -->|"1 : N 实例化"| INST
    INST -->|"1 : N 包含记录"| NODE
    NODE -->|"变更留痕"| VER
```

### 3.1 混合持久化引擎（各司其职）

```mermaid
flowchart TD
    REQ["Schema Hub 读写与建模请求"]
    STATIC["静态元表 (Definition / Instance / NodeVersion)"]
    DDL["运行期动态 DDL (建表 / 加列 / 索引)"]
    DML["运行期动态 DML (节点 CRUD)"]

    ORM["ORM 强类型映射 + 软删除"]
    CACHE["正结果 Schema 缓存 (仅缓存 true)"]
    SELF["自愈 DDL 检查 (缺失则惰性创建)"]
    DSL["无代码生成 SQL DSL 构建器"]
    VALID["标识符正则 + 固定列/元数据列双白名单"]
    JDBC["参数化 JDBC + Map 记录"]

    REQ --> STATIC --> ORM
    REQ --> DDL --> CACHE
    CACHE -->|"未命中"| SELF --> DSL
    REQ --> DML --> VALID --> JDBC
```

单一持久化技术很难兼顾“静态元表强类型”与“动态业务表运行期扩展”，因此采用三层混合策略：
1. **静态元表**（Definition / Instance / NodeVersion）→ **ORM**：享受强类型映射、软删除与事务便利。
2. **运行期动态 DDL**（建表 / 加列 / 删列 / 探测表存在）→ **无代码生成的类型安全 SQL DSL 构建器**：根据 `PropertyMetadata` 逻辑类型映射目标数据库列类型，彻底杜绝原始 SQL 字符串拼接。
3. **运行期动态 CRUD** → **参数化 JDBC + `Map<String, Object>`**：编译期未知列无法做静态代码生成；通过严格的**标识符校验器（正则 + 固定列/元数据声明列双白名单）+ 全参数化占位符 `?`** 兜底注入安全。

> **安全警示**：任何基于 `Map` 的动态 DML 引擎，都必须将白名单校验变成**结构性强制路径**（包括动态筛选条件片段），绝不能仅靠研发约定。

### 3.2 按结构类型分化的物理 DDL 与索引

拒绝“一张万能大表存所有结构”：
- **`TREE` 表**：包含 `parent_id`、`root_id`、`level`、`idpath`、`namepath` 并自动建立树形专用复合索引；
- **`ARRAY` 表**：剥离全部树列，仅保留精简排序与业务索引；
- **声明式物理索引**：将原本仅作为 JSON 存着的属性索引配置，升级为建表期自动生成物理 `CREATE INDEX`。

### 3.3 工程务实细节

- **仅缓存正结果的 Schema 缓存 + 自愈 DDL**：只缓存“已确认存在”的表/列集合（绝不缓存 `false`），既消除高频元数据探测风暴，又避免负缓存陈旧导致误判；缺表或缺少新审计列时按需惰性补齐。
- **标识符长度安全归一化**：统一小写规范化，当动态表名或主键索引名超过关系型数据库 64 字符限制时，确定性回退为哈希后缀命名。
- **软删除 vs. 全量重建主键冲突**：针对树形全量重建（“删全量 + 插全量”）场景，显式提供物理清理软删记录能力，避免确定性主键碰撞。
- **绞杀者模式（Strangler Fig）平滑收口**：保留旧版字典、配置、地区、拓扑的对外路由与 RPC 契约签名不变，用适配器将老语义翻译至统一 `Structure*` 存储（如 `Dict → Definition`、`ConfigGroup → ARRAY Definition`、`ConfigItem → Node`），支持灰度迁移与可逆回滚。

---

## 4. 多视角拓扑设计模式

```mermaid
flowchart LR
    subgraph ENTITIES["独立业务实体 (单一事实源)"]
        E_STA["场站实体 sta-88"]
        E_ESS["储能设备 dev-ess-01"]
    end

    subgraph V1["视角 1 · 组织管理树"]
        O1["集团节点"] --> O2["华东公司"] --> O3["指针: sta-88"]
    end

    subgraph V2["视角 2 · 电气计量树"]
        T1["并网点母线"] --> T2["指针: sta-88"] --> T3["指针: dev-ess-01"]
    end

    subgraph V3["视角 3 · VPP 聚合视图"]
        VPP1["聚合组合"] --> Q1["QuoteNode 符号挂载 (引用 V1 子树)"]
    end

    O3 -. "businessId 指针" .-> E_STA
    T2 -. "businessId 指针" .-> E_STA
    T3 -. "businessId 指针" .-> E_ESS
    Q1 -. "跨结构引用 (零副本)" .-> O2
```

1. **外部指针解耦**：节点绝不复制设备/站点/客户完整档案，仅保存轻量外键坐标 `(mainId, businessId, businessType, businessIdPath)`。同一台设备可同时存在于组织树、地理树、电气拓扑树与 VPP 聚合树中。
2. **受约束的树文法**：蓝图在节点类型定义上预先声明 `canRoot` 与 `allowedChildTypes`，在写入前即阻断非法父子嵌套（例如防止把场站挂到电表之下）。
3. **跨结构符号挂载（`QuoteNode`）**：视图 B 可通过虚拟引用节点 `(sourceStructureId, sourceInstanceId, sourceNodeId)` 符号挂载视图 A 的子树，避免数据副本与双写不一致。
4. **冷热属性分层 + 组合 AST 查询 DSL**：
   - `indexProperty`（热字段）：高频过滤与权限检索字段，配合支持 `Single / Range / Collection` 与 `AND/OR` 嵌套的 AST 查询条件；
   - `extendProperty`（冷字段）：低频展示属性，不进入检索热路径。
5. **受控加载与路径索引**：物化 `idpath` / `businessIdPath` 加速子树与数据权限范围查询，同时配合显式懒加载级别与 `depth` 参数防止大树一次性全量拉爆内存。

---

## 5. 反模式反思：不要用“万能关系边”替代有界上下文

在早期设计中，团队曾尝试用一个独立的关系服务以万能有向边 `(sourceId, targetId, type, effectiveTime, json1, json2)` 统一承载各类跨实体关系。但在进入虚拟电厂商业合同与资源授权阶段后，真实需求（审批流、价格包、授权容量、有效期自动过期）迅速突破 `json1/json2` 的表达能力，演进为完整的合同与授权聚合根，最终回归客户/主体有界上下文管理。

**核心教训**：
- 纯结构性、无强业务不变量的**层级组织与视图** → 适合抽入 `Schema Hub` 统一托管；
- 带复杂状态机、审批、计费与法律效力的**商业关系与授权** → 必须留在所属业务域聚合内，不要强塞进万能关系表。
