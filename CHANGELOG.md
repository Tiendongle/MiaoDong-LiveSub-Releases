# Release Notes

Welcome to **MiaoDong LiveSub** (秒懂) by Dark_GaGaGa 🦆! Here is what is new in each update, written in plain English.

## Version 0.7.0 — December 30, 2026

### Portable One-Click Auto-Updates & Complete Portable Package
- **One-Click In-App Self-Updater:** Click the version button in the top bar to open the new **Application Updates** window, read release notes, download updates with a live progress bar, verify file integrity automatically (SHA-256), and click **Restart & Install** to update and relaunch automatically. Your settings, custom glossary, and downloaded models remain untouched.
- **Complete Portable Package (App + Interface + Chrome Extension):** Releases now ship as a single self-contained portable `.zip` containing the app, dashboard/overlay interface, and companion Chrome extension — unzip anywhere and run with no Windows installer required.
- **Safer Portable Upgrades:** Improved portable folder detection when launched from shortcuts, plus automatic backup and rollback if an update swap is ever interrupted. *(Upgrading from v0.6.2 or earlier requires downloading the v0.7.0 portable zip once; future releases update automatically inside the app.)*
- **Fixed Qwen3 Translation Output:** Fixed an issue where Qwen3 translation models could occasionally leak internal reasoning text into live subtitles.

## Version 0.6.2 — December 30, 2026

### Translation Pacing, Overflow Fallback & Setup Polish
- **Smarter Translation Pacing & Tight-VRAM Protection:** Local GPU translation now checks free graphics memory before starting, adapts automatically when memory is tight to avoid slowdown, paces multi-tab requests, and combines short back-to-back speech fragments during fast bursts so subtitles stay caught up.
- **Automatic Firefox NMT Overflow Fallback & Tagging:** Toggle **NMT Overflow** in the Translator panel to automatically route backlog sentences to lightweight Firefox Offline NMT (CPU, 0 VRAM) whenever local GPU translation falls behind. Any overflow-translated line is clearly tagged with a **Firefox NMT** badge in the Dashboard, Desktop Overlay, and Chrome Extension.
- **One-Click Preset Downloads & Setup Checklist:** Choosing a preset that needs missing models now offers a one-click **"Download Missing Files?"** prompt with total download size, and Quick Setup now includes Firefox NMT language packs for your enabled languages.

## Version 0.6.1 — December 30, 2026

### Automatic Updates & Fixes
- **Automatic Standard Update Feed:** The built-in **Updates** button now connects directly to the official MiaoDong LiveSub release feed so you are notified automatically when a new Standard version is available.
- **Firefox Offline NMT Fixes:** Fixed a stale *"runtime not installed yet"* message that could stay visible after downloading a language pack — packs now activate right after download without needing a restart.
- **Translator Toggle Fix:** Fixed clicking the Translator status pill when switching between offline and cloud translation modes.

## Version 0.6.0 — December 30, 2026

### Offline Language-Pack Translation (Firefox NMT)
- **Lightweight offline translation:** Switch to **Firefox NMT** right from the Translator panel and download compact offline language packs for Chinese, Russian, and Vietnamese — fast CPU translation using zero graphics memory.

### Capture Up to 4 Browser Tabs at Once
- **Expanded multi-tab capture:** Stream and monitor up to four browser tabs simultaneously. The live monitor starts with 2 panels and automatically expands into a 2×2 layout as a third or fourth tab connects.

### Upgraded Subtitle Overlay & Click-Through Mode
- **Click-through (`Pass`) mode:** Let clicks pass straight through the subtitle overlay to video players or buttons underneath, while keeping scroll-wheel history browsing, the drag handle, and controls accessible on hover with a light translucent blur.
- **Resize from any edge or corner:** Drag any side or corner of the overlay to resize it, with centered toolbar controls and clean minimum bounds.
- **Smoother inline drafts:** Live spoken drafts now appear at the bottom of the subtitle list without shifting or white-line flashes, and auto-scroll only pauses when you scroll up yourself.
- **Cleaner English & browser-translate support:** English-only lines collapse to a single subtitle line, and browser page translation targets only the subtitle line while leaving original text, pinyin, and controls untouched.
- **History preserved across reconnects:** Reconnecting or restarting keeps your existing subtitle history without overwriting earlier lines.

### Clearer Names & Readouts
- Friendly human-readable names across model selectors and cleaner timing readouts.

## Version 0.5.0 — December 29, 2026

### Simpler, Cleaner Pipeline Controls
- **Grouped pipeline phases:** The top Active Pipeline bar now organizes your workflow into three clear groups — **Audio Prep**, **Speech Recognition (ASR)**, and **Post-Process & Translation**. Click any group to open or close its settings drawer right underneath.
- **Inline settings:** Speech recognition and translator options now live directly inside their own panels, making it faster to switch languages, pick a model, change translation style, or toggle English speech detection without hunting through separate menus.
- **Only load the languages you need:** Disabling Chinese, Russian, or Vietnamese now actually unloads those speech models in the background, saving memory and keeping startup quick.

### Redesigned Setup & Model Manager
- **Organized into clear tabs:** Switch easily between **Quick Setup**, **Models**, and **Browser Extension**.
- **Smarter Quick Setup:** See your **Current Setup** summary at a glance alongside your hardware details, missing downloads, and ready-on-disk items.
- **Four offline performance packs:** Choose from **Fast · Low Latency**, **Balanced · GPU**, **High Accuracy · CPU**, and **High Accuracy · GPU**. All four run completely offline, and switching packs keeps your Noise Removal, Speaker Labels, and Live Draft toggles just the way you set them.
- **Easier model browsing:** Models now follow the order of the pipeline, group clearly by **GPU** vs **CPU**, show release dates, and add **All / GPU / CPU** filters, **Recommended / Newest first** sorting, search, and an **Installed only** toggle.
- **Accurate model list fixes:** Updated the curated model list so recommended speech, language detection, streaming, and lightweight translation models appear reliably.

### New Custom Glossary Window & Resizable Monitor
- **Dedicated Glossary window:** Open **Glossary** from the top bar to search, add, edit, and remove custom streamer names, slang, and game terms in a spacious popup — changes apply on the next spoken sentence.
- **Adjustable subtitle height:** Drag the handle beneath the dual-tab monitor to make your live transcript panels taller or shorter, with a live pixel indicator and double-click to reset.

## Version 0.4.0 — December 29, 2026

### Hardware-Aware Starter Packs & Built-In Update Checks
- **Automatic hardware checks:** Starter packs now evaluate your available graphics memory and system memory and clearly label options as **Recommended**, **Compatible**, **Tight**, or **Blocked** so you can pick settings that run smoothly on your computer.
- **Built-in update checker:** Click the version button in the top bar anytime to check for newer releases without leaving the app.
- **Consistent Standard packaging:** Streamlined the Standard build layout so you only see the clean, essential controls needed for everyday live subtitling.

## Version 0.3.0 — December 28, 2026

### Cross-Platform Foundation
- Reorganized audio capture, graphics monitoring, and background process handling behind a cleaner platform layer to make future Mac support easier while keeping Windows behavior rock solid.

## Version 0.2.1 — December 27, 2026

### Desktop Overlay Fixes
- Fixed floating desktop subtitle overlay communication and startup behavior.
- Positioned the overlay cleanly on your primary monitor and added a subtle empty-state frame so you can see where subtitles will appear before speech starts.
- Fixed permissions for opening folders, picking files, and controlling the overlay from inside the desktop window.

## Version 0.2.0 — December 27, 2026

### Reliability, Security & Audio Polish
- Improved audio resampling and Windows system audio capture stability.
- Strengthened security for saved API keys, local connections, and exported subtitle files.
- Improved download progress handling, background process cleanup, translation error handling, and floating overlay readability.

## Version 0.1.0 — December 27, 2026

### First Release
- Fast, lightweight native Windows desktop app for real-time live stream transcription and English translation — no complicated Python or Node.js setup required.
- Supports **Chinese**, **Russian**, and **Vietnamese** live subtitles with optional tone-marked Pinyin for Chinese.
- Capture **All System Audio**, a single desktop app, or browser tabs with the Chrome extension across two simultaneous monitor panels.
- Includes optional background music/noise removal, voice activity detection, speaker labeling, custom glossary, English speech detection (skip translating English), and offline or cloud translation options.
- Always-on-top transparent **Desktop Overlay** with click-through lock toggle (`Ctrl+Alt+L`), system tray icon, and `.SRT` / `.TXT` transcript export.
