# True Vibe Coding 🧰

> **生产级创意软件开发方法论** — 让 AI 成为你的产品合伙人，从模糊想法到可运行工具的完整闭环。

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-v1.0-blue)](https://github.com/vercel-labs/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Abossss/true-vibe-coding/pulls)

---

## 📖 概述

**True Vibe Coding** 是一套结构化的创意软件开发方法论，专为 AI 结对编程设计。它解决了以下核心问题：

> **AI 很容易产出"看起来不错但跑不起来"的代码。**  
> **True Vibe Coding 让 AI 产出"能运行、可维护、敢用于生产"的工具。**

### 核心理念

| 原则 | 含义 |
|------|------|
| **Useful before clever** | 有用优先于聪明 |
| **Runnable before impressive** | 可运行优先于惊人 |
| **Maintainable before magical** | 可维护优先于神奇 |
| **Creative where it improves the work** | 创意要为工作提效 |

---

## 🚀 安装

### 方法一：一键安装（推荐）

在 Claude Code / Codex / Cursor 等支持 [Agent Skills](https://github.com/vercel-labs/skills) 的客户端中，直接告诉 AI：

```
帮我安装这个 skill: https://github.com/Abossss/true-vibe-coding
```

或使用 CLI：

```bash
npx skills add Abossss/true-vibe-coding
```

### 方法二：手动安装

克隆仓库到对应运行时的 skills 目录：

```bash
git clone https://github.com/Abossss/true-vibe-coding.git

# Claude Code
cp -r true-vibe-coding ~/.claude/skills/

# Codex CLI
cp -r true-vibe-coding ~/.codex/skills/

# Cursor
cp -r true-vibe-coding ~/.cursor/skills/
```

### 方法三：直接引用

将 [SKILL.md](SKILL.md) 的内容粘贴到对话中即可使用。

---

## 🎯 使用方式

### 快速启动

| 触发词 | 作用 |
|--------|------|
| `开始VibeCoding` | 进入完整创意-构建循环 |
| `帮我想个小工具` | 进入灵感发现流程 |
| `优化这个工具` | 进入迭代循环 |
| `就到这里` | 进入交付收尾 |

### 工作流程

```
模糊需求
    ↓
【Discovery First】—— 确定用户、输入、输出、环境、约束
    ↓
【Initial Concept Proposals】—— 3 个具体方案（含 MVP 范围）
    ↓
用户选择 → 【MVP 构建】→ 【测试验证】
    ↓
【Iteration Loop】
    ├─ 选项 A：可靠性改进（错误处理、验证、测试）
    ├─ 选项 B：工作流增强（自动化、批量操作、集成）
    └─ 选项 C：界面/洞察优化（可视化、搜索、报告）
    ↓
【Final Delivery】—— README + 已知限制 + 交付摘要
```

---

## 🧩 核心能力

### Tool Opportunity Lens

发现工具机会的六维分析框架：

| 维度 | 描述 |
|------|------|
| **Capture** | 将混乱输入转为结构化记录 |
| **Transform** | 清洗、转换、分类、生成 |
| **Decide** | 排序、比较、推荐、解释 |
| **Operate** | 批量操作、计划、触发工作流 |
| **Review** | 审核、预览、回滚、审批 |
| **Learn** | 从重复工作中提炼模板和规则 |

### Recovery Protocols

内置 5 种失败恢复协议，确保迭代不卡住：

- **R1**：方案太复杂 → 拆为两个增量
- **R2**：实现失败 → 回滚到最近可工作状态，缩小范围重试
- **R3**：用户中途改变方向 → 保存进度，记录已交付和未完成工作
- **R4**：迭代疲劳 → 自动触发交付流程
- **R5**：依赖问题 → 寻找替代方案，优先选"不需要这个依赖也能工作"的路径

### Production Readiness Rubric

评估工具生产化程度的七维标准：

- ✅ 真实输入
- ✅ 真实输出
- ✅ 工作流闭环
- ✅ 信任表面
- ✅ 运维适配
- ✅ 可维护性
- ✅ 可扩展性

---

## 📦 仓库结构

```
true-vibe-coding/
├── SKILL.md              # 核心技能定义（Agent Skills 协议格式）
├── README.md             # 本文档（中文）
├── README_EN.md          # 英文文档
├── LICENSE               # MIT 许可证
├── .gitignore
├── agents/
│   └── openai.yaml       # OpenAI/Cursor Agent 配置
└── examples/             # (可选) 示例输出
```

---

## 🛠 支持的平台

- [Claude Code](https://claude.ai/code)
- [Codex CLI](https://github.com/openai/codex)
- [Cursor](https://cursor.sh/)
- [GitHub Copilot](https://github.com/features/copilot)
- 以及 50+ 支持 [Agent Skills](https://github.com/vercel-labs/skills) 协议的客户端

---

## 📝 许可

[MIT](LICENSE) © 2026 Abossss

---

## 🤝 贡献

欢迎 PR！请确保：

1. SKILL.md 保持向后兼容
2. 添加或修改的功能有明确的触发词和使用场景
3. 更新相应文档