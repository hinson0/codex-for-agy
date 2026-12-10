# codex-for-agy

**Codex 负责闷头写代码，Antigravity（AGY）负责宿主机验真、跨模型把关与交付。**

[English](./README.md) | [中文文档](./README.zh-CN.md)

`codex-for-agy` 是一个零冗余、专为 [Google Antigravity](https://antigravity.google/) 设计的插件：把 **OpenAI Codex CLI** 当作自主编码与调研 Worker，通过强制 **4 段式结构化回传单** 交回 **Antigravity（AGY）** 完成宿主机无沙箱验证与跨模型 `git diff` 审查，而不是只做"传话筒"。

## 工作流

```mermaid
flowchart LR
    U[用户] -->|/codex-for-agy| AGY["Antigravity（主控把关）"]
    AGY -->|"只给目标与约束 Brief\n（后台异步 codex exec）"| CX["Codex CLI（编码 Worker）"]
    CX -->|"4 段结构化回传单（-o）\n结论 / 改动 / 验证账本 / 风险"| AGY
    AGY -->|"宿主机补跑（127.0.0.1 / E2E / MCP）\n+ 跨模型 diff 审查"| CHECK{有阻塞?}
    CHECK -->|有| RES["cd <目录> && codex exec resume --last\n（最多 2 轮返工）"]
    RES --> AGY
    CHECK -->|无| U2["向用户汇报拍板\n（Commit / PR / 继续改）"]
```

## 为什么做 `codex-for-agy`？

| 维度 | 常见"传话筒式"封装插件 | `codex-for-agy` |
| :--- | :--- | :--- |
| **职责分工** | 原样转述 Codex 输出，主控不核查不兜底 | **Codex 写码；AGY 负责宿主机实测、跨模型审 diff 与最终门禁** |
| **上下文开销** | 塞入大段终端日志或轮询脚本输出，极易撑爆上下文 | **仅读 4 段回传单（`-o`）+ `git diff --stat`**，AGY 上下文始终轻量 |
| **异步机制** | 自带一套 runner 脚本 + 磁盘任务状态 + 手动轮询 | **直接复用 AGY 原生后台异步任务与自动唤醒**，零封装脚本 |
| **沙箱受限** | 遇 `127.0.0.1` 监听报 `EPERM` 死磕或直接失败 | **遇沙箱拦截立即停试**，写明精确复跑命令交由 AGY 宿主机补跑 |
| **返工效率** | 审出问题只能新开会话，从头再啃一遍仓库 | **使用 `codex exec resume` 续接原会话**（上限 2 轮防死循环） |
| **安全边界** | 可能偷偷 `git commit` 或在无关对话误触发 | **严禁 Codex 自动 `commit/push`**，验完交用户拍板，仅显式调用生效 |

## 前置依赖

- **OpenAI Codex CLI**：`npm install -g @openai/codex` 并运行 `codex login` 完成登录
- **Google Antigravity**：Desktop 客户端 / IDE 或 `agy` CLI

## 安装方式

### 方式一：`agy` CLI（推荐）

```bash
git clone https://github.com/hinson0/codex-for-agy.git
agy plugin install ./codex-for-agy
```

### 方式二：Antigravity 客户端 / IDE（全局插件）

```bash
git clone https://github.com/hinson0/codex-for-agy.git ~/.gemini/config/plugins/codex-for-agy
```

### 方式三：仅安装单独 Skill

将 `skills/codex-for-agy` 目录复制到你的个人技能目录（如 `~/.agents/skills/` 或 `~/.gemini/config/skills/`）即可。

## 使用示例

插件默认关闭隐式自动触发（`disable-model-invocation: true` / `allow_implicit_invocation: false`），日常对话零打扰，需要时显式用 `/codex-for-agy` 唤起：

- **TDD 修 bug / 开发新功能**：
  > `/codex-for-agy 修复网关缓存失效逻辑并补齐回归测试`
- **只读排查 / 根因分析**：
  > `/codex-for-agy 只读排查为什么演示部署失败没有记录底层数据库错误，不要改文件`
- **原生 diff 审查**：
  > `/codex-for-agy 用 codex exec review 审查当前未提交改动`

## 目录结构

```text
codex-for-agy/
├── plugin.json                         # Antigravity 插件清单
├── assets/
│   └── logo.svg                        # 适配深浅双主题的插件图标
├── README.md                           # 英文说明文档
├── README.zh-CN.md                     # 中文说明文档
├── LICENSE                             # MIT 开源协议
└── skills/
    └── codex-for-agy/
        ├── SKILL.md                    # 核心协同与 4 段回传协议
        └── agents/
            └── openai.yaml             # 手动触发策略配置
```

## 开源协议

[MIT](./LICENSE) © 2026 [hinson0](https://github.com/hinson0)
