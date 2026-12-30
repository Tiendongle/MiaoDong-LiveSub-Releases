# MiaoDong LiveSub (秒懂) — by Dark_GaGaGa 🦆

**MiaoDong LiveSub** is a fast, lightweight Windows desktop app for real-time live stream transcription and English translation — designed to run **100% offline** on your own hardware with no required cloud account, Python install, or complicated setup.

- **Latest Release:** [Download Latest Windows Build](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest)
- **Release Notes:** [CHANGELOG.md](CHANGELOG.md)

---

## Key Features

### Multi-Source Audio Capture & Live Monitor
- **Capture All System Audio:** Listen to everything playing through your default Windows output device with no screen-share prompt.
- **Single Desktop App Isolation:** Target a single running application directly so unrelated notifications, music, or calls stay out of your subtitles.
- **Companion Chrome Extension (Up to 4 Tabs at Once):** Capture audio from up to **4 simultaneous browser tabs**, each with its own isolated audio stream, language setting, mute toggle, and subtitle overlay.
- **Dynamic Live Multi-Tab Monitor:** Starts with 2 side-by-side transcript panels and automatically expands into a **2×2 grid** when a 3rd or 4th tab connects. Drag the horizontal handle underneath to resize panel height (double-click to reset).

### Three-Phase Real-Time Pipeline
Click any of the three grouped phases in the top **Active Pipeline** bar to open or close its settings drawer inline:

1. **Audio Prep (CPU · 0 MB GPU memory)**
   - **Speech Denoiser:** Optional neural noise removal (**DPDFNet8** or **DPDFNet4**) that suppresses background music, game audio, and chatter before speech recognition.
   - **Voice Activity Detection (VAD):** Powered by **FireRedVAD** or **Silero VAD** with tunable sensitivity threshold, pause length for splitting sentences, and maximum chunk length.

2. **Speech Recognition (ASR)**
   - **Supported Languages:** **Chinese (Mandarin)** with optional tone-marked **Pinyin**, **Russian**, and **Vietnamese**.
   - **Selective Language Loading:** Disable languages you are not using to unload their models automatically and save memory.
   - **Instant Live Drafts + High-Accuracy Final ASR:** Stream immediate italic drafts while someone is speaking on CPU, then refine each finished sentence using curated offline models such as **Qwen3-ASR (0.6B / 1.7B)**, **Cohere Transcribe 2.0 Nano**, **Paraformer-ZH**, **GigaAM v3 (Russian)**, **T-one Streaming (Russian)**, and **Zipformer 30M (Vietnamese)**.

3. **Post-Process & Translation**
   - **Three Translation Modes:**
     - **Firefox NMT (Offline · CPU · 0 MB GPU memory):** Lightweight downloadable language packs for Chinese, Russian, and Vietnamese for fast, zero-VRAM offline translation.
     - **Local AI Translator (Offline · GPU or CPU):** Run local translation specialists (**Hy-MT3 1.8B**, **Qwen3-4B**, or **Qwen3.5-9B**) with **Casual Streamer**, **Literal**, or **Custom** translation styles and fast skip-thinking mode.
     - **Cloud / External API:** Optional presets for **Ollama**, **LM Studio**, **OpenAI**, **Gemini**, **DeepSeek**, and **Groq** with saved API key masking.
   - **Skip English Speech (Language ID):** Automatically detects spoken English sentences using **Whisper-Tiny LID** (CPU, 0 MB GPU memory) and skips unnecessary translation.
   - **Speaker Labeling:** Separates and labels speakers locally on CPU (0 MB GPU memory) with **3D-Speaker CAM++** or **ERes2NetV2** — click any speaker badge to rename them for the session, or reset voiceprints anytime.
   - **Dedicated Custom Glossary Window:** Open **Glossary** from the top bar to search, add, edit, and remove custom streamer names, slang, and game terms. Updates apply on the very next spoken sentence.

### Floating Subtitle Overlays
- **Desktop Overlay:** Frameless, transparent, always-on-top window with stream selector, **8-way edge and corner resizing**, font size controls (`A-` / `A+`), `Orig` / `Py` toggles, system tray menu, saved position/size, and a global **`Ctrl+Alt+L`** click-through lock hotkey.
- **In-Browser Chrome Overlay:**
  - **Click-Through (`Pass`) Mode:** Click buttons, menus, and video players right through the overlay while keeping scroll-wheel history browsing, the drag handle, and toolbar controls accessible on hover with a subtle translucent blur.
  - **Smooth 8-Way Resizing & Centered Controls:** Resize from any edge or corner with a minimum safe size and centered toolbar buttons that stay put as you resize.
  - **Inline Live Drafts:** In-progress speech flows directly at the bottom of the subtitle list without layout shifting or flashes, and auto-scroll only pauses when you scroll up yourself.
  - **Smart English & Browser-Translate Support:** English-only lines collapse to a single clean subtitle line, and original text, Pinyin, and controls are shielded so Chrome's built-in page translation translates only the subtitle line.
  - **Reconnect-Safe History:** Reconnecting or restarting keeps your existing subtitle history intact without overwriting earlier lines.

### Guided Setup, Hardware Guards, Exports & Updates
- **Quick Setup & Hardware Checks:** Automatically detects your GPU VRAM and system RAM and rates four 100%-offline starter packs as **Recommended**, **Compatible**, **Tight**, or **Blocked**:
  - **Fast · Low Latency** (CPU-first, lowest resource use)
  - **Balanced · GPU** (recommended sweet spot for 6–8+ GB GPUs)
  - **High Accuracy · CPU** (best offline accuracy with 0 MB GPU memory)
  - **High Accuracy · GPU** (best overall quality for 10–12+ GB GPUs)
  - Switching starter packs keeps your Noise Removal, Speaker Labels, and Live Draft toggles just the way you set them.
- **Built-In Model Manager:** Browse models in pipeline order, grouped by **GPU** vs **CPU**, with release dates, **All / GPU / CPU** filters, **Recommended / Newest first** sorting, live search, an **Installed only** toggle, and one-click download/delete.
- **Transcript Export:** Export any tab's subtitle history as timestamped **`.SRT`** subtitles or plain **`.TXT`** transcripts.
- **Built-In Update Checker:** Click the version button in the top bar anytime to check for newer **Standard Edition** releases directly from this repository.

---

## Quick Start

1. **Download & Launch:** Grab the latest Windows executable from [Releases](https://github.com/Tiendongle/MiaoDong-LiveSub-Releases/releases/latest) and run it (no installer needed).
2. **Pick Your Languages:** Leave **Chinese** enabled by default or toggle **Russian** / **Vietnamese** as needed.
3. **Run Quick Setup:** Open **Setup & Models → Quick Setup**, review your hardware rating, choose an offline starter pack (or pick **Firefox NMT** packs in the **Models** tab for zero-VRAM translation), and download any missing items.
4. **Start Capturing Audio:** Select **All System Audio** or a specific desktop app from the **Desktop Audio** bar — or load the companion Chrome extension from **Setup & Models → Browser Extension** to capture up to 4 browser tabs.
5. **Turn On Your Overlay:** Click **Desktop Overlay** (use `Ctrl+Alt+L` to lock/unlock click-through) or use the in-browser overlay on any captured Chrome tab.

---

## System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **CPU-Only / Firefox NMT Mode:** Modern multi-core CPU, **8 GB+ RAM** recommended, **0 MB GPU VRAM** required
- **Balanced GPU Mode:** **6–8+ GB VRAM** GPU, **12 GB+ RAM** recommended
- **High Accuracy GPU Mode:** **10–12+ GB VRAM** GPU, **16 GB+ RAM** recommended
- **Disk Space:** Varies by selected models (~50–150 MB for Firefox NMT language packs + CPU speech models; ~2–9 GB for optional GPU models)
