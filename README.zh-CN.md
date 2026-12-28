# AgentHub

[English](./README.md) | 简体中文

> 实时查看 Mac 上正在运行的 Claude Code Agent，回放已完成会话，看清 Agent 到底执行了什么。

AgentHub 是一款轻量的本地优先桌面应用。没有遥测、不联网——它只监听 `~/.claude/`，把正在发生的一切呈现给你。

---

## 能做什么

- **实时 Agent 仪表盘** —— 展示本机所有正在运行的 Claude Code 会话，包括当前待办清单、工具调用情况与已消耗 Token。
- **会话回放** —— 拖动进度条回看任意已完成会话的完整记录：提示词、工具调用、文件修改以及子 Agent 派发。
- **子 Agent 树形视图** —— 当 Agent 通过 Task 工具派发子 Agent 时，直接查看整棵调用树并下钻各个分支。
- **成本与 Token 汇总** —— 按会话、按项目、按天统计。

_（功能通过自主开发流水线逐项交付。后续计划见 `docs/ROADMAP.md`，已落地功能的截图见 `~/workspace/Private/docs/Projects/Agent-Viz/shipped/`。）_

---

## 为什么做这个

长时间运行的 Agent 会话很难复盘。终端回滚历史会丢失，`.jsonl` 原始记录又过于密集，也很难理清是哪个子 Agent 做了哪步操作。AgentHub 把这些原始数据变成一眼能看懂的界面。

---

## 技术栈

- **Tauri 2**（Rust）—— 原生外壳与文件系统访问，告别 Electron 的沉重体积
- **React 19 + TypeScript + Vite** —— 前端界面
- **Bun** —— 包管理与脚本运行器

纯本地监听 `~/.claude/sessions/`、`~/.claude/projects/`、`~/.claude/todos/`，没有任何数据离开本机。

---

## 本地开发

```bash
bun install
bun run tauri dev
```

## 构建打包

```bash
bun run tauri build
```

生成的 `.app` / `.dmg` 产物位于 `src-tauri/target/release/bundle/`。

---

## 这个项目是如何构建的

AgentHub 本身由一套自主 Claude Code 流水线开发——由 Lead 会话协调 PM、Designer、Dev、QA、Reviewer 等子 Agent 组成的虚拟团队完成。协作规范见 `CLAUDE.md`。

## 许可

MIT
