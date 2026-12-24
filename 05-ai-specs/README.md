# 05 · AI-Ready 工程规范包（AI-Ready Spec Kit）

在 AI 辅助开发时代，**最有效的架构复用方式不是复制旧代码，而是把验证过的边界、不变式与抽象契约喂给 AI Coding Agent，由其在你的目标技术栈中做干净的净室实现（Clean-Room Implementation）**。

本目录包含：
- [core-invariants.yaml](core-invariants.yaml)：机器可读的跨层领域不变式清单（约 25 条硬性约束 + 校验建议）。
- [contracts-catalog.md](contracts-catalog.md)：与具体语言/框架无关的核心接口、载荷信封与 OpenAPI 契约草图。

---

## 如何使用本规范包驱动 AI 实现？

### 推荐加载顺序
1. **建立边界**：读取 [01-panorama/architecture-overview.md](../01-panorama/architecture-overview.md) 与 [统一领域语言](../01-panorama/ubiquitous-language.md)；
2. **锁定目标域**：读取 `02-domains/<target-domain>/README.md` 与相关 `03-adr/ADR-*.md`；
3. **加载硬约束**：读取 [core-invariants.yaml](core-invariants.yaml)（要求 AI 在设计评审与单元测试中逐条验证）；
4. **对齐契约**：读取 [contracts-catalog.md](contracts-catalog.md) 映射为目标语言的类型/接口/Proto/OpenAPI。

---

## 即拷即用的启动提示词模板（Starter Prompt）

```markdown
你是一名资深系统架构师与工程师。请基于 `open-energy-architecture` 蓝图，使用【目标语言/框架，例如 Go + PostgreSQL + NATS / Java + Spring Boot + TDengine / Python + FastAPI】为我净室实现【目标域，例如：01-edge-acquisition 或 05-declarative-compute】。

请严格遵守以下执行流程：
1. 先阅读以下参考文件：
   - `01-panorama/architecture-overview.md`
   - `01-panorama/ubiquitous-language.md`
   - `02-domains/<目标域>/README.md`
   - `05-ai-specs/core-invariants.yaml`（提取该域的全部不变式）
   - `05-ai-specs/contracts-catalog.md`（提取该域的抽象契约）
2. 在编写任何业务代码前，先输出：
   - 目标技术栈的模块划分（严格保持无环依赖边界）；
   - 每个核心不变式将通过哪项设计机制与自动化测试来保证；
   - 明确列出本模块“不拥有”的职责边界。
3. 实施要求：
   - 禁止把本蓝图中的权衡/护栏简化成裸 CRUD（如跳过双时钟分离、跳过毒丸与背压区分、跳过 `DecomposedTarget` 防火墙）；
   - 为核心状态机、编解码器、合并代数或路由矩阵编写完整的单元测试。
```

---

## 推荐验证门禁（Verification Gate）

要求 AI 完成编码后，对照 `core-invariants.yaml` 的 `verification_hint` 生成自检报告：
- 每一条 `invariant.id` 必须标记为 `✅ 已覆盖（附测试或文件定位）` 或 `⏸ 暂不适用（附明确理由）`；
- 禁止静默跳过任何标有安全、一致性或反泄露意义的约束。
