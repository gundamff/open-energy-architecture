# ADR-002：用 Schema Hub 收口字典、配置与树形拓扑

- **状态**：已采纳（Verified）
- **相关域**：[02-metadata-and-schema](../02-domains/02-metadata-and-schema/README.md)

## 上下文（Context）

平台演进中陆续建成了 3 套各自独立的基础服务：**字典与基础引用表服务**、**系统配置中心**、**树形拓扑结构服务**（早期基于文档型数据库）。维护过程中暴露出明显冗余：
- 三者底层遵循完全相同的三层元模型：**蓝图定义 → 数据集实例 → 数据记录节点**；
- 运维需要同时维护多套异构数据库、缓存、权限隔离与版本审计逻辑；
- 字典与配置缺乏与语义元数据（`PropertyMetadata`）的统一校验与联动。

## 决策（Decision）

1. **统一收口至关系型 Schema Hub**：以 `StructureDefinition → StructureInstance → StructureNode (+ StructureNodeVersion)` 统一承载字典、配置与多视角拓扑，并将 `structureType` 分为 `TREE` 与 `ARRAY` 两类（各自生成专有物理列与索引，避免一张大表通吃）。
2. **明确与语义元数据正交**：`Metadata` 管“类型/量纲/含义”，`Schema Hub` 消费 `PropertyMetadata` 管“动态建表、校验、版本快照与查询”。
3. **采用混合持久化引擎**：
   - 静态元表走 ORM；
   - 动态 DDL 走无代码生成的类型安全 SQL DSL 构建器；
   - 动态 CRUD 走双白名单校验的参数化 JDBC + `Map<String, Object>`。
4. **工程护栏与平滑迁移**：
   - 仅缓存正结果的 Schema 缓存 + 自愈 DDL，消除 `information_schema` 探测风暴且杜绝陈旧负缓存；
   - 采用**绞杀者模式（Strangler Fig）适配器**保持旧版 REST 与 RPC 契约签名完全不变（`Dict → Definition`、`ConfigGroup → ARRAY Definition`、`ConfigItem → Node`），实现零中断增量迁移与可逆回滚。

## 后果与权衡（Consequences）

- **正面收益**：
  - 砍掉 2 套冗余服务与 1 类异构数据库依赖，统一版本快照、租户/项目作用域隔离与审计；
  - 验证了“存储无关分层”——在不破坏上游调用方的前提下完成从文档库到关系库的整体切换。
- **风险与代价**：
  - 迁移过渡期内会并存双存储路径（旧域统一节点表 vs. 新建动态物理表），需做好运维文档与一致性核对；
  - 动态 JDBC DML 层存在注入风险，**必须**把表名/列名正则与双白名单校验做成结构性强制关卡。
