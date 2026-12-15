---
layout: post
title: "有了 AI，还需要 IDE 吗？FlintEdit v0.2.0：11 MiB 的原生编辑器 + Git 工作台"
date: 2026-12-15 20:50:00 +0800
categories: [技术, Rust, macOS, Linux]
tags: [Rust, GPUI, 编辑器, Git, macOS, Linux, 开源]
description: "FlintEdit 是纯 Rust + GPUI 的轻量原生代码编辑器，内置 Git 工作台，支持 macOS 与 Linux。v0.2.0 新增 AI Commit、中英双语界面与更完整的 Git 流程，安装包约 11 MiB，热启动约 150 ms。本文介绍它的定位、功能、技术栈与性能门禁。"
---

日常改代码的流程其实很固定：打开文件改几行，看一眼变更，暂存、提交、推送。这一串动作不需要一个完整的 IDE，却常常要为它等上几秒启动、吃掉几百兆内存。

[FlintEdit](https://github.com/donglua/FlintEdit) 就是为这个场景做的：一个轻量、原生的代码编辑器，内置 Git 工作台，macOS 与 Linux 双平台，命令行入口是 `flint`。它不做插件生态，不堆 IDE 功能，只把「编辑 + Git」这一条链路做到快、小、顺手。v0.2.0 已发布，本文介绍它现在能做什么、用什么做的，以及还没做好的部分。

<figure>
  <a href="{{ '/assets/images/flintedit/flintedit-dark.png' | relative_url }}"><img src="{{ '/assets/images/flintedit/flintedit-dark.png' | relative_url }}" alt="FlintEdit 深色主题主界面：文件树、编辑器与 Git 面板" loading="lazy"></a>
  <figcaption>FlintEdit 深色主题主界面。</figcaption>
</figure>

## 为什么做

更根本的原因是工作方式变了。以前 IDE 的价值是帮人写代码：补全、重构、跳转、调试、插件生态，全是为「人一字一字敲」服务的。有了 AI 之后，代码大半是 AI 写的，人主要在看、改、审、提交。日常链路变成了读 Diff、挑行暂存、写提交说明、查历史——这些恰好是一个够用的编辑器加 Git 工作台，不需要整套 IDE。很多 IDE 功能不是不好，是用不上了，却还要为它们付启动、内存和复杂度的账。

所以 FlintEdit 的定位只有一句话：**编辑器优先，Git 内置，轻量到底**。轻量不是妥协，是只保留 AI 时代最常用的那条链路。

- 单文件、无标题草稿、普通非 Git 目录都能直接打开编辑；没有 Git 仓库时 Git 控件自动收起，不阻断编辑。
- 是 Git 仓库时，Changes / Commit、Stash、Git Log、Diff、合并解决器与编辑器 Tab 共处同一条 TabBar，不用在编辑器和 Git 客户端之间来回切。
- 轻量不是口号，是门禁：包体积、热启动、内存都有硬指标，每次发布前实测（见下文）。

## 功能概览

### 编辑器

- 多 Tab、多窗口（`Cmd/Ctrl+N`），退出保存全部仓库窗口，无参数启动恢复上次的窗口、Tab、文件树展开与左栏面板；同一仓库重复打开只激活已有窗口。
- 语法高亮基于 Tree-sitter：Rust、TypeScript/TSX、JavaScript/JSX、Python、Java、Kotlin、Swift、Go、C/C++、HTML、CSS、JSON、TOML、YAML、Shell、Markdown、Proto、CMake、Make、Lua、GraphQL、Astro、Svelte、EJS、ERB、Zig、Diff/Patch 等有专用 grammar；无专用 grammar 的语言近似降级上色（如 ArkTS 按 TypeScript、Gradle 按 Java），SQL、Elixir 等 grammar 表过大的语言保持纯文本——这是为包体积做的取舍。
- 本地符号索引支持跳转定义（F12 / `Cmd/Ctrl+Click`，`Cmd/Ctrl+hover` 显示下划线）。
- Markdown Source / Split / Preview 三模式，默认 Preview；预览文本可拖拽选中复制，本地图片真加载，链接可点击跳转。
- 图片预览（PNG / JPEG / GIF / WebP / SVG）、归档预览（`.jar` / `.apk` / `.zip` 摘要卡 + 条目列表 + 文本条目预览，APK 可看包名、版本、权限、组件、dex 类与 native 库）、二进制信息卡。
- 全局搜索、Quick Open、最近文件与最近项目、文件树新建 / 重命名 / 删除、编码探测与转换。

### Git 工作台

- 变更列表与行级暂存，Diff 三视图（Uncommitted / Unstaged / Staged），统一 / 并排切换，分隔条可拖拽。
- Commit / Amend / Commit & Push，提交历史弹出层；Commit 面板默认只留输入框与常用动作，其余收进菜单。
- 分支与远程跟踪切换、标签、Reset Soft、Cherry-Pick / Revert、合并解决器、Stash。
- Git Log 底部抽屉：分支下拉过滤、三栏布局（提交列表 / 变更文件 / Diff 预览）、引用徽标、详情栏增删汇总。
- Blame 行侧栏 + 编辑器行内 Blame（光标行尾灰字显示作者、相对时间与摘要，点击跳转提交详情）。
- Pull 默认 Merge、可在设置切 Rebase；顶栏与 Changes 面板的 Pull / Push 按钮带待拉取 / 待推送计数。

### AI Commit

v0.2.0 新增。Settings 里可配多模型档案，按线协议分三类：OpenAI 兼容（Chat Completions，含本地运行时如 Ollama）、Anthropic（Messages）、Gemini（generateContent）；可拉取模型列表，生成时可临时切换档案。

Commit 面板可基于 staged diff 流式生成提交信息：默认 Conventional Commits 格式，可选语言与自定义补充指令，可取消（保留已生成部分）、可撤销回生成前内容；失败保留原输入并给出可读提示，不自动 commit / push。API key 只存本地文件，界面只显示掩码；未配置档案时不构造网络客户端，零网络零线程。

### 界面

- 深浅主题默认跟随系统，两套配色正文、次要文字与语法色均过 WCAG AA 并有测试锁定。
- 界面语言 English（默认）/ 简体中文，设置中切换即时生效，覆盖原生菜单、面板、主要弹窗与状态栏。
- macOS Overlay Titlebar 与原生菜单、Dock 拖放打开文件 / 目录；Linux 桌面文件支持多路径打开。
- 52px 纯图标 NavRail、圆角卡片 Tab、过渡动效，设计规范收敛在仓库 `docs/DESIGN.md`。

<figure>
  <a href="{{ '/assets/images/flintedit/flintedit-light.png' | relative_url }}"><img src="{{ '/assets/images/flintedit/flintedit-light.png' | relative_url }}" alt="FlintEdit 浅色主题主界面" loading="lazy"></a>
  <figcaption>FlintEdit 浅色主题主界面。</figcaption>
</figure>

## 技术栈

整个项目纯 Rust，两个 crate：

- `flint-core`：文本 / 编码 / 搜索 / 文件树 + Git 内核，不依赖 GUI，纯内核测试秒级跑完。
- `flint-app`：GPUI 壳与 `flint` CLI 入口。

几个关键选型：

- **UI：gpui-kit 1.0 + 官方 GPUI 0.3.0**。GPUI 是 GPU 加速的原生 UI 框架；v0.2.0 把组件库升级到 gpui-kit 1.0（`~1.0` 钉版只吃 patch），默认后端从分叉快照切换到官方 `gpui =0.3.0` 与 `gpui_platform` 平台层，业务源码无 API 改动。GPUI 本体仍是 0.x，minor 升级会逐个评估行为变更后再放宽。
- **高亮与符号：Tree-sitter**。高亮 grammar 与符号索引是两笔独立的账：gpui-kit 的 feature 负责高亮，`flint-core` 的 `symbols` feature 负责符号索引；版本刻意对齐组件库锁定的那套，避免二进制里塞进第二份 runtime 与语法表。grammar 表过大的语言不默认启用，近似降级或纯文本，包体积优先。
- **Git：封装系统 `git` CLI**，不内嵌 libgit2。这样天然继承本机的 SSH Agent、凭证助手与 git 配置，行为与命令行一致；代价是依赖系统装有 git。
- **AI 网络：ureq + rustls**。同步阻塞 HTTP 客户端，关默认特性，只开 rustls + 系统信任根校验，加密 provider 用 ring；流式生成在后台线程逐块读 SSE，不需要常驻 async 运行时。AI 栈按体积优化（`opt-level = "z"`），不在渲染热路径上。
- **发布构建**：`opt-level = 3` + LTO + 单 codegen unit + strip + `panic = "abort"`；dev 构建只给 UI 栈开优化，业务 crate 保持 debug 便于断点。

## 性能门禁与实测

轻量靠门禁守：三项指标写进仓库 `docs/BENCHMARKS.md`，打包与基准脚本自动判定，超了就不过。

| 指标 | 门禁 | v0.2.0 实测 |
| :--- | :--- | :--- |
| 安装包 | ≤ 15 MiB | Linux x86_64 `.tar.xz` **11.66 MiB**；macOS arm64 `.dmg` **11.09 MiB**（打包实测，签名校验有效） |
| 热启动首帧 | ≤ 220 ms | macOS 真机 **151 / 154 / 160 ms**（2026-12-15） |
| 10 Tab 稳态内存 | ≤ 50 MB | macOS 真机 **43–49 MB** `phys_footprint`（惰性 43 / 48 / 48 MB、eager 49 MB，2026-12-15） |

口径说明：内存是 macOS 的 `phys_footprint`，与 RSS、Linux PSS 不可互比；Linux 侧在无 GPU 的虚拟机里测得热启动 115 ms（软件渲染参考值），10 Tab 内存含约 40 MB 软件渲染栈，真 GPU 机器的数字还没测，不拿来和门禁比。

## 下载

- GitHub Release v0.2.0：<https://github.com/donglua/FlintEdit/releases/tag/v0.2.0>
- 仓库：<https://github.com/donglua/FlintEdit>

macOS 提供 arm64 `.dmg`，Linux 提供 x86_64 `.tar.xz`。许可证 MIT OR Apache-2.0。

## 已知限制（v0.2.0 如实说）

- macOS `.dmg` 为 ad-hoc 签名、未公证。浏览器下载带隔离标记时，新版 macOS 可能直接提示「已损坏」，这不是包真的损坏：ad-hoc 签名没有开发者身份背书，Gatekeeper 不认。将 `FlintEdit.app` 移入「应用程序」后执行 `xattr -cr /Applications/FlintEdit.app` 去掉隔离标记即可打开。离下载双击直开还差 Developer ID 签名与公证。
- 无命令面板、内置终端与多光标，排期在 v0.3。
- 界面语言切换覆盖主要界面，次要长尾文案（部分错误消息与日志）仍可能为中文。
- Markdown 预览非完整 CommonMark，远程图片不加载只占位。
- Linux Wayland / X11 真实桌面（字体、IME、门户、任务栏图标等）验收清单还在补；macOS 沉浸标题栏、菜单、动效等细节的实机打磨排在 v0.3。

## v0.3 规划

- **命令面板**：顶部居中浮层、模糊过滤、键盘优先，与菜单、快捷键共用同一套动作注册。
- **内置终端**：底部面板多页签，PTY + VT 模拟，懒初始化，未打开时零常驻成本，不影响启动与内存门禁口径。
- **多光标**：先做探针验证组件层多选区能力，达标后随 v0.3 发布。
- **macOS 专属 UI 打磨**：沉浸标题栏与红绿灯对齐、原生菜单细节、触控板手感、Dock 拖放与 Gatekeeper 首次打开体验，以 macOS 实机验收为准。

欢迎试用，问题和建议直接在仓库开 Issue。
