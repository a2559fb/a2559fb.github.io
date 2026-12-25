---
title: 项目
outline: [2, 3]
---

# 项目

这里汇总我在 [GitHub](https://github.com/a2559fb) 上公开的仓库，按方向分类；网站源码与个人主页配置仓库不单列。

## 游戏应用与工具

### CEMCL <Badge type="info" text="Rust" /> <Badge type="info" text="Slint" />

跨平台 Minecraft: Java Edition 启动器（Apache-2.0），通过 GitHub Actions 自动构建 Linux（deb / rpm / Arch）、macOS（DMG）与 Windows 安装包；集成 BMCLAPI2、Modrinth 与 MCIM 镜像以获取 Mod、整合包与光影资源，目前处于 0.3.x UI 优化与功能完善阶段。

- [GitHub 仓库](https://github.com/a2559fb/CEMCL) · [项目文档](https://a2559fb.github.io/CEMCL/docs)

### hoyo-launcher <Badge type="info" text="Rust" /> <Badge type="info" text="GTK4" />

面向 Linux 的原生 miHoYo 游戏聚合启动器（GPL-3.0），使用 GTK4 / libadwaita 构建（无 WebView 依赖），底层基于 dwproton 与 umu-launcher。主动适配原神、崩坏：星穹铁道、绝区零并同步官方 HYP 游戏目录，另内置《明日方舟：终末地》与 TOML / 外部插件扩展；支持 Sophon 边下边解压与断点续传、国服/国际服合并存储一键差分切换、原神帧率解锁、绝区零 D3D12 开关以及双显卡 PRIME 与 GameMode 集成。

- [GitHub 仓库](https://github.com/a2559fb/hoyo-launcher) · [项目主页](https://a2559fb.github.io/hoyo-launcher/)

### tier-list <Badge type="info" text="JavaScript" />

零运行时依赖的纯前端 HoYo 角色节奏榜制作工具，内置原神、崩坏：星穹铁道、绝区零共 284 位角色头像库，并通过 GitHub Actions 每日自动同步上游数据。支持拖拽排序、行标题与渐变色块编辑、本地图片导入、`localStorage` 自动保存及 2 倍分辨率 PNG 导出。

- [GitHub 仓库](https://github.com/a2559fb/tier-list) · [在线使用](https://a2559fb.github.io/tier-list)

## AI Agent 与开发工具

### adaptive-pi <Badge type="info" text="TypeScript" /> <Badge type="warning" text="实验" />

面向有限上下文模型、支持持续任务状态与异构计算的 Agent 运行时，基于 Pi Extension 与 SDK 实现（不 fork Pi）。提供模型资源查询、独立咨询、异步只读/隔离写入子会话、推理强度调整与事务性控制权交接等原语，配合全局不可重置预算包络（`TaskEnvelope`）、验证账本（`VerificationLedger`）、SQLite + FTS5 统一记忆系统，以及可选同伴协作、局部推理帧与交付前只读审查等实验能力。

- [GitHub 仓库](https://github.com/a2559fb/adaptive-pi)

### gemini-desktop-linux-workspace-mcp <Badge type="info" text="Go" />

Gemini Desktop Linux 本地开发增强实现，由绑定显式 Git 仓库的 stdio MCP 服务（官方 MCP Go SDK）与本地审查 CLI 组成，不调用外部模型且不监听网络端口。提供工作区概览/变更/Diff 查询、`gopls` LSP 优先（带内置词法索引回退）的符号/引用/诊断工具，以及基于内容寻址快照的恢复预览、逐文件原子恢复、隔离区与脱敏事件/项目决策记忆。

- [GitHub 仓库](https://github.com/a2559fb/gemini-desktop-linux-workspace-mcp)

### api-proxy <Badge type="info" text="Rust" /> <Badge type="warning" text="自用" />

单二进制本地网关，将 WorkBuddy / CodeBuddy、Qoder 封装为本机 OpenAI Chat Completions 与 Responses 兼容接口，内置网页 Console 与 CLI。支持多账号池轮询与保留积分、跨提供商模型合并、积分优先与会话粘性选路、浏览器 OAuth 设备授权登录与令牌自动续期、周期性自动签到及请求用量统计。

- [GitHub 仓库](https://github.com/a2559fb/api-proxy)

### pi-ustc-subscription <Badge type="info" text="TypeScript" /> <Badge type="warning" text="自用" />

把中国科大「词元计划 / 词元工坊 TokenWorks」封装为 Pi 的订阅 Provider。支持科大统一身份认证（OAuth + PKCE / 设备码）登录与 API Key 回退、自动同步基础模型列表、按第一方 API 国际站美元价目估算成本，并在页脚状态栏与 `/ustc-quota` 进度条面板中展示 3h / 12h / 24h 滚动窗口用量百分比。

- [GitHub 仓库](https://github.com/a2559fb/pi-ustc-subscription)

## 实用工具与系统配置

### latex-math-exam-template <Badge type="info" text="TeX" /> <Badge type="warning" text="自用" />

LaTeX（XeLaTeX）中文数学试卷模板，版式参考北京市（海淀区）高中数学试卷（185mm × 260mm）。支持三套内置与自定义题号格式、四级编号严格悬挂缩进、题干/选项/小问自动同页防跨页、弹性题间空白、按题自动累计大题与全卷总分，以及方正/系统/Fandol 字体自动回退。

- [GitHub 仓库](https://github.com/a2559fb/latex-math-exam-template)

### gphoto_fixer <Badge type="info" text="Python" />

清理 Google Photos Takeout 导出文件的 Python 工具（核心依赖 Pillow，可选 `exiftool` / `ffmpeg`，兼容桌面与 Android Termux）。可将 JSON sidecar 中的拍摄时间、GPS 与描述写回原文件（缺失时按文件名日期回退），支持识别 96 种媒体扩展名、按目录自动分类与清理 `-001` 后缀。注：仓库说明由模型生成，未经人工审查与测试。

- [GitHub 仓库](https://github.com/a2559fb/gphoto_fixer)

### my-hyprland-dotfiles <Badge type="info" text="QML" /> <Badge type="warning" text="自用" />

个人 Hyprland 桌面环境配置（以 QML 与 CSS 组件配置为主）。

- [GitHub 仓库](https://github.com/a2559fb/my-hyprland-dotfiles)

### mayfly_gsi_tweaks <Badge type="info" text="Shell" /> <Badge type="danger" text="已归档" />

面向 Xiaomi 12S (mayfly) 类原生 GSI 的 Magisk / KernelSU overlay 优化模块，修复自动亮度、挖孔周围锯齿、部分 ROM 机型识别、AOD 及亮屏动画与高刷设置，优化状态栏边距、圆角与音量阶数，并附带已知问题与手动配置说明。

- [GitHub 仓库](https://github.com/a2559fb/mayfly_gsi_tweaks)

### LuckyDog <Badge type="info" text="C++" /> <Badge type="info" text="Qt6" /> <Badge type="danger" text="已归档" />

基于 C++、Qt6 与 `sonic-cpp` 编写的轻量级随机点名器桌面应用（CMake 构建，Apache-2.0，已归档且无后续开发计划）。

- [GitHub 仓库](https://github.com/a2559fb/LuckyDog)

### Notepad <Badge type="info" text="C++" /> <Badge type="danger" text="已归档" />

EntityBug's NotePad，早期使用 C++ 与 CMake / Ninja 构建的轻量级文本编辑器（GPL-3.0）。

- [GitHub 仓库](https://github.com/a2559fb/Notepad)
