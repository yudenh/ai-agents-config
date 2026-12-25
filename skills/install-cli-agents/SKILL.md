---
name: install-cli-agents
description: |
  安装终端 coding agent CLI：opencode、codebuddy。当用户说"安装 opencode /
  codebuddy"、"把这些 CLI 装上"、"升级 agent CLI"时使用。
---

# Install CLI Agents

逐个执行安装命令，按退出码报告成败，不做额外校验。

## Procedure

1. 按表格逐个执行安装命令（用户点名某几个就只装那几个）：

   | agent | 安装命令 |
   | --- | --- |
   | opencode | `npm install -g @opencode/cli` |
   | codebuddy | `npm install -g @tencent-ai/codebuddy-code` |

2. 以命令退出码判断成败。不跑 `--version`、不查 PATH、不做其他校验。
3. 汇报每个 agent 的安装结果。

## Output contract

- 一行一个 agent：成功 / 失败。
- 失败的项附上完整安装命令，告知用户可自行在终端重试。

## Failure handling

- 单个失败继续装其余的，最后统一汇报，不中途整体放弃。
- 失败后不自动重试、不自动修复（不改 npm config、不动执行策略、不提权）。
- npm 报 EACCES/EPERM → 提示用管理员终端重跑；网络失败 → 报告并建议重试。

## Windows (win32) platform notes

- 两条 `npm install -g` 跨平台通用。
