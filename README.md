# MiaoDong LiveSub (秒懂字幕) — Moved / 已迁移

> **Official releases have moved to [`Dark-Gagaga/MiaoDong-LiveSub`](https://github.com/Dark-Gagaga/MiaoDong-LiveSub).**
> Please download the latest version and future updates from **[Dark-Gagaga/MiaoDong-LiveSub/releases/latest](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/releases/latest)**. This repository is archived for transition only.
>
> **官方发布地址已迁移至 [`Dark-Gagaga/MiaoDong-LiveSub`](https://github.com/Dark-Gagaga/MiaoDong-LiveSub)。**
> 请前往 **[Dark-Gagaga/MiaoDong-LiveSub/releases/latest](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/releases/latest)** 获取最新版本与后续自动更新，本仓库仅作过渡保留。

---

# MiaoDong LiveSub (秒懂字幕) — by Dark_GaGaGa 🦆

**Understand any livestream, video, game, or voice call the moment it is spoken.**

*MiaoDong* (秒懂) means **"understand in a second."** **MiaoDong LiveSub** is a fast, lightweight Windows app that turns live **Chinese**, **Russian**, and **Vietnamese** audio into clean, readable **English subtitles** in real time — **100% offline** on your own PC, with no subscriptions, no API bills, and no complicated setup.

**听到的每一句直播、视频、游戏语音与通话，开口即懂。**

**秒懂字幕（MiaoDong LiveSub）** 是一款轻量、高速的 Windows 桌面实时字幕与翻译工具，可将 **中文**、**俄语**、**越南语** 实时转写并翻译为清晰易读的 **英文字幕** —— **100% 本地离线运行**，无需订阅、无需支付 API 费用，也无需繁琐配置。

**[Download Latest Windows Release · 下载最新版本](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/releases/latest)** · **[Release Notes · 更新日志](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/blob/main/CHANGELOG.md)**

---

## Why MiaoDong LiveSub? / 为什么选择秒懂字幕？

- **100% Offline & Private** — Your audio and transcripts stay on your computer. No cloud account required, no usage limits, and no per-minute translation fees.
- **Runs on Almost Any PC** — Use lightweight zero-GPU-memory offline packs on everyday laptops, or unlock high-accuracy local AI translation on gaming GPUs.
- **Built for Real Streams & Games** — Reduces background music and game noise, understands casual streamer slang and custom names, and displays tone-marked Pinyin alongside Chinese characters.
- **Watch Up to 4 Streams at Once** — Follow a main stream, a co-stream, a voice call, and a browser clip simultaneously with independent overlays and an auto-expanding 2×2 live monitor.
- **Portable & Auto-Updating** — Unzip one self-contained portable `.zip` (app, interface, and companion Chrome extension — no installer needed), pick a starter pack tailored to your hardware, and update automatically in one click inside the app.

*中文简介*
- **100% 本地离线与隐私保护** — 所有音频和字幕记录都只留在你的电脑里，无需登录云端账号、没有时长限制、没有按分钟计费的翻译开销。
- **几乎适配所有电脑** — 普通轻薄本可使用超轻量的零显存离线语言包；独显游戏本或台式机可解锁更高精度的本地 AI 翻译。
- **专为真实直播与游戏场景打造** — 自动削弱背景音乐与游戏音效，精准理解主播口语、网络梗与自定义术语，并支持在中文旁同步显示带声调拼音。
- **同时观看最多 4 个音频源** — 可同时捕捉主直播间、联机直播、语音通话和网页视频，拥有独立字幕悬浮窗与自动扩展的 2×2 实时监控面板。
- **便携即用，一键更新** — 解压单个便携 `.zip` 压缩包即可运行（内含主程序、界面与 Chrome 扩展，免安装），选择匹配硬件的预设包快速开启实时字幕，并可在软件内一键自动更新。

---

## How It Works / 工作原理

MiaoDong LiveSub processes live audio through a smooth, three-stage pipeline — click any stage inside the app to customize it on the fly:

```text
  [ 1. Audio Prep ]  →  [ 2. Live Speech Recognition ]  →  [ 3. Smart Translation & Polish ]
```

1. **Audio Prep** — Reduces background music, game effects, and chatter, then detects exactly when someone starts and stops speaking so subtitles split naturally at pauses.
2. **Live Speech Recognition** — Shows instant draft words as someone talks and refines each completed sentence for accuracy. Supports **Chinese** (with optional **Pinyin**), **Russian**, and **Vietnamese**, loading only the languages you enable to save memory.
3. **Smart Translation & Polish** — Turns recognized speech into natural English subtitles with three flexible options:
   - **Lightweight Offline Language Packs (CPU · 0 GPU memory):** Compact downloads for instant everyday translation on any PC.
   - **Local AI Translation (GPU or CPU):** Richer, context-aware translations tuned for casual streamer banter, literal accuracy, or your own custom style — with automatic tight-VRAM pacing and optional **NMT Overflow** fallback (routes backlog lines to zero-VRAM Firefox NMT with a clear badge when GPU memory is busy).
   - **Optional Cloud / External API:** Connect your own local or cloud provider anytime if you prefer.

   Also includes **speaker labeling** (click to rename), **English speech detection** (skips already-English lines), and a **Custom Glossary** for streamer names, memes, and game terminology.

*中文说明*

软件通过简洁流畅的三阶段流水线处理实时音频 —— 在顶部点击任意阶段即可随时展开调整：

```text
  [ 1. 音频预处理 ]  →  [ 2. 实时语音识别 ]  →  [ 3. 智能翻译与润色 ]
```

1. **音频预处理** — 自动抑制背景音乐、游戏音效与环境杂音，并智能判断说话的起止时机，让字幕在自然停顿处清晰切分。
2. **实时语音识别** — 说话瞬间即显示实时草稿文字，并在整句说完后自动精修定稿。支持 **中文**（可选 **拼音**）、**俄语** 与 **越南语**，仅加载已启用的语言以节省内存。
3. **智能翻译与润色** — 将识别到的语音翻译成自然流畅的英文字幕，提供三种灵活模式：
   - **轻量离线语言包（CPU · 0 显存占用）：** 下载体积小、响应极快，任何电脑都能流畅离线翻译。
   - **本地 AI 翻译（GPU 或 CPU）：** 更注重上下文语境，支持 **轻松主播**、**直译** 与 **自定义风格**，贴合真实直播口语；并支持显存紧张时自动节流与可选 **NMT Overflow** 溢出回退（积压句子自动交给零显存 Firefox NMT 处理并标注来源徽章）。
   - **可选云端 / 外部 API：** 也可随时接入你自己的本地或云端接口。

   同时内置 **说话人区分**（点击标签即可重命名）、**英文语音自动跳过翻译**，以及 **自定义术语表**，确保主播昵称、热梗与游戏术语翻译准确。

---

## Designed for Real Viewing & Gaming / 为真实观播与游戏体验而生

- **Capture Anything You Hear** — Subtitle **All System Audio**, isolate a **single desktop app** (keeping notifications and music out), or capture up to **4 browser tabs simultaneously** with the companion Chrome extension.
- **Desktop Floating Overlay** — Transparent, always-on-top window over full-screen games, videos, and streams with 8-way edge/corner resize, text size & original/Pinyin toggles, system tray controls, and a global **`Ctrl+Alt+L`** click-through lock hotkey.
- **In-Browser Chrome Overlay** — Smooth inline subtitles with **click-through (`Pass`) mode** so you can click video controls underneath while scrolling subtitle history and revealing the translucent hover toolbar when needed. History survives reconnects, English-only lines collapse cleanly, and optional browser page translation leaves original text and Pinyin untouched.
- **Live Multi-Tab Monitor & Export** — Resizable side-by-side panels automatically expand from **2 panels to a 2×2 grid** as more tabs connect. Export any session anytime as timestamped **`.SRT`** subtitles or plain **`.TXT`** transcripts.

*中文说明*
- **想听什么，就能抓什么** — 支持捕捉 **全系统音频**、隔离 **单个桌面应用**（避免通知与音乐混入），或搭配 Chrome 扩展同时捕捉最多 **4 个浏览器标签页**。
- **桌面悬浮窗** — 无边框、透明、始终置顶，稳稳显示在全屏游戏、视频与直播画面上方。支持八方向边缘/角落缩放、字号与原文/拼音开关、系统托盘控制，以及 **`Ctrl+Alt+L`** 一键锁定鼠标穿透。
- **浏览器内嵌悬浮窗** — 支持 **点击穿透（`Pass`）模式**，可穿透操作视频播放器并悬停滚动历史字幕；断线重连保留历史，纯英文自动单行显示，浏览器自带网页翻译也不会误翻原文和拼音。
- **实时多标签监控与字幕导出** — 监控面板可拖拽调节高度，接入第 3、第 4 个标签页时自动从 **2 栏扩展为 2×2 网格**，并可随时导出 **`.SRT`** 字幕或 **`.TXT`** 记录。

---

## Get Started in Minutes / 几分钟快速上手

1. **Download, Unzip & Launch** — Grab the latest portable `.zip` from [Releases](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/releases/latest), extract it to any folder, and run `MiaoDong-LiveSub-Standard.exe` (no installer needed; the `extension` folder for Chrome tab capture is included right inside). *(Upgrading from v0.6.2 or earlier? Download the v0.7.0 portable `.zip` once — future releases update automatically inside the app.)*
2. **Choose Your Languages** — Keep **Chinese** active or toggle **Russian** and **Vietnamese** in one click.
3. **Pick a Hardware-Matched Pack** — Open **Setup & Models → Quick Setup**. MiaoDong automatically checks your GPU and system memory and recommends the best offline starter pack — from **Fast · Low Latency** (zero GPU memory) to **Balanced GPU** and **High Accuracy** modes.
4. **Capture & Watch** — Start capturing system audio, a single app, or up to 4 Chrome tabs, then turn on your floating overlay.

*中文步骤*
1. **下载、解压并启动** — 前往 [Releases](https://github.com/Dark-Gagaga/MiaoDong-LiveSub/releases/latest) 下载最新便携 `.zip` 包，解压到任意文件夹后运行 `MiaoDong-LiveSub-Standard.exe`（免安装，Chrome 扩展 `extension` 文件夹已随包附带）。*（如从 v0.6.2 或更早版本升级，请手动下载一次 v0.7.0 便携包，后续版本即可在软件内一键自动更新。）*
2. **选择语言** — 默认启用 **中文**，可按需一键开启 **俄语** 或 **越南语**。
3. **选择匹配硬件的预设包** — 打开 **Setup & Models → Quick Setup**，软件会自动检测显存与内存并推荐最合适的离线预设包（从零显存 **极速低延迟** 到 **均衡 GPU** 与 **高精度** 模式）。
4. **开始捕捉与观看** — 开启全系统音频、单个应用或最多 4 个 Chrome 标签页捕捉，再打开悬浮窗即可享受实时字幕。

---

## System Requirements / 系统要求

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Zero-GPU / Everyday PC:** Modern multi-core CPU · **8 GB+ RAM** · **0 MB GPU memory** needed
- **Balanced GPU Experience:** **6–8+ GB VRAM** GPU · **12 GB+ RAM** recommended
- **High-Accuracy GPU Experience:** **10–12+ GB VRAM** GPU · **16 GB+ RAM** recommended
- **Updates:** Click the version button in the top bar anytime to open **Application Updates**, review release notes, download with SHA-256 verification, and **Restart & Install** automatically while preserving your settings, glossary, and downloaded models.

*中文要求*
- **操作系统：** Windows 10 或 Windows 11（64 位）
- **零显存 / 日常电脑：** 现代多核 CPU · 建议 **8 GB+ 内存** · **0 MB 显存** 即可运行
- **均衡 GPU 体验：** **6–8+ GB 显存** 显卡 · 建议 **12 GB+ 内存**
- **高精度 GPU 体验：** **10–12+ GB 显存** 显卡 · 建议 **16 GB+ 内存**
- **软件更新：** 点击软件顶栏版本号按钮即可打开 **Application Updates**，查看更新说明、自动校验 SHA-256 并一键 **Restart & Install** 重启升级，全程保留你的设置、术语表与已下载模型。