# MiaoDong LiveSub (秒懂) — by Dark_GaGaGa 🦆

**English** · [简体中文](README.zh-CN.md)

**Understand any livestream, video, game, or voice call the moment it is spoken.**

*MiaoDong* (秒懂) means **"understand in a second."** **MiaoDong LiveSub** is a fast, lightweight Windows app that turns live **Chinese**, **Russian**, and **Vietnamese** audio into clean, readable **English subtitles** in real time — **100% offline** on your own PC, with no subscriptions, no API bills, and no complicated setup.

**[Download Latest Windows Release](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest)** · **[Release Notes (CHANGELOG)](CHANGELOG.md)**

---

## Why MiaoDong LiveSub?

- **100% Offline & Private** — Your audio and transcripts stay on your computer. No cloud account required, no usage limits, and no per-minute translation fees.
- **Runs on Almost Any PC** — Use lightweight zero-GPU-memory offline packs on everyday laptops, or unlock high-accuracy local AI translation on gaming GPUs.
- **Built for Real Streams & Games** — Strips out background music and game noise, understands casual streamer slang and custom names, and displays tone-marked Pinyin alongside Chinese characters.
- **Watch Up to 4 Streams at Once** — Follow a main stream, a co-stream, a Discord call, and a browser clip simultaneously with independent subtitle overlays and an auto-expanding 2×2 live monitor.
- **Portable & Effortless** — Launch a single Windows app, pick a starter pack tailored to your hardware, and start seeing live subtitles in minutes — no Python or complex runtime installs.

---

## How It Works

MiaoDong LiveSub processes live audio through a smooth, three-stage pipeline — click any stage inside the app to customize it on the fly:

```text
  [ 1. Audio Prep ]  →  [ 2. Live Speech Recognition ]  →  [ 3. Smart Translation & Polish ]
```

1. **Audio Prep** — Cleans up incoming audio by reducing background music, game effects, and chatter, then detects exactly when someone starts and stops speaking so subtitles split naturally at pauses.
2. **Live Speech Recognition** — Shows instant draft words as someone talks and refines each completed sentence for accuracy. Supports **Chinese** (with optional **Pinyin**), **Russian**, and **Vietnamese**, loading only the languages you enable to save memory.
3. **Smart Translation & Polish** — Turns recognized speech into natural English subtitles with three flexible options:
   - **Lightweight Offline Language Packs (CPU · 0 GPU memory):** Ultra-fast downloads for instant everyday translation on any PC.
   - **Local AI Translation (GPU or CPU):** Richer, context-aware translations tuned for casual streamer banter, literal accuracy, or your own custom style.
   - **Optional Cloud / External API:** Connect your own local or cloud provider anytime if you prefer.

   Built-in **speaker labeling** distinguishes voices (click any label to rename them), **English speech detection** skips translating lines already spoken in English, and a **Custom Glossary** keeps streamer nicknames, memes, and game terminology accurate.

---

## Designed for Real Viewing & Gaming

### Capture Anything You Hear
- **All System Audio:** Subtitle everything playing through Windows with zero screen-share popups.
- **Single App Isolation:** Focus on one specific desktop app so notifications, music, or background calls never clutter your captions.
- **Up to 4 Browser Tabs Simultaneously:** Pair with the companion Chrome extension to capture up to four tabs at once — each with its own language, mute control, and overlay.

### Two Clean, Floating Subtitle Overlays
- **Desktop Overlay:** A sleek, transparent, always-on-top window that sits cleanly over full-screen games, videos, and streams. Resize from any edge or corner, adjust text size, toggle original text or Pinyin, control everything from the system tray, and lock click-through instantly with **`Ctrl+Alt+L`**.
- **In-Browser Chrome Overlay:** Smooth inline subtitles right inside your video tab with **click-through (`Pass`) mode** — click video controls underneath while still scrolling subtitle history and revealing the translucent hover toolbar when you need it. History survives reconnects, English-only lines stay clutter-free on a single line, and optional browser page translation leaves original text and Pinyin untouched.

### Live Multi-Tab Monitor & Transcript Export
- Monitor streams side by side in a resizable panel grid that automatically expands from **2 panels to a 2×2 layout** as more tabs connect.
- Save any session anytime as timestamped **`.SRT`** subtitles or clean **`.TXT`** transcripts.

---

## Get Started in Minutes

1. **Download & Launch** — Grab the latest executable from [Releases](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest) and open it directly (no installer required).
2. **Choose Your Languages** — Keep **Chinese** active or toggle **Russian** and **Vietnamese** in one click.
3. **Pick a Hardware-Matched Pack** — Open **Setup & Models → Quick Setup**. MiaoDong automatically checks your GPU and system memory and recommends the best offline starter pack — from **Fast · Low Latency** (zero GPU memory) to **Balanced GPU** and **High Accuracy** modes — with one-click downloads in the built-in Model Manager.
4. **Capture & Watch** — Start capturing **All System Audio**, a single desktop app, or up to 4 Chrome tabs, then turn on your floating overlay and enjoy live subtitles.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Zero-GPU / Everyday PC:** Modern multi-core CPU · **8 GB+ RAM** recommended · **0 MB GPU memory** needed
- **Balanced GPU Experience:** **6–8+ GB VRAM** GPU · **12 GB+ RAM** recommended
- **High-Accuracy GPU Experience:** **10–12+ GB VRAM** GPU · **16 GB+ RAM** recommended
- **Updates:** Click the version button in the top bar anytime to check automatically for new Standard Edition releases from this repository.
