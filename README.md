# MiaoDong LiveSub (秒懂字幕) — by Dark_GaGaGa 🦆

**Understand any livestream, video, game, or voice call the moment it is spoken.**
**听到的每一句直播、视频、游戏语音与通话，开口即懂。**

*MiaoDong* (秒懂) means **"understand in a second."** **MiaoDong LiveSub** is a fast, lightweight Windows app that turns live **Chinese**, **Russian**, and **Vietnamese** audio into clean, readable **English subtitles** in real time — **100% offline** on your own PC, with no subscriptions, no API bills, and no complicated setup.
**秒懂字幕（MiaoDong LiveSub）** 是一款轻量、高速的 Windows 桌面实时字幕与翻译工具，可将 **中文**、**俄语**、**越南语** 实时转写并翻译为清晰易读的 **英文字幕** —— **100% 本地离线运行**，无需订阅、无需支付 API 费用，也无需繁琐配置。

**[Download Latest Windows Release · 下载最新版本](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest)** · **[Release Notes · 更新日志](CHANGELOG.md)**

---

## Why MiaoDong LiveSub? · 为什么选择秒懂字幕？

- **100% Offline & Private · 100% 本地离线与隐私保护**
  Your audio and transcripts stay on your computer — no cloud account required, no usage limits, and no per-minute translation fees.
  所有音频和字幕记录都只留在你的电脑里，无需云端账号、没有时长限制、没有按分钟计费的翻译开销。
- **Runs on Almost Any PC · 几乎适配所有电脑**
  Use lightweight zero-GPU-memory offline packs on everyday laptops, or unlock high-accuracy local AI translation on gaming GPUs.
  普通轻薄本可使用超轻量的零显存离线语言包；独显游戏本或台式机可解锁更高精度的本地 AI 翻译。
- **Built for Real Streams & Games · 专为真实直播与游戏场景打造**
  Reduces background music and game noise, understands casual streamer slang and custom names, and displays tone-marked Pinyin alongside Chinese characters.
  自动削弱背景音乐与游戏音效，精准理解主播口语、网络梗与自定义术语，并支持中文同步显示带声调拼音。
- **Watch Up to 4 Streams at Once · 同时观看最多 4 个音频源**
  Follow a main stream, co-stream, voice call, and browser clip simultaneously with independent overlays and an auto-expanding 2×2 live monitor.
  可同时捕捉主直播间、联机直播、语音通话和网页视频，拥有独立字幕悬浮窗与自动扩展的 2×2 实时监控面板。
- **Portable & Effortless · 便携即用，省心省力**
  Launch a single Windows app, pick a starter pack tailored to your hardware, and start seeing live subtitles in minutes — no Python or complex runtime installs.
  打开单个 Windows 程序，选择匹配硬件的预设包即可快速开启实时字幕，无需安装 Python 或复杂环境。

---

## How It Works · 工作原理

MiaoDong LiveSub processes live audio through a smooth, three-stage pipeline — click any stage inside the app to customize it on the fly.
软件通过简洁流畅的三阶段流水线处理实时音频 —— 在顶部点击任意阶段即可随时展开调整。

```text
  [ 1. Audio Prep ]  →  [ 2. Live Speech Recognition ]  →  [ 3. Smart Translation & Polish ]
  [ 1. 音频预处理 ]  →  [ 2.     实时语音识别      ]  →  [ 3.     智能翻译与润色      ]
```

1. **Audio Prep · 音频预处理**
   Reduces background music, game effects, and chatter, then detects exactly when someone starts and stops speaking so subtitles split naturally at pauses.
   抑制背景音乐、游戏音效与环境杂音，智能判断说话起止时机，让字幕在自然停顿处清晰切分。
2. **Live Speech Recognition · 实时语音识别**
   Shows instant draft words as someone talks and refines each completed sentence for accuracy. Supports **Chinese** (with optional **Pinyin**), **Russian**, and **Vietnamese**, loading only enabled languages to save memory.
   说话瞬间即显示实时草稿，整句说完后自动精修定稿。支持 **中文**（可选 **拼音**）、**俄语**、**越南语**，仅加载已启用的语言以节省内存。
3. **Smart Translation & Polish · 智能翻译与润色**
   Turns recognized speech into natural English subtitles with three flexible modes · 提供三种灵活的翻译模式：
   - **Lightweight Offline Language Packs (CPU · 0 GPU memory) · 轻量离线语言包：** Compact downloads for instant everyday translation on any PC. 体积小、响应快，任何电脑都能流畅离线翻译。
   - **Local AI Translation (GPU or CPU) · 本地 AI 翻译：** Richer, context-aware translations tuned for casual streamer banter, literal accuracy, or your own custom style. 更注重上下文语境，支持 **轻松主播**、**直译** 与 **自定义风格**。
   - **Optional Cloud / External API · 可选云端 / 外部 API：** Connect your own local or cloud provider anytime if you prefer. 可随时接入自己的本地或云端接口。

   Also includes **speaker labeling** (click to rename), **English speech detection** (skips already-English lines), and a **Custom Glossary** for streamer names, memes, and game terms.
   内置 **说话人区分**（点击即可重命名）、**英文语音自动跳过翻译**，以及 **自定义术语表**，确保主播昵称、热梗与游戏术语翻译准确。

---

## Designed for Real Viewing & Gaming · 为真实观播与游戏体验而生

### Capture Anything You Hear · 想听什么，就能抓什么
- **All System Audio · 全系统音频：** Subtitle everything playing through Windows with zero screen-share popups. 无需屏幕共享提示，直接为 Windows 输出的所有声音生成字幕。
- **Single App Isolation · 单应用音频隔离：** Focus on one desktop app so notifications, music, or background calls stay out of your captions. 只捕捉指定桌面程序，避免通知、音乐或后台通话混入字幕。
- **Up to 4 Browser Tabs Simultaneously · 最多 4 个浏览器标签页同步捕捉：** Pair with the companion Chrome extension to capture up to four tabs at once — each with its own language, mute control, and overlay. 搭配配套 Chrome 扩展同时捕捉最多四个标签页，每个都拥有独立语言、静音与悬浮窗。

### Two Clean Floating Overlays · 两套清爽的悬浮字幕窗
- **Desktop Overlay · 桌面悬浮窗：** Transparent, always-on-top window over full-screen games, videos, and streams. 8-way resize, text size & original/Pinyin toggles, system tray control, and global **`Ctrl+Alt+L`** click-through lock. 无边框透明置顶，支持八方向缩放、字号与原文/拼音开关、系统托盘控制及 **`Ctrl+Alt+L`** 一键鼠标穿透锁定。
- **In-Browser Chrome Overlay · 浏览器内嵌悬浮窗：** Smooth inline subtitles with **click-through (`Pass`) mode** — click video controls underneath while scrolling subtitle history and revealing the translucent hover toolbar when needed. History survives reconnects, English-only lines collapse cleanly, and optional browser page translation leaves original text and Pinyin untouched. 支持 **点击穿透（`Pass`）模式**，可穿透操作视频播放器并悬停滚动历史字幕；断线重连保留历史，纯英文自动单行显示，浏览器自带翻译也不会误翻原文和拼音。

### Live Multi-Tab Monitor & Export · 实时多标签监控与导出
- Resizable side-by-side panels automatically expand from **2 panels to a 2×2 grid** as more tabs connect. 可拖拽调整高度，并在接入第 3、第 4 个标签页时自动从 **2 栏扩展为 2×2 网格**。
- Export any session anytime as timestamped **`.SRT`** subtitles or clean **`.TXT`** transcripts. 随时导出带时间轴的 **`.SRT`** 字幕或纯文本 **`.TXT`** 记录。

---

## Get Started in Minutes · 几分钟快速上手

1. **Download & Launch · 下载并启动** — Grab the latest executable from [Releases](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest) and run it directly (no installer needed). 前往 Releases 下载最新版本直接运行（免安装）。
2. **Choose Your Languages · 选择语言** — Keep **Chinese** active or toggle **Russian** and **Vietnamese** in one click. 默认启用 **中文**，可按需一键开启 **俄语** 或 **越南语**。
3. **Pick a Hardware-Matched Pack · 选择匹配硬件的预设包** — Open **Setup & Models → Quick Setup** to check your GPU/RAM rating and download an offline starter pack (**Fast · Low Latency**, **Balanced GPU**, or **High Accuracy**). 打开 **Setup & Models → Quick Setup** 查看硬件评级并一键下载离线预设包。
4. **Capture & Watch · 开始捕捉与观看** — Start capturing system audio, a single app, or up to 4 Chrome tabs, then turn on your floating overlay. 开启音频捕捉与悬浮窗即可享受实时字幕。

---

## System Requirements · 系统要求

- **OS · 操作系统：** Windows 10 / Windows 11 (64-bit / 64 位)
- **Zero-GPU / Everyday PC · 零显存电脑：** Multi-core CPU · **8 GB+ RAM** · **0 MB GPU memory / 0 显存**
- **Balanced GPU · 均衡 GPU：** **6–8+ GB VRAM** · **12 GB+ RAM**
- **High-Accuracy GPU · 高精度 GPU：** **10–12+ GB VRAM** · **16 GB+ RAM**
- **Updates · 软件更新：** Click the version button in the top bar anytime to check for new Standard Edition releases. 点击顶栏版本号按钮即可自动检测新版本。