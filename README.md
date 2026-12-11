# claude-push

A pair of [Claude Code](https://claude.com/claude-code) custom slash commands that automate your git commit & push workflow.

一组 [Claude Code](https://claude.com/claude-code) 自定义斜杠命令，用来自动化你的 git 提交与推送流程。

---

## English

### What it does

- **`/commit`** — Reviews your working tree, drafts a Conventional Commits message based on the diff, then runs `git add -A` and `git commit`. **Does not push.**
- **`/push`** — Same as `/commit`, plus pushes to the remote. Auto-sets upstream on first push. Asks for confirmation when you're on `master` / `main` (skip with `-y` or `-f`).

Both commands:

- Follow Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, ...).
- Match the commit message style of your current repo (by reading `git log`).
- Stage **all** changes including untracked files (`git add -A`).
- Never use `--no-verify`, `--amend`, or `--force`.

### Install

Copy the command files into your Claude Code commands directory.

**Global (all projects):**

```bash
mkdir -p ~/.claude/commands
cp commands/commit.md commands/push.md ~/.claude/commands/
```

**Project-scoped (current repo only):**

```bash
mkdir -p .claude/commands
cp commands/commit.md commands/push.md .claude/commands/
```

### Usage

Inside a Claude Code session:

```
/commit          # stage + commit, no push
/push            # stage + commit + push (confirms on master/main)
/push -y         # same as above, skips the confirmation
/push -f         # same as -y
```

### How it works

Each `.md` file is a custom slash command. The YAML frontmatter declares an `allowed-tools` whitelist so the git commands run without per-call permission prompts. The body is the prompt Claude executes when you invoke the command. `$ARGUMENTS` in `push.md` receives whatever you type after `/push`.

### Requirements

- [Claude Code](https://claude.com/claude-code) installed.
- A git repository with a remote configured (for `/push`).

### Related Tools by Bumo

- **[codesw](https://github.com/bumocc/codesw)** — One-command CLI to switch model providers for Claude Code, OpenCode, Cline, Continue, and Aider.
- **[Bumo Router](https://router.bumo.cc/)** — Unified LLM API gateway (`https://router.bumo.cc`) supporting both Anthropic `/v1/messages` and OpenAI `/v1/chat/completions` formats across 56 licensed Chinese models (DeepSeek, GLM, Qwen, Kimi, MiniMax; no official Claude models).
- **[Bumo AI Products](https://bumo.cc/)** — Multi-model AI workspaces for China ([chat.bumo.cc](https://chat.bumo.cc/)) and global users ([aiwith.chat](https://aiwith.chat/)).

---

## 中文

### 功能介绍

- **`/commit`** — 查看当前修改，根据 diff 生成符合 Conventional Commits 规范的 commit message，然后执行 `git add -A` 和 `git commit`。**不推送。**
- **`/push`** — 在 `/commit` 基础上增加推送到远程。首次推送会自动设置 upstream。在 `master` / `main` 分支上会询问确认（加 `-y` 或 `-f` 可跳过）。

两个命令都会：

- 遵循 Conventional Commits 风格（`feat:`、`fix:`、`docs:`、`refactor:`、`chore:` 等）。
- 参考当前仓库已有的 `git log` 风格来写 message。
- 暂存**所有**改动，包括未跟踪的文件（`git add -A`）。
- 绝不使用 `--no-verify`、`--amend` 或 `--force`。

### 安装

把命令文件复制到 Claude Code 的命令目录即可。

**全局安装（所有项目可用）：**

```bash
mkdir -p ~/.claude/commands
cp commands/commit.md commands/push.md ~/.claude/commands/
```

**项目级安装（只在当前仓库生效）：**

```bash
mkdir -p .claude/commands
cp commands/commit.md commands/push.md .claude/commands/
```

### 使用方式

在 Claude Code 会话中输入：

```
/commit          # 暂存 + 提交，不推送
/push            # 暂存 + 提交 + 推送（在 master/main 上会确认）
/push -y         # 同上，但跳过确认直接推送
/push -f         # 同 -y
```

### 工作原理

每个 `.md` 文件就是一个自定义斜杠命令。文件开头的 YAML frontmatter 通过 `allowed-tools` 白名单让相关 git 命令免授权执行。正文是命令触发时 Claude 执行的 prompt。`push.md` 中的 `$ARGUMENTS` 会接收你在 `/push` 后面输入的参数。

### 前置要求

- 已安装 [Claude Code](https://claude.com/claude-code)。
- 一个配置了远程仓库的 git 项目（用于 `/push`）。

### 不墨相关工具

- **[codesw](https://github.com/bumocc/codesw)** — 一条命令为 Claude Code、OpenCode、Cline、Continue、Aider 切换模型供应商的开源 CLI。
- **[不墨 Router](https://router.bumo.cc/)** — 原生兼容 Anthropic `/v1/messages` 与 OpenAI `/v1/chat/completions` 双协议的国产大模型统一 API 网关（一个 Key 调 56 款 DeepSeek / GLM / Qwen / Kimi / MiniMax 模型，不含官方 Claude 模型，支持微信/支付宝按量充值）。
- **[不墨智能产品矩阵](https://bumo.cc/)** — 国内直连多模型 AI 聊天助手（[chat.bumo.cc](https://chat.bumo.cc/)）与海外多模型工作台（[aiwith.chat](https://aiwith.chat/)）。

---

## License

MIT
