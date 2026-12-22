<div align="center">

# oh-my-antigravity

**面向 Antigravity 的实战工程协议、工作流指南、Starter 模板与高阶使用技巧合集**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Built for Antigravity](https://img.shields.io/badge/Built%20for-Antigravity-6366f1.svg)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![GitHub Stars](https://img.shields.io/github/stars/GreedyWhale/oh-my-antigravity?style=social)](https://github.com/GreedyWhale/oh-my-antigravity)

**简体中文** | [English](./README.en.md)

[快速开始](#-快速开始) · [内容目录](#-内容目录) · [核心工作流](#-核心工作流全景) · [命令速查](#-antigravity-模式速查) · [设计原则](#-核心设计原则) · [参与贡献](#-参与贡献)

</div>

---

## ✨ 为什么创建这个仓库？

在小型脚本或单文件任务中，直接与 AI Coding Agent 对话通常就能拿到不错的结果；但一旦进入**多模块、长周期、需要多人或多 Agent 协同的真实工程仓库**，缺乏约束的 AI 编码很快就会遇到几类典型失控：

- **上下文腐化（Context Decay）**：长会话与臃肿的提示词文档导致 Agent 遗忘约束、注意力漂移。
- **契约漂移（Contract Drift）**：并行修改共享类型/Schema 引发连锁破坏。
- **假绿测试（Fake-Green Tests）**：过度 Mock 或削弱已有断言，测试全绿但真实链路失效。
- **文档与代码脱节（Stale Docs）**：手写接口清单很快过期，反过来误导 Agent 生成错误代码。

`oh-my-antigravity` 沉淀了一套经过实战打磨的 **Antigravity 使用范式**：将「给 Agent 严格执行的 RFC 风格协议」、「给人类理解的实战指南」以及「拿来即用的项目模板」清晰分层，帮助你把 Antigravity 从单兵聊天助手升级为可预测、可验收、质量可持续复利的工程协作体系。

---

## 📚 内容目录

| 资源 | 类型 | 面向读者 | 核心用途 |
| :--- | :--- | :--- | :--- |
| [`docs/swarm-workflow-playbook.md`](./docs/swarm-workflow-playbook.md) | 工程协议 | **Agent（主）** / 人类触发 | `/grill-me` → `/plan` → `/swarm` 多 Agent 协同执行的完整 RFC-2119 协议（按需 `@` 引用） |
| [`docs/guides/swarm-workflow-guide.md`](./docs/guides/swarm-workflow-guide.md) | 实战指南 | **人类开发者** | 深度拆解波次模型（W0–W3）、隔离原则、`@verifier` 独立验收与常见踩坑避雷 |
| [`rules/communication-guardrails.md`](./rules/communication-guardrails.md) | 全局规则 | **Agent（常驻生效）** | 最高优先级沟通与防漂移规范（6 条规则）：防 Skill 模板劫持、零事实丢失的大白话表达、拒绝生硬直译与装腔黑话、只给唯一推荐、纠错零道歉直奔根因 |
| [`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md) | 全局规则 | **Agent（常驻生效）** | 跨会话 / 子代理 / `/swarm` / 自动化交接提示词规范：先查真实文档再写指令、强制写明模式、校验命令、可写白名单与遇歧义熔断规则 |
| [`templates/AGENTS.md`](./templates/AGENTS.md) | Starter 模板 | **项目根目录** | 符合渐进披露原则（≤ 100 行）的项目级 `AGENTS.md` 最小化起手模板 |

> 💡 **为什么协议用英文、指南用中文？**
> `docs/swarm-workflow-playbook.md` 刻意保持为精炼的英文 RFC-2119 规范（`MUST` / `MUST NOT` / `SHOULD`），兼顾指令遵循精度与 Token 效率；面向人类开发者的原理解读与落地示例则放在 [`docs/guides/`](./docs/guides/) 中，避免二者混写导致协议膨胀。

---

## 🚀 快速开始

只需 3 步，即可在你的任意 Git 仓库中启用 `/grill-me` → `/plan` → `/swarm` 工程协议。

### 1. 拉取协议与根规则模板

确保目标仓库已经初始化 `.git` 且工作区干净，然后执行：

```bash
mkdir -p docs

# 下载按需加载的 Agent 执行协议（请勿重命名为根 AGENTS.md）
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/docs/swarm-workflow-playbook.md \
  -o docs/swarm-workflow-playbook.md

# 可选：下载精简的根目录 AGENTS.md 起手模板
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/templates/AGENTS.md \
  -o AGENTS.md

# 可选：下载常驻规则作为项目级或全局规则
mkdir -p .agents/rules
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/rules/communication-guardrails.md \
  -o .agents/rules/communication-guardrails.md
curl -fsSL https://raw.githubusercontent.com/GreedyWhale/oh-my-antigravity/main/rules/handoff-prompt-discipline.md \
  -o .agents/rules/handoff-prompt-discipline.md
```

> 💡 如果希望这两条规则在**所有项目**全局生效，可直接将 [`rules/communication-guardrails.md`](./rules/communication-guardrails.md) 与 [`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md) 的内容粘贴到 Antigravity 的全局规则（User Rules / `~/.gemini/config/rules/`）中。

### 2. 适配你的 `AGENTS.md`

打开根目录的 `AGENTS.md`，将占位符替换为你项目的真实配置（建议严格控制在 100 行以内）：
- 统一的校验命令（例如 `pnpm typecheck && pnpm lint && pnpm test && pnpm build`）
- 不可妥协的工程不变量（鉴权路由工厂、禁止裸 `fetch`、2 次失败熔断等）
- 5–8 个指向 `index.ts` / `GLOSSARY.md` / `docs/adr/` 的领域索引指针

### 3. 在 Antigravity 中分阶段触发

直接复制以下命令在 Antigravity 对话框中执行：

```text
# 阶段 1：需求对齐与边界收敛（不写生产代码）
/grill-me Read @docs/swarm-workflow-playbook.md and execute Phase 1 against <需求文档或目标描述>.

# 阶段 2：架构规划、共享契约与基线落地（写文件前先审批）
/plan Read @docs/swarm-workflow-playbook.md and execute Phase 0 + Phase 2. Wait for approval before writing files.

# 阶段 3：多 Agent 并行实现与独立 @verifier 验收（提交前暂停等待确认）
/swarm Read @docs/swarm-workflow-playbook.md and execute Phase 3 for the approved wave plan. Stop before git commit.
```

> 📖 想要了解每一步背后的设计逻辑、何时该用单 Agent、何时启动整理重构波次（W2），请阅读完整指南：[**多 Agent 工程协同实战指南**](./docs/guides/swarm-workflow-guide.md)。

---

## 🔄 核心工作流全景

```mermaid
flowchart LR
    P1["Phase 1: /grill-me<br/>需求对齐 & 边界收敛"]
    P2["Phase 2: /plan<br/>契约基线 & W0 骨架"]
    P3["Phase 3: /swarm<br/>目录隔离并行开发"]
    V["独立 @verifier 验收<br/>越权 / 重复 / 假绿审计"]
    P4["Phase 4: W2 整理重构<br/>& 缺陷预防飞轮"]

    P1 -->|"Exit Gate:<br/>MVP / Non-Goals / ADR"| P2
    P2 -->|"Exit Gate:<br/>基线全绿 & Clean Commit"| P3
    P3 --> V
    V -->|"发现缺陷<br/>退回对应 @worker"| P3
    V -->|"0 缺陷签收<br/>人工确认后提交"| P4
    P4 -->|"每 2-3 个特性波次<br/>规则固化入 Lint / AGENTS.md"| P2
```

### 四类波次（Wave Taxonomy）

| 波次类型 | 并发策略 | 核心职责 |
| :--- | :--- | :--- |
| **W0：基座与行走骨架** | 仅单 Agent（禁止 `/swarm`） | 领域模型、鉴权/错误/日志框架、Lint/类型门禁、隔离测试基座 + 1 条端到端垂直切片 |
| **W1：特性交付** | 单 Agent 或 `/swarm` | 稳定契约 + 目录严格互斥下的业务模块并行交付 |
| **W2：整理重构波次** | 仅单 Agent（禁止 `/swarm`） | 每 2–3 个特性波次触发一次，不加新功能，抽离重复 ≥ 2 次的共享模块 |
| **W3：Schema / 契约迁移** | 仅单 Agent（禁止 `/swarm`） | 共享契约或数据库破坏性变更，严格采用 Expand-Contract 并通过全量回归 |

---

## ⚡ Antigravity 模式速查

不同问题规模对应不同的 Antigravity 内置命令，避免「拿大炮打蚊子」或「硬上并行翻车」：

| 命令 / 模式 | 最佳适用场景 | 不建议用于 |
| :--- | :--- | :--- |
| **单 Agent 默认模式** | W0 基座搭建、W2 整理重构、W3 数据库/契约迁移、0→1 探索 | 大规模独立模块并行搬砖 |
| `/grill-me` | 需求模糊、上游文档存在冲突、关键架构权衡尚未敲定 | 需求已完全明确的简单改 Bug |
| `/plan` | 跨多文件修改、需要事先审阅目录边界与波次排期 | 单文件微小改动 |
| `/swarm` | 共享契约稳定、文件所有权 100% 互斥、具备自动化校验命令的并行交付 | 深度重构、数据库迁移、排查并发/性能疑难杂症 |
| `/boost` | 深度单点攻关（竞态条件、内存泄漏、算法或性能退化） | 常规 CRUD 批量开发 |
| `/teamwork` | 跨天、多里程碑的大型绿地项目或整体迁移 | 单次迭代小需求 |
| `/compact` | 大阶段切换时压缩上下文，预防长对话推理衰减 | — |
| `/learn` | 纠正 Agent 行为或解决复杂环境问题后，将经验沉淀为长期规则 | — |

---

## 🧠 核心设计原则

1. **两级渐进披露（Progressive Disclosure）**
   - Level 1：根 `AGENTS.md` 严格控制在 **100 行以内**，只放校验命令、不可妥协的不变量与领域索引入口。
   - Level 2：利用真实代码入口（如带单行 JSDoc 的 `index.ts`）和按需读取的协议文档替代冗长 Markdown 清单，杜绝文档漂移。
2. **机械门禁优于文字说教（Mechanical Gates > Prose）**
   - 优先把架构与安全边界变成编译器类型约束、Import 边界 Lint、默认安全路由工厂；只有机械手段覆盖不到的原则才写进 `AGENTS.md`。
3. **独立 `@verifier` 终结假绿测试（Anti-Fake-Green）**
   - 并行开发必须配备只读 `@verifier`，核查 `git diff` 越权改动、重复造轮子、测试断言被悄悄削弱，并要求至少一条无 Mock 的跨模块集成/E2E 路径通过。
4. **反思飞轮（Retrospective Flywheel）**
   - 遇到可复现的 Agent 缺陷时，不只修症状，而是按优先级固化防护：`编译器/类型约束` → `Lint 边界规则` → `共享测试/运行时工具` → `单行 AGENTS.md 规则`。

---

## 🗂️ 仓库结构

```text
oh-my-antigravity/
├── README.md                              # 中文主页（当前文件）
├── README.en.md                           # English README
├── CONTRIBUTING.md                        # 贡献规范与新增内容指南
├── CHANGELOG.md                           # 版本与内容更新日志
├── LICENSE                                # MIT 开源协议
├── docs/
│   ├── swarm-workflow-playbook.md         # [Agent 协议] 多 Agent 工程执行协议
│   └── guides/
│       └── swarm-workflow-guide.md        # [人类指南] 多 Agent 协同工作流实战解读
├── rules/
│   ├── communication-guardrails.md        # [全局规则] 最高优先级沟通与防漂移规范
│   └── handoff-prompt-discipline.md       # [全局规则] 跨会话与自动化交接提示词规范
└── templates/
    └── AGENTS.md                          # [起手模板] 项目根 AGENTS.md 精简模板
```

---

## 🗺️ 路线图（持续更新中）

本仓库会持续整理作者在日常使用 Antigravity 中的一手实践，计划陆续补充：

- [x] 多 Agent 工程执行协议（`/grill-me` → `/plan` → `/swarm`）与人类实战指南
- [x] 符合渐进披露规范的 `AGENTS.md` Starter 模板
- [x] 防失控协作与沟通全局规则（[`rules/communication-guardrails.md`](./rules/communication-guardrails.md)）
- [x] 跨会话与自动化交接提示词规范（[`rules/handoff-prompt-discipline.md`](./rules/handoff-prompt-discipline.md)）
- [ ] 可直接放入 `.agents/skills/` 的标准 Antigravity **Skills** 合集
- [ ] 常见工程场景的 **Rules / Hooks** 配置模板（边界检查、安全门禁、测试隔离）
- [ ] 上下文管理、Model 分层选型与 Token/配额优化实战笔记

欢迎 **Star / Watch** 本仓库以获取后续更新，也可以在 [Issues](https://github.com/GreedyWhale/oh-my-antigravity/issues) 中提出你希望看到的主题。

---

## 🤝 参与贡献

非常欢迎分享你在 Antigravity 中的有效实践、工作流协议、Skill 模板或改进建议！提交前请阅读 [**贡献指南（CONTRIBUTING.md）**](./CONTRIBUTING.md)。

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源，可自由复制、修改并集成到你的个人或团队仓库中。
