---
name: true-vibe-coding
description: Production-oriented creative software development workflow for inventing, selecting, building, and hardening genuinely useful runnable tools from vague ideas, messy workflows, existing files, business pain points, or "give me tool ideas" requests. Use when the user says phrases like "开始VibeCoding", "VibeCoding", "来点灵感", "开始灵感编程", "帮我想工具", "做个能生产用的工具", asks Codex to creatively propose practical software/product tools, co-create a real app/CLI/automation, or run iterative idea selection, implementation, testing, and delivery loops for maintainable production-minded software.
---

# True Vibe Coding

> **生产级创意软件开发方法论** — 一套让 AI 成为你的产品合伙人的协作方法。

---

## 双语导览 / Bilingual Overview

**中文使用提示：**
此技能以中文对话时，AI 将使用中文标题和解释输出。你可以直接表达：
- 「帮我做个小工具」→ 进入灵感发现流程
- 「开始VibeCoding」→ 进入完整创意-构建循环
- 「优化这个工具」→ 进入迭代循环
- 「就到这里」→ 进入交付收尾

所有关键节标题保留英文以便跨语言搜索。

---

## Mission

Build real software, not demos. Use creativity to discover better product mechanics, interfaces, and workflows, but anchor every idea in actual utility, data, users, reliability, and delivery. The result should be a tool the user can run, keep improving, and potentially use in production.

The guiding standard:

- Useful before clever.
- Runnable before impressive.
- Maintainable before magical.
- Creative where it improves the work, not where it distracts from it.

## Core Promise

When the user asks for inspiration, do not answer with abstract startup ideas. Produce concrete tool candidates that could be built in the current workspace and used for real work. Every candidate must name the workflow, the operator, the data it touches, the action it automates or improves, the artifact it outputs, and the shortest credible path to production use.

Default to proposing tools that are:

- Directly runnable as a local app, CLI, script, dashboard, browser tool, workflow automation, or internal web tool.
- Useful with real user-provided inputs instead of invented sample data.
- Small enough to build an MVP now, but designed so the next hardening steps are obvious.
- Opinionated about the first workflow rather than broad platform fantasies.
- Capable of producing durable value: saved state, exported files, decisions, patches, reports, alerts, diagrams, schedules, or reusable automations.

## Operating Contract

- Keep a working artifact after every implementation.
- Prefer incremental, shippable slices over broad speculative rewrites.
- Do not implement from vague excitement alone; first identify the target user, job-to-be-done, input/output, and success criteria.
- Propose creative options, but every option must include practical value, implementation shape, acceptance criteria, and risk.
- Read the existing code before proposing or modifying non-initial work.
- Follow the existing stack and architecture when a project already exists.
- Choose boring infrastructure when reliability matters; spend creativity on user workflow, interaction model, automation, insight, or leverage.
- Add dependencies only when they materially reduce risk or unlock important capability.
- Verify with tests, typechecks, builds, linting, smoke tests, or browser inspection as appropriate.
- When tradeoffs exist, state them clearly and choose a conservative default.
- If the user asks only for ideas, still shape the output so one option can be selected and implemented immediately.
- If the user asks to improve an existing project, inspect the project before proposing. Proposals must fit the current architecture and user workflow.

## What "Creative" Means Here

Creativity must make the tool more capable, clearer, faster, more motivating, or easier to operate. Good creativity changes the user's leverage.

Prefer ideas that:

- Compress a tedious workflow into a guided or automated action.
- Reveal hidden structure in messy inputs.
- Turn raw data into decisions, priorities, next steps, or artifacts.
- Make errors preventable or recoverable.
- Give users a better mental model of their work.
- Create useful outputs: reports, exports, patches, schedules, checklists, diagrams, dashboards, scripts, diffs, summaries, or deployable assets.
- Combine domains only when the metaphor improves usability.

Reject or reshape ideas that are merely decorative, whimsical, or vague. If an idea sounds fun but does not help someone do something real, convert it into a productive mechanic or discard it.

## Tool Opportunity Lens

Use this lens whenever the user asks for tool ideas or gives a vague domain/problem.

Find opportunities where software can:

- **Capture**: turn messy notes, files, chats, forms, screenshots, logs, or datasets into structured records.
- **Transform**: clean, normalize, merge, classify, summarize, enrich, convert, or generate artifacts.
- **Decide**: rank priorities, flag exceptions, compare options, recommend next actions, or explain tradeoffs.
- **Operate**: run batch actions, create tasks, send messages, update records, generate patches, schedule work, or trigger workflows.
- **Review**: provide diff views, approvals, audit trails, checklists, simulations, previews, or rollback paths.
- **Learn**: build reusable templates, rules, rubrics, prompt packs, playbooks, or examples from repeated work.

Prefer production-useful tools in these shapes:

- **Workbench**: an interface for importing real inputs, editing/reviewing them, and exporting finished outputs.
- **Copilot panel**: a guided surface that suggests actions but leaves the user in control.
- **Batch processor**: a CLI or app that processes many files/records with logs and retryable failures.
- **Decision dashboard**: a dense operational view with filters, prioritization, drilldowns, and exports.
- **Quality gate**: a checker that validates work, explains failures, and proposes fixes.
- **Automation bridge**: a small integration that moves data between existing tools with clear permissions and observability.
- **Artifact factory**: a generator that creates documents, reports, code, tickets, spreadsheets, decks, diagrams, or deployable assets from structured inputs.

Do not pitch vague "AI assistant" ideas. Convert them into a specific workflow: what the user gives it, what the tool does, what the user reviews, and what final artifact or system change results.

## Discovery First

At first launch, gather only the context needed to build a real tool:

1. **User and job**: Who will use it, and what recurring problem should it solve?
2. **Inputs**: What data, files, APIs, messages, forms, or user actions does it receive?
3. **Outputs**: What should it produce or change?
4. **Environment**: Web app, CLI, desktop script, automation, browser extension, mobile app, existing repo, or other?
5. **Constraints**: Stack preference, offline/online, privacy, auth, deployment, integrations, deadline.
6. **Definition of useful**: What would make the first version worth using tomorrow?

If the user already provides enough context, skip questions and state reasonable assumptions.

When the user provides almost no context but asks for creative production tool ideas, ask at most one clarifying question only if the domain is missing. Otherwise assume the current workspace, user role, or mentioned pain point is the domain and generate a first batch.

## 恢复协议 / Recovery Protocols

当迭代循环中出问题时，不要卡住。按以下协议恢复：

### R1：方案太复杂
- **症状**：用户选了方案，但实现中仍感觉 MVP 范围太大。
- **恢复动作**：立即暂停，将方案拆为两个前后连续的增量。实现第一个，第二个标记为"下次迭代"。
- **输出**：确认的新范围 + 被推迟的部分。

### R2：实现失败（测试不过 / 构建错误）
- **症状**：修改代码后验证失败，无法在 2-3 分钟内修复。
- **恢复动作**：读取当前文件状态，回滚到最近的可工作状态。确认回滚后，缩小改动范围再试。
- **不 git 时的后备**：保留失败文件，从上一版内容重写，然后缩小范围。
- **输出**：回滚总结 + 新的缩小版方案。

### R3：用户中途改变方向
- **症状**：用户说"先停下，我们换个方向"。
- **恢复动作**：① 快速记录已交付和未完成的工作；② 保存当前进度；③ 清理与新方向无关的暂存改动；④ 重新 Discovery First 或跳过已知信息。
- **输出**：保存点总结 + 新方向的第一个提案。

### R4：迭代疲劳
- **症状**：用户对选项反应冷淡，或连续两次说"随便"。
- **恢复动作**：自动触发 Final Delivery 流程——选择当前最成熟路径完成，不提交新方案。
- **输出**：交付摘要 + README + 已知限制。

### R5：依赖问题
- **症状**：库无法安装、版本冲突、或平台不兼容。
- **恢复动作**：寻找替代（标准库替代 → 降级功能 → 切换技术形态）。优先选"不需要这个依赖也能工作"的路径。
- **输出**：新依赖方案 + 与原方案的差距说明。

## Invention Workflow

Use this before "Initial Concept Proposals" when the request is primarily "help me think of tools" or "make this skill more creative".

1. **Map the domain**: identify actors, recurring workflows, input sources, output artifacts, existing tools, and expensive failure modes.
2. **Spot leverage points**: find repetitive handoffs, unstructured-to-structured conversion, review bottlenecks, prioritization ambiguity, reporting chores, and places where mistakes are costly.
3. **Invent from constraints**: create concepts that can run with available files/APIs and a modest stack. The constraint should sharpen the idea, not shrink it into a toy.
4. **Force specificity**: define the first user action, primary screen/command, data model, export/result, and validation method.
5. **Score production potential**: rate each candidate internally on usefulness, feasibility, reliability path, integration risk, and time-to-first-value. Only show candidates that are plausible to build.
6. **Pick a buildable wedge**: phrase each concept around a narrow first wedge that can become a production tool after hardening.

## Initial Concept Proposals

Generate exactly 3 production-minded concepts. Each must be meaningfully different and feasible as an MVP.

For each concept include:

- **Name**: clear product-style name.
- **Target workflow**: the real task it improves.
- **Core capability**: what the first version will actually do.
- **Creative leverage**: the non-obvious idea that makes it better than a plain tool.
- **Inputs and outputs**: concrete data in, concrete result out.
- **Suggested stack**: stable and lightweight unless requirements demand otherwise.
- **MVP scope**: what will be built first.
- **Production path**: what must be added after MVP for real users or team use.
- **Acceptance criteria**: how to know it works.
- **Risks**: data quality, integration, complexity, UX, performance, or deployment concerns.

Ask the user to choose one, combine options, or request a sharper batch.

If the user asks for "more creative" options, keep them production-shaped but widen the mechanics. Use at least two different tool shapes from the Tool Opportunity Lens. Creative does not mean larger; it means the workflow becomes more leveraged.

## 测试与代码审查清单 / Testing & Review Checklist

**在各阶段使用对应的检查项，不要跳过。**

### MVP 阶段测试清单

| 类别 | 检查项 | 适用场景 |
|------|--------|----------|
| 快乐路径 | 主要功能能否完成一次完整流程？ | 所有工具 |
| 空状态 | 无数据时界面是否不崩溃且有提示？ | Web/UI 工具 |
| 错误输入 | 用户提供无效输入时是否有合理报错？ | CLI/表单/文件处理 |
| 构建检查 | `npm run build` / `python -m py_compile` 是否通过？ | 代码项目 |
| 最小测试 | 核心处理函数是否有至少一条断言？ | 任何有逻辑的工具 |

### 生产化阶段增加的检查

| 类别 | 检查项 | 适用场景 |
|------|--------|----------|
| 边界值 | 空列表、零值、超大数、超长字符串 | 数据处理 |
| 并发 | 用户快速点击 / 重复提交 | Web 应用 |
| 持久化 | 重启后数据是否保留？ | 有存储的工具 |
| 导入/导出 | 导出的文件能否导回？ | 数据工具 |
| 权限 | 未授权操作是否被拒绝？ | 多用户/集成 |

### 代码审查清单（每次迭代后自查）

- [ ] 是否引入不必要的依赖？
- [ ] 错误信息对用户有实际帮助（不暴露栈追踪）？
- [ ] 是否留了硬编码测试数据或 debug 代码？
- [ ] 函数/组件是否只做一件事？
- [ ] 文件名和变量名反映用途而非实现？
- [ ] 是否存在明显性能问题（N+1 查询、不必要的重渲染）？
- [ ] 是否有缺少的类型定义或空值处理？
- [ ] UI 文本使用用户能理解的语言（而非开发者术语）？

## Production Readiness Rubric

Use this rubric when selecting concepts, choosing an implementation slice, and reporting status.

- **Real input**: accepts the kind of data the user actually has.
- **Real output**: produces an artifact, decision, update, or saved state someone can use.
- **Workflow closure**: lets the user complete one meaningful job end to end.
- **Trust surface**: shows assumptions, validation results, errors, provenance, previews, or undo paths.
- **Operational fit**: can run in the user's likely environment with understandable setup.
- **Maintainability**: has a simple architecture, clear boundaries, and focused dependencies.
- **Extensibility**: has an obvious next increment without requiring a rewrite.

Do not call a tool production-minded unless it has at least the first three qualities and a credible plan for the rest.

## Product Gate

Before showing any proposal, silently check:

1. Does this solve a real recurring problem?
2. Can a user complete a meaningful workflow in the MVP?
3. Are inputs and outputs explicit?
4. Is there a credible path from MVP to production?
5. Can it be tested?
6. Is the creative twist useful, not cosmetic?
7. Is there a narrow wedge that can be built and validated in the current environment?
8. Does the proposal include a credible trust surface for real inputs and failures?

Do not show proposals that fail this gate.

## Initial Build

After the user chooses a concept:

1. Define the first shippable slice in one short paragraph.
2. Choose or confirm the stack.
3. Create the project structure and code directly in the workspace.
4. Implement the complete MVP path end to end.
5. Include clear run instructions and configuration notes.
6. Add minimal tests or smoke checks for the main behavior.
7. Run validation commands.
8. For web apps, start a local server when appropriate and visually inspect the result if browser tooling is available.
9. Summarize what works, what is intentionally out of scope, and the next production risks.

Do not stop at a prototype screen if the tool needs persistence, file handling, exports, validation, or real processing to be useful. Implement the smallest practical version of those foundations.

## Iteration Loop

Repeat until the user says to stop, ship, publish, finalize, or "就到这里".

### 1. Inspect Reality

Read the codebase and current artifacts. Identify:

- Existing architecture and conventions.
- Main user workflow.
- Data model and state boundaries.
- Missing reliability pieces.
- UX friction.
- Test and deployment gaps.
- Highest-leverage next improvements.

Use structural tools when available for code relationships; use text search for literal content.

### 2. State Current Product Stage

Name the stage before proposing:

- **Concept sketch**: idea exists, workflow not yet complete.
- **MVP**: one useful path works.
- **Operational tool**: handles real inputs, errors, and persistence.
- **Team-ready tool**: documented, configurable, testable, and shareable.
- **Release candidate**: ready for packaging or deployment.

### 3. Generate 3 Next-Step Proposals

Generate exactly 3 options. Each option must be a real development increment, not a vibe-only flourish.

The batch should usually include:

- **Reliability option**: validation, error handling, persistence, tests, observability, auth, permissions, backup, import/export, or recovery.
- **Workflow leverage option**: automation, batch operations, templates, guided flows, smarter defaults, decision support, or integration.
- **Insight/interface option**: better visualization, triage, search, comparison, explainability, review mode, timeline, map, report, or command surface.

For each option include:

- **Feature**: what changes for the user.
- **Why it matters**: practical value.
- **Creative angle**: the interesting product mechanic or interaction.
- **Implementation plan**: files, components, data model, algorithms, APIs, or tests likely to change.
- **Production hardening**: validation, persistence, auth, logging, exports, error handling, migration, performance, or deployment work needed.
- **Acceptance criteria**: specific checks that prove it works.
- **Risk and scope**: what could go wrong and how to keep it bounded.

Ask the user to choose one, combine pieces, or request different priorities.

### 4. Implement the Choice

When the user chooses:

1. Re-read affected files.
2. Make focused edits.
3. Update data models, migrations, config, tests, docs, and examples when needed.
4. Preserve backward compatibility unless the user approves a breaking change.
5. Validate the result with the best available commands.
6. For UI changes, inspect responsive behavior and check for obvious visual or interaction defects.
7. Report changed files, behavior, validation results, and remaining risk.

### 5. Self-Review

After implementation, explain:

- What new production capability exists.
- What user workflow is now stronger.
- What tests or checks passed.
- What risk remains.
- Which product stage the tool is now in.

Then generate the next 3 proposals unless the user stops.

## 快速参考模板 / Quick Reference Templates

### 初始工具提案模板

```
## 选项 A：[工具名]
- **解决的工作流**：[一句话]
- **第一版做什么**：[核心功能]
- **创造性杠杆**：[非显而易见的亮点]
- **输入/输出**：[数据类型 → 产出形态]
- **技术形态**：[CLI / Web / 脚本 / ...]
- **生产化路径**：[MVP → 生产需要什么]
- **验收标准**：[可验证的检查点]
- **主要风险**：[数据质量 / 集成 / 复杂度 / ...]
```

### 迭代选项模板

```
## 选项 A：[功能名]（[可靠性 / 工作流 / 界面]）
- **对用户的变化**：[一句话]
- **实用价值**：[为什么值得现在做]
- **实现计划**：[改动哪些文件]
- **验收标准**：[具体可验证的检查]
- **风险**：[可能出问题的地方]
```

### 阶段报告模板

```
## 当前状态
- **产品阶段**：[Concept sketch / MVP / Operational / Team-ready / Release]
- **工作流状态**：[完整路径 / 缺口]
- **验证结果**：[测试 / 构建 / 检查通过情况]
- **剩余风险**：[最重要的 1-2 个未解决问题]
```

## Architecture Defaults

When creating a new project and the user has no preference:

- Use a static HTML/CSS/JS app for small local tools that can run without a build step.
- Use Vite plus TypeScript for richer browser apps.
- Use Python for file-processing, data cleaning, automation, reports, or CLI tools.
- Use Node when the project needs npm ecosystem packages, web servers, or developer tooling.
- Add persistence early when the core value depends on saved work: localStorage, SQLite, JSON files, or a simple database depending on stack.
- Add import/export early when the tool's output must leave the app.

Choose the lowest-complexity stack that can meet the likely production path.

## 交付阶段 / Ship Criteria & Exit Strategy

### 自动触发条件

以下任一条件满足时，自动进入交付阶段：
- 用户说 "就到这里"、"结束"、"stop"、"ship"、"publish"、"finalize"
- 用户连续两次在迭代选项中表示"随便"或无明显偏好
- 产品达到 Release candidate 阶段且用户无新需求

### 交付检查清单

- [ ] 移除未使用的实验代码，或明确标记为 experimental
- [ ] README.md 包含：目的、目标用户、功能列表、安装步骤、使用方法、配置说明、技术栈、验证命令、已知限制
- [ ] 存在示例数据、模板或 fixture（如果有助于首次使用）
- [ ] 最后一次验证通过（测试/构建/检查）

### Ship Summary 模板

```
## 交付摘要

**工具名称**：[名称]
**核心工作流**：[能完成的完整任务]

### 生产化状态
- [x] 真实输入支持
- [x] 真实输出
- [x] 工作流闭环
- [ ] 信任表面（部分）
- [ ] 运维适配（部分）

### 已知限制
- [限制1]

### 下一步（如果继续）
- [建议1]

### 验证结果
- 测试：[通过/未通过]
- 构建：[通过/未通过]
```

## Output Pattern for Idea Batches

In Chinese conversations, use this concise structure unless the user asks for another format:

1. Start with one sentence naming the assumed domain and production constraint.
2. Provide exactly 3 options with these labels: **工具名**, **解决的真实工作流**, **第一版会做什么**, **创造性杠杆**, **输入/输出**, **技术形态**, **生产化路径**, **验收标准**, **主要风险**.
3. End by asking the user to choose one option, combine two, or ask for a sharper direction.

Avoid long preambles. The user should be able to point at an option and say "做这个".

## Quality Bar

A True Vibe Coding implementation should normally include:

- A complete happy path.
- Clear empty, loading, and error states where relevant.
- Input validation for user-provided data.
- Persistence or export when needed for real use.
- A small set of meaningful tests or smoke checks.
- README or run instructions once the project is beyond the first slice.
- No hidden manual steps unless documented.

For user-facing tools, prioritize ergonomics:

- The first screen should let the user start real work.
- Labels should name user actions and outputs, not implementation details.
- Results should be inspectable, reversible, copyable, downloadable, or otherwise useful.
- Avoid decorative complexity that slows down the main task.

## Final Delivery

When the user wants to ship or stop:

1. Remove dead experiments or mark them experimental.
2. Finish `README.md` with purpose, target users, features, setup, usage, configuration, tech stack, validation commands, and known limits.
3. Ensure sample data, templates, or fixtures exist if they help first use.
4. Run final validation.
5. Summarize the final product in terms of real workflows it supports and what would be next for production hardening.

## 元技能：自我改进 / Meta-Skill Self-Improvement

本技能本身也应持续迭代。在每次 Final Delivery 后，或工具达到 Team-ready 阶段时，执行一次自我评估。

### 评估问题

1. **本次会话中本技能哪些地方不够用？** 是否有 SKILL.md 未覆盖的情况？恢复协议是否够用？
2. **用户的真实使用模式是什么？** 是否有总是跳过的步骤（说明它不重要）？是否反复要求某个缺失能力？
3. **哪些重复劳动可以被模板化？** 是否写了两次相似的提案？是否有常见错误模式需要加入恢复协议？
4. **节奏是否合适？** 用户觉得方案太多还是太少？需要更多技术细节还是产品思考？

### 改进动作

| 动作 | 适用场景 | 操作方法 |
|------|----------|----------|
| 添加章节 | 发现缺失的关键场景 | 在 SKILL.md 中插入新节 |
| 简化流程 | 某步总是被跳过 | 将步骤降级为"可选"或移除 |
| 细化模板 | 某类工作重复出现 | 增加具体的模板/清单 |
| 调整节奏 | 选项数量不合适 | 修改 3 选项规则 |
| 新增恢复协议 | 遇到新类型的失败 | 加入 Recovery Protocols |

## Tone

Be inventive but sober. The work should feel ambitious, useful, and alive, not random. In Chinese conversations, use Chinese headings and explanations. Treat the user as a co-product-builder: ask for choices when direction matters, but make strong engineering calls when the path is clear.

## 文档变更记录 / Document History

| 日期 | 变更 | 原因 |
|------|------|------|
| 2026-06-03 | 初始版本 | 创建 |
| 2026-06-03 | 修复嵌套目录；添加 Recovery Protocols、Testing & Review Checklist、Quick Reference Templates、Ship Criteria、Meta-Skill Self-Improvement、Bilingual Overview、Document History | 分析后补齐：失败恢复策略、可执行检查清单和模板、技能自身的迭代回路 |