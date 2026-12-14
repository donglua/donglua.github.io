---
layout: post
title: 'FlintEdit v0.1.0 发布：一个 10 MiB 的原生编辑器 + Git 工作台'
date: 2026-12-14 08:32:00 +0800
categories: [技术, 开源]
tags: [FlintEdit, Rust, GPUI, 编辑器, Git, macOS, Linux]
description: 'FlintEdit 首个版本 v0.1.0 发布：轻量原生代码编辑器内置 Git 工作台，支持 macOS 与 Linux，安装包约 10 MiB，热启动首帧中位数约 120 ms。'
---

FlintEdit 的首个版本 v0.1.0 已发布。它是一个轻量、原生的代码编辑器，内置 Git 工作台，支持 macOS 与 Linux，命令行入口是 `flint`。

做它的原因很简单：日常改代码、看变更、提交推送，本不需要打开一个笨重的 IDE。FlintEdit 把编辑和 Git 放在同一个小窗口里，开箱即用，不做插件生态，不堆功能。

## 有什么

- **编辑器**：多 Tab、语法高亮（Rust / TypeScript / JavaScript / Python / Go / C / C++ / Java / Swift / HTML / CSS / JSON / TOML / YAML / Shell / Markdown 等）、Markdown Source / Split / Preview、图片预览、全局搜索、最近文件、会话恢复。
- **Git 工作台**：变更列表与行级暂存、Diff 三视图（Uncommitted / Unstaged / Staged）、提交 / Amend / Commit & Push、分支与远程跟踪切换、标签、Reset Soft、Cherry-Pick / Revert、合并解决器、Git Log、Blame、Stash。
- **界面**：深浅主题跟随系统、macOS Overlay Titlebar 与原生菜单、过渡动效。

## 轻量到什么程度

- 安装包：Linux x86_64 包 10.23 MiB，macOS arm64 dmg 9.81 MiB，都在 11 MiB 门禁以内。
- 热启动首帧：macOS 真机 10 轮中位数约 120 ms（门禁 ≤ 220 ms）。

## 下载

- GitHub Release：https://github.com/donglua/FlintEdit/releases/tag/v0.1.0
- 仓库：https://github.com/donglua/FlintEdit

Linux 包解包后运行 `install.sh` 做用户级安装。macOS dmg 未签名、未公证，首次打开需在系统设置中放行。

## 已知限制（0.1 如实说）

- macOS 内存占用实测 90–139 MB（随采样口径不同），原定的 10 Tab ≤ 50 MB 门禁在 Mac 口径下未通过，正在优化后重新定标。
- macOS 视觉细节（标题栏、动效观感）与 Linux Wayland / X11 真实桌面验收还在补。

欢迎试用，问题和建议直接开 Issue。后续路线包括 AI Commit、命令面板、多光标与内置终端，仍然以轻量为前提。