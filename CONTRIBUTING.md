# 参与贡献（Contributing to `oh-my-antigravity`）

感谢你对 `oh-my-antigravity` 的关注！无论是补充一条经过验证的 Antigravity 实战技巧、新增一个可复用的 Skill / 模板，还是优化现有协议，都非常欢迎提交 Issue 或 Pull Request。

---

## 内容分类与目录约定

为了保持仓库长期清晰、避免「文档膨胀与事实漂移」，请按内容角色放入对应目录：

| 目录 | 定位 | 编写风格建议 |
| :--- | :--- | :--- |
| `docs/<name>-playbook.md` | **面向 Agent 的执行协议**（按需 `@` 引用） | 推荐英文 RFC-2119 风格（`MUST` / `MUST NOT` / `SHOULD`），高信噪比、无废话、有明确 Exit Gate |
| `docs/guides/<name>-guide.md` | **面向人类的指南与深度解读** | 解释原理、适用边界、实操步骤与踩坑案例；不逐行复述协议正文，统一引用协议为单一事实来源 |
| `rules/<name>.md` | **常驻行为与协作规则**（可直接放入 `.agents/rules/` 或全局规则） | 极简高密度、零废话，不含安装说明等干扰 Agent 上下文的文字 |
| `templates/` | **开箱即用的项目配置文件模板** | 精简、带清晰占位符（如 `AGENTS.md` 模板需严格控制在 100 行以内） |
| `skills/<skill-name>/SKILL.md` | **标准 Antigravity Skill**（未来扩展） | 遵循 Antigravity Skill 规范：含 YAML frontmatter（`name`、`description`），可直接复制到项目的 `.agents/skills/` 中使用 |

---

## 质量标准

提交前请自查以下几点：

1. **经过真实项目验证**：优先沉淀在真实仓库中跑通过的经验，避免未经检验的空泛理论。
2. **渐进披露原则**：给 Agent 看的规则必须克制篇幅，不要把整本手册塞进常驻上下文（`AGENTS.md`）。
3. **单一事实来源**：不要在多个文件里复制粘贴同一份长协议，尽量用相对路径互相链接。
4. **同步更新索引**：新增重要协议、指南或模板时，请同步更新 `README.md` 与 `README.en.md` 中的「内容目录」表格，并在 `CHANGELOG.md` 的 `[Unreleased]` 段落中留一条简短记录。

---

## 提交流程

1. Fork 本仓库并基于 `main` 创建特性分支：
   ```bash
   git checkout -b docs/add-my-tip
   ```
2. 按上述目录约定完成编辑，并检查所有相对链接与 Markdown 渲染效果。
3. 推荐使用清晰的 [Conventional Commits](https://www.conventionalcommits.org/) 提交信息：
   - `docs: ...` — 新增或更新协议、指南、README
   - `feat: ...` — 新增可复用的 Skill 或模板
   - `chore: ...` — 仓库结构、CI 或模板维护
4. 提交 Pull Request，并在描述中说明该技巧/协议解决的实际痛点与验证场景。
