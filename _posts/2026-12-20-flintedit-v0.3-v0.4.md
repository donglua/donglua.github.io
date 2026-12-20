---
layout: post
title: "FlintEdit v0.3 / v0.4：命令面板、内置终端、分支对比与 AI Review，包还是 12 MiB 以内"
date: 2026-12-20 18:00:00 +0800
categories: [技术, Rust, macOS, Linux]
tags: [Rust, GPUI, 编辑器, Git, macOS, Linux, 开源]
description: "FlintEdit v0.3.0 与 v0.4.0 合并介绍：命令面板、内置终端、多光标、全局搜索替换、分支对比、AI Review、Toast 重设计与深浅主题精修。macOS 与 Linux 双平台，安装包仍在 12 MiB 以内。"
---

[FlintEdit](https://github.com/donglua/FlintEdit) 连发两版：v0.3.0（12 月 17 日）和 v0.4.0（12 月 20 日）。v0.3 的稿子一直没写，索性合并成一篇。定位没变：纯 Rust + GPUI 的轻量原生编辑器，内置 Git 工作台，只保留看、改、审、提交这条常用链路——有了 AI，代码大半是 AI 写的，人主要在审和提交，编辑器就该为这条链路优化，而不是堆 IDE 功能。

<figure>
  <a href="{{ '/assets/images/flintedit/flintedit-v040-dark.png' | relative_url }}"><img src="{{ '/assets/images/flintedit/flintedit-v040-dark.png' | relative_url }}" alt="FlintEdit v0.4.0 深色主题主界面" loading="lazy"></a>
  <figcaption>FlintEdit v0.4.0 深色主题主界面。</figcaption>
</figure>

## v0.3.0：把欠的账补上

上一版写下「无命令面板、内置终端与多光标，排期在 v0.3」，这一版全补上了：

- **命令面板** `Cmd/Ctrl+Shift+P`：64 条命令，模糊检索含拼音首字母，最近使用置顶；没有打开 Git 仓库时，Git 命令自动置灰而不是报错。
- **内置终端** `Ctrl+\``：底部抽屉终端，菜单和状态栏都有入口，不用记快捷键也能找到；支持搜索、链接点击打开、双击选词，中文输入已在 macOS 实机验证。
- **多光标**：`Cmd/Ctrl+D` 逐个添加下一个相同词，`Alt+Click` 添加光标，`Alt+Shift+拖拽` 列选区。
- **全局搜索与替换** `Cmd/Ctrl+Shift+F`：居中模态框，分组结果、上下文预览，支持正则、全词与 glob 过滤；替换逐条勾选、预览后再落盘。
- **Commit 面板重新设计**：勾选即提交范围，Diff 跟随选中文件，右键可回滚文件或目录（带确认），提交前检查汇总阻断项——该拦的先拦住，而不是点了才报错。
- **Blame 改为左侧标注栏**：作者、相对时间、按年龄着色，点击跳提交详情，宽度按最长标签自适应。
- **分支操作补齐**：Checkout and Rebase、Checkout and Merge、合并到当前、变基到所选分支、重命名、删除，组合操作都有确认，冲突时停在中间状态不乱来。
- **事件通知**改为右下角浮层卡片，状态栏只保留常驻状态。

## v0.4.0：审的链路再往前一步

v0.4 的主题是「审」：AI 写完、提交之前，人要看清改了什么、有没有问题。

- **分支对比**：顶栏入口打开只读对比对话框，三点（merge-base）语义，默认拿当前分支和上游或 main 对比，可交换 base/head、刷新，文件列表带 A/M/D/R 徽章和增删统计，点击文件打开只读 Diff。全程不 checkout、不动工作区。
- **AI Review**：Changes 面板新增 Review 按钮，优先审查已暂存变更、没有暂存自动回退未暂存。审查前先降噪：跳过二进制 diff、锁文件和生成物，总量有上限并明确提示截断与跳过；结果按 Bug / Risk / Nit 分级，点击跳到对应 Diff，可一键复制 Markdown 摘要，可取消，且永不阻断提交——它是参谋，不是门禁。未配置 AI 档案时引导去设置，不崩溃。
- **Toast 重设计**：语义图标徽章 + 入场动效，成功、警告、错误一眼分清。
- **深浅主题精修**：两套配色的表面层级、NavRail 激活指示、顶栏胶囊、Changes 分区头与状态徽章统一打磨；按钮、复选框、导航项的悬停/按下/禁用态对齐。
- **同步计数样式可配置**：顶栏分支的 `↑2 ↓0` 可以切成 `+2 -0` 或不显示，Settings → Git 里改，即时生效。
- **细节修复**：Diff 横向滚动不再被竖滚带偏（滚轮锁轴）、Changes 长文件名截断不重叠、文件多时行高不被压扁、保存改为原子写并保留文件权限、顶栏中文文字垂直居中、终端面板头改图标按钮。

<figure>
  <a href="{{ '/assets/images/flintedit/flintedit-v040-compare.png' | relative_url }}"><img src="{{ '/assets/images/flintedit/flintedit-v040-compare.png' | relative_url }}" alt="FlintEdit v0.4.0 分支对比对话框" loading="lazy"></a>
  <figcaption>分支对比：只读三点对比，文件列表带状态徽章与增删统计。</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/flintedit/flintedit-v040-light.png' | relative_url }}"><img src="{{ '/assets/images/flintedit/flintedit-v040-light.png' | relative_url }}" alt="FlintEdit v0.4.0 浅色主题主界面" loading="lazy"></a>
  <figcaption>浅色主题，默认跟随系统。</figcaption>
</figure>

## 包体积

轻量还是靠门禁守，≤15 MiB。两版实测：

| 版本 | macOS arm64 `.dmg` | Linux x86_64 `.tar.xz` |
| --- | --- | --- |
| v0.3.0 | 11.39 MiB | 11.85 MiB |
| v0.4.0 | 11.55 MiB | 11.96 MiB |

加了命令面板、终端、多光标、分支对比和 AI Review，包只比 v0.2.0 大了零点几 MiB。这也是选 GPUI、封装系统 `git` CLI、不用重型运行时的直接结果：功能往上加，体积不跟着膨胀。

## 下载

- GitHub Release v0.4.0：<https://github.com/donglua/FlintEdit/releases/tag/v0.4.0>
- GitHub Release v0.3.0：<https://github.com/donglua/FlintEdit/releases/tag/v0.3.0>
- 仓库：<https://github.com/donglua/FlintEdit>

macOS 提供 arm64 `.dmg`，Linux 提供 x86_64 `.tar.xz`。许可证 MIT OR Apache-2.0。

## 已知限制（如实说）

- macOS `.dmg` 为 ad-hoc 签名、未公证，首次打开可能被 Gatekeeper 拦截。将 `FlintEdit.app` 移入「应用程序」后执行 `xattr -cr /Applications/FlintEdit.app` 再打开。离下载双击直开还差 Developer ID 签名与公证。
- AI Review 目前审查的是 Changes 里的暂存/未暂存变更；从分支对比直接审查整个分支差异是下一步。
- 内置终端为单会话版，多页签排在后续里程碑。

欢迎试用，问题和建议直接在仓库开 Issue。

---

上一篇：[有了 AI，还需要 IDE 吗？FlintEdit v0.2.0：11 MiB 的原生编辑器 + Git 工作台](https://dl.is-a.dev/2026/12/15/flintedit-v0.2.0/)
