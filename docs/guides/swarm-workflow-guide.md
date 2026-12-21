# 多 Agent 工程协同实战指南（`/grill-me` → `/plan` → `/swarm`）

> 本文是 [`docs/swarm-workflow-playbook.md`](../swarm-workflow-playbook.md) 的**人类阅读版配套指南**。
> 协议细节与严格约束以原英文协议为准（Single Source of Truth）；本文重点解释**背后的工程原理、操作节奏与常见避坑点**，方便团队快速上手。

---

## 1. 这套协议解决什么问题？

很多人第一次用 Antigravity 的 `/swarm` 时，习惯直接丢一句需求让 4、5 个 Agent 同时开干，结果往往出现：

- 多个 Worker 同时改了同一个共享类型或入口文件，合并后满屏冲突；
- 每个模块都自己写了一套 `fetch` 封装和相似的 UI 组件，代码迅速腐化；
- Worker 为了让报错消失，把测试全 Mock 掉或者悄悄删掉断言，出现**假绿测试**；
- 一旦出问题，排查并行产出的垃圾代码比自己手写还累。

这套协议的核心思路只有一句话：**先把地基、契约和围栏用单 Agent 打牢，再在严格隔离的边界内放开 `/swarm` 并行，并由独立的只读 `@verifier` 兜底验收。**

---

## 2. 什么时候该用（和不该用）这套协议？

- **强烈推荐**：
  - 多模块中大型项目（前后端分离、Monorepo、多领域服务）
  - 需要连续推进多轮迭代（Feature Waves）、看重长期代码库健康的仓库
  - 上游需求复杂、存在隐含冲突，需要先收敛再动手的任务
- **无需杀鸡用牛刀**：
  - 一次性原型 / Demo 脚本 / 单文件小工具
  - 定位明确的单个 Bug 修复（直接单 Agent 或 `/boost` 即可）

---

## 3. 完整实操节奏：人类只需要做哪几件事？

协议将「人类操作者」的精力集中在**触发、决策、审批与最终验收**上，不需要手把手盯每一行代码。

### 启动前检查（Precondition）
1. 目标仓库已经 `git init` 且当前工作区干净（`git status` 无未提交改动）—— 这是启用 `workspace: "share"` / `"branch"` 隔离以及失败一键回滚的前提。
2. 将协议放到 `docs/swarm-workflow-playbook.md`（**不要**改名为根目录的 `AGENTS.md`）。

### 第一步：用 `/grill-me` 把需求烤熟（Phase 1）
```text
/grill-me Read @docs/swarm-workflow-playbook.md and execute Phase 1 against <需求文档/目标描述>.
```
- **你在这里做什么**：回答 Agent 抛出的 2–3 个真正高影响的业务/架构权衡问题（常规工程默认值 Agent 会自动归类并默认采纳，不浪费你时间）。
- **什么时候算过关**：MVP 范围、`Non-Goals`（明确不做清单）、核心术语与不可逆架构决策全部敲定。

### 第二步：用 `/plan` 建好基座与契约（Phase 2 + W0）
```text
/plan Read @docs/swarm-workflow-playbook.md and execute Phase 0 + Phase 2. Wait for approval before writing files.
```
- **你在这里做什么**：审阅实现方案中的**目录所有权划分**（确认每个 Worker 负责的目录 100% 互斥）、共享契约与校验命令；审批通过后再让 Agent 落地基座代码。
- **为什么要先跑通 W0（Walking Skeleton）**：在并发扩编之前，必须先用单 Agent 跑通包含「类型检查 + Lint 边界 + 隔离测试 + 1 条端到端垂直切片」的最小骨架并打一个干净的 Baseline Commit。
- **老项目（Brownfield）特别提示**：在改造存量代码前，协议要求先写**表征测试（Characterization Tests）**锁住现有行为，再设计重构方案。

### 第三步：用 `/swarm` 受控并行 + `@verifier` 独立验收（Phase 3）
```text
/swarm Read @docs/swarm-workflow-playbook.md and execute Phase 3 for the approved wave plan. Stop before git commit.
```
- **推荐规模**：代码风格刚稳定时先用 **2–3 个 Worker + 1 个 `@verifier`**；目录结构非常规整后再扩到 4–6 个。
- **为什么 `@verifier` 必须是只读且独立的**：写代码的 Worker 天生有「让自己的改动尽快通过」的倾向；独立的只读 `@verifier` 会按清单逐项审计：
  1. `git diff` 是否越权修改了禁止触碰的共享文件；
  2. 是否存在重复造轮子（Duplicated Code）；
  3. 测试数量是否合理增长、有没有削弱旧断言、是否至少有一条无 Mock 集成/E2E 路径通过；
  4. 完整的 `typecheck && lint && test && build` 是否 0 报错。
- **交付与提交**：Coordinator 会在提交前输出一屏以内的交付摘要（模块/数据流图 + 1–3 条你可以亲自验证的路径 + 遗留风险）。你确认无误后再本地 commit，永远不要让 Agent 自动 push。

### 第四步：定期整理重构 + 缺陷固化飞轮（Phase 4）

每交付 **2–3 个特性波次**后，主动触发一次「零新功能」的整理重构波次（W2）：
```text
Read @docs/swarm-workflow-playbook.md and execute Phase 4.1 (Consolidation Wave). No new features.
```

当你在任何时候感觉对系统现状失去掌控，可以随时要一张一屏架构快照：
```text
Pause implementation. Output a 1-screen current system map: active modules, data flows, verifiable user paths, and known risks.
```

每当 Agent 犯了一类**可能再次发生**的错误（比如漏掉鉴权中间件、私自用裸 `fetch`、写了不稳定的共享状态测试），不要修完就算了，立刻触发飞轮把它变成永久防护：
```text
Convert the recurring defect into a deterministic lint/type/test check or a 1-line AGENTS.md rule per Phase 4.2.
```

---

## 4. 常见问题（FAQ）

### Q1：为什么不能直接把 `swarm-workflow-playbook.md` 重命名为根 `AGENTS.md`？
根目录的 `AGENTS.md` 会在**每一次**对话中常驻上下文（Level 1）。如果把 150 多行的多 Agent 编排协议塞进 `AGENTS.md`，不仅会在单文件小任务里白白消耗上下文、稀释核心不变量，还可能诱导单 Agent 过度设计。保持 `AGENTS.md` ≤ 100 行，仅在需要时用 `@docs/swarm-workflow-playbook.md` 按需引入（Level 2），是渐进披露设计的关键。

### Q2：`/swarm` 跑崩了或者合并出问题怎么办？
**千万不要在已经污染的并行产出上继续打补丁！** 协议明确要求：
- 单个 Worker 跑偏：直接 `@worker` 纠偏，或者 `kill` 掉重新干净分配；
- 整个波次出现合并污染或大面积失控：直接 `git reset --hard <wave-baseline-commit>` 回到基线 commit，修正边界后再重跑，往往比救火快得多。

### Q3：多 Agent 并行时如何节省配额 / 提升性价比？
遵循**按复杂度分层选型（Model Tiering）**：
- Coordinator 与 `@verifier` 负责全局拆解、集成和漏洞审计，建议使用高推理能力模型；
- 边界非常清晰、模式高度重复的叶子模块 Worker，可以选用更轻快的高性价比模型。

### Q4：为什么协议强调少写 Markdown 清单，多用 `index.ts`？
手写的「API 列表 / 组件清单」在高速并行开发下不出两天就会过期，而过期文档比没有文档更危险——Agent 会信以为真并调用不存在的签名。以带单行 JSDoc 的 `index.ts` Barrel 文件、TypeScript/Pyright 类型定义和 OpenAPI Schema 作为事实来源，手工文档只保留变化极慢的 `GLOSSARY.md`（领域术语表）与 `docs/adr/`（架构决策记录）。
