# True Vibe Coding 🧰

> **Production-Grade Creative Software Development Methodology** — A structured workflow that turns vague ideas into runnable, maintainable tools through AI pair programming.

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-v1.0-blue)](https://github.com/vercel-labs/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Abossss/true-vibe-coding/pulls)

---

## 📖 Overview

**True Vibe Coding** is a structured software development methodology designed for AI pair programming. It solves one core problem:

> **AI tends to produce code that "looks good but doesn't run."**  
> **True Vibe Coding makes AI produce tools that actually run, are maintainable, and production-worthy.**

### Core Principles

| Principle | Meaning |
|-----------|---------|
| **Useful before clever** | Utility over cleverness |
| **Runnable before impressive** | Working code over flashy demos |
| **Maintainable before magical** | Clean architecture over magic tricks |
| **Creative where it improves the work** | Creativity must serve productivity |

---

## 🚀 Installation

### Method 1: One-Command Install (Recommended)

In any [Agent Skills](https://github.com/vercel-labs/skills) compatible client (Claude Code, Codex, Cursor, etc.):

```bash
npx skills add Abossss/true-vibe-coding
```

Or simply tell your AI agent: "Install this skill: https://github.com/Abossss/true-vibe-coding"

### Method 2: Manual Install

```bash
git clone https://github.com/Abossss/true-vibe-coding.git

# Claude Code
cp -r true-vibe-coding ~/.claude/skills/

# Codex CLI
cp -r true-vibe-coding ~/.codex/skills/

# Cursor
cp -r true-vibe-coding ~/.cursor/skills/
```

### Method 3: Direct Reference

Paste the contents of [SKILL.md](SKILL.md) directly into your conversation.

---

## 🎯 Usage

### Trigger Phrases

| Phrase | Action |
|--------|--------|
| `Start VibeCoding` | Enter full creative-build loop |
| `I need a tool idea` | Enter inspiration discovery |
| `Improve this tool` | Enter iteration loop |
| `Ship it / Stop here` | Enter final delivery |

### Workflow

```
Vague idea / pain point
    ↓
【Discovery First】— identify user, inputs, outputs, environment, constraints
    ↓
【Initial Concept Proposals】— 3 concrete options with MVP scope
    ↓
User chooses → 【MVP Build】→ 【Test & Verify】
    ↓
【Iteration Loop】
    ├─ Option A: Reliability (error handling, validation, tests)
    ├─ Option B: Workflow (automation, batch ops, integrations)
    └─ Option C: Interface/Insight (visualization, search, reports)
    ↓
【Final Delivery】— README + known limits + ship summary
```

---

## 🧩 Core Capabilities

### Tool Opportunity Lens

A 6-dimension framework for identifying software opportunities:

| Dimension | Description |
|-----------|-------------|
| **Capture** | Turn messy input into structured records |
| **Transform** | Clean, normalize, classify, generate |
| **Decide** | Rank, compare, recommend, explain tradeoffs |
| **Operate** | Batch actions, scheduling, workflow triggers |
| **Review** | Diff views, previews, rollback, approvals |
| **Learn** | Build templates and rules from repeated work |

### Recovery Protocols

5 built-in failure recovery protocols to keep iteration moving:

- **R1**: Overcomplex → Split into two increments
- **R2**: Build failure → Rollback to last working state, retry with reduced scope
- **R3**: Direction change → Save progress, record delivered/incomplete work
- **R4**: Decision fatigue → Auto-trigger final delivery
- **R5**: Dependency issue → Find alternative, prefer "works without this dependency"

---

## 📦 Repository Structure

```
true-vibe-coding/
├── SKILL.md              # Core skill definition (Agent Skills protocol)
├── README.md             # This document (Chinese)
├── README_EN.md          # English documentation
├── LICENSE               # MIT License
├── .gitignore
├── agents/
│   └── openai.yaml       # OpenAI/Cursor Agent configuration
└── examples/             # (Optional) Example outputs
```

---

## 🛠 Supported Platforms

- [Claude Code](https://claude.ai/code)
- [Codex CLI](https://github.com/openai/codex)
- [Cursor](https://cursor.sh/)
- [GitHub Copilot](https://github.com/features/copilot)
- 50+ [Agent Skills](https://github.com/vercel-labs/skills) compatible runtimes

---

## 📝 License

[MIT](LICENSE) © 2026 Abossss

---

## 🤝 Contributing

PRs welcome! Please ensure:

1. SKILL.md remains backward-compatible
2. New features include clear trigger phrases and use cases
3. Documentation is updated accordingly