# codex-for-agy

**Codex writes the code; Antigravity verifies, reviews, and ships.**

[English](./README.md) | [中文文档](./README.zh-CN.md)

`codex-for-agy` is a lightweight, zero-bloat [Google Antigravity](https://antigravity.google/) plugin that treats **OpenAI Codex CLI** as an autonomous coding & investigation worker reporting back to **Antigravity (AGY)** via a strict 4-section handoff protocol — instead of a blind pass-through wrapper.

## How It Works

```mermaid
flowchart LR
    U[User] -->|/codex-for-agy| AGY["Antigravity (Orchestrator)"]
    AGY -->|"Sharp goal + scope brief\n(async codex exec)"| CX["Codex CLI (Coding Worker)"]
    CX -->|"4-section Handoff (-o)\nSummary / Changes / Ledger / Risks"| AGY
    AGY -->|"Host checks (127.0.0.1 / E2E / MCP)\n+ Cross-model diff review"| CHECK{Blockers?}
    CHECK -->|Yes| RES["cd <dir> && codex exec resume --last\n(up to 2 rounds)"]
    RES --> AGY
    CHECK -->|No| U2["Report to User\n(Commit / PR / Iterate)"]
```

## Why `codex-for-agy`?

| Dimension | Typical Pass-Through Wrappers | `codex-for-agy` |
| :--- | :--- | :--- |
| **Role split** | Forwards Codex output verbatim; host agent steps aside | **Codex builds; AGY owns host checks, cross-model diff review, and final gate** |
| **Context cost** | Raw transcripts or polling scripts bloat context | **Strict 4-section handoff (`-o`) + `git diff --stat`** keeps AGY lean |
| **Async execution** | Custom runner scripts + disk job stores + manual polling | **Native Antigravity background execution** with reactive wakeup |
| **Sandbox limits** | Tests binding `127.0.0.1` (`EPERM`) fail or waste retries | **Stop-on-sandbox-block rule** hands exact commands to AGY for host rerun |
| **Rework loop** | Restarts cold from scratch on review feedback | **`codex exec resume`** continues the existing Codex session (capped at 2 rounds) |
| **Safety guardrails** | Risk of surprise `git commit` or ambient misfires | **No `git commit`/`push` from Codex**, stops for user sign-off, explicit invocation only |

## Prerequisites

- **OpenAI Codex CLI**: `npm install -g @openai/codex` and authenticate with `codex login`
- **Google Antigravity**: Desktop app / IDE, or `agy` CLI

## Installation

### Option 1: `agy` CLI (Recommended)

```bash
git clone https://github.com/hinson0/codex-for-agy.git
agy plugin install ./codex-for-agy
```

### Option 2: Antigravity Desktop / IDE (Global Plugin)

```bash
git clone https://github.com/hinson0/codex-for-agy.git ~/.gemini/config/plugins/codex-for-agy
```

### Option 3: Standalone Skill Only

Copy `skills/codex-for-agy` into your personal skills root (e.g. `~/.agents/skills/` or `~/.gemini/config/skills/`).

## Usage

Because `disable-model-invocation: true` (`allow_implicit_invocation: false`) is set, `codex-for-agy` will never ambush unrelated chats. Invoke `/codex-for-agy` explicitly with what you want done:

- **Fix a bug / implement a feature (TDD)**:
  > `/codex-for-agy Fix the gateway cache invalidation bug in apps/app-plugins and add regression tests.`
- **Read-only diagnosis / research**:
  > `/codex-for-agy Diagnose why template demo scheduling swallows PostgreSQL errors without editing any files.`
- **Native diff review**:
  > `/codex-for-agy Review current uncommitted changes with codex exec review.`

## Repository Layout

```text
codex-for-agy/
├── plugin.json                         # Antigravity plugin manifest
├── assets/
│   └── logo.svg                        # Dual-theme plugin icon
├── README.md                           # English documentation
├── README.zh-CN.md                     # Chinese documentation
├── LICENSE                             # MIT License
└── skills/
    └── codex-for-agy/
        ├── SKILL.md                    # Core orchestration & handoff protocol
        └── agents/
            └── openai.yaml             # Manual invocation policy
```

## License

[MIT](./LICENSE) © 2026 [hinson0](https://github.com/hinson0)
