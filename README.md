# 🎬 Montreal MC — Studio Broadcast & Cinema Screening Deck

> **Broadcast Control // YouTube Screening Deck, Segment Looper & Cue Sheet Console**

A studio-grade YouTube screening and broadcast deck built with a warm-obsidian and anodized aluminum aesthetic. Designed for session queuing, scrubbable timeline navigation, A-B segment looping, timestamped cue sheets with JSON export/import, speed-adjusted ETA telemetry, and studio bias lighting.

🌐 **Live Deployment & Source Code:** [Montreal MC Console](https://breaultalex44-cmd.github.io/MMC/)

---

## 📋 Table of Contents

1. [Overview & Features](#-studio-features--capabilities)
2. [Technical Stack](#-technical-stack)
3. [Quick Start / Local Deployment](#-quick-start--local-deployment)
4. [Keyboard Shortcuts](#-keyboard-shortcuts)
5. [System Manual & Wiki](#-system-manual--wiki)

---

## 🎯 Studio Features & Capabilities

### 📡 1. Source Ingestion & Session Queue

- **Universal URL & ID Parser:** Load videos by pasting standard watch URLs, `youtu.be` shortlinks, `/shorts/`, `/live/`, `/embed/`, or raw 11-character video IDs.
- **Session Queue & Auto-Advance:** Build a multi-item screening queue, reorder or remove items, jump into any queued stream, and optionally auto-advance when a video finishes.
- **Demo Reel & Recent History:** Load a built-in demo broadcast reel in one click or revisit recently played streams persisted in `localStorage`.

### 🎛️ 2. Screening Stage & Custom Transport HUD

- **Broadcast Tally & Bias Lighting:** Live status indicators (`STANDBY`, `ON AIR`, `PAUSED`, `BUFFERING`, `CUED`, `ENDED`, `ERROR`) paired with toggleable **Studio Bias Glow** behind the player stage.
- **Scrubbable Timeline & Buffer Bar:** Click or drag across the custom timeline bar to scrub through playback, with visual indicators for buffered progress and active A-B loop spans.
- **Transport & Playback Rate Controls:** Play/pause, mute/unmute with volume slider, retrograde/prograde time jumps (`-60s`, `-30s`, `-10s`, `-5s`, `+5s`, `+10s`, `+30s`, `+60s`), and playback speeds from `0.25x` to `2.00x`.
- **Theater & Fullscreen Modes:** Switch between standard deck layout, widescreen **Theater Mode**, or full-stage **Fullscreen**.

### 🔁 3. A-B Segment Looper & Timestamp Cue Sheet

- **A-B Segment Looping:** Mark Point A (`In`) and Point B (`Out`), clear markers, and toggle continuous looping between the two timestamps.
- **Timestamped Cue Markers:** Drop labeled cue notes at the current playback time, jump to any cue on click, delete individual cues, and export or import cue sheets as `.json` files.

### 📊 4. Telemetry, Resolution Engine & UI Scaling

- **Speed-Adjusted ETA Telemetry:** Real-time remaining time countdown and wall-clock finish estimate (`ETA`) dynamically adjusted for the active playback speed.
- **Resolution Engine:** Request specific stream qualities (`Auto`, `144p`, `240p`, `360p`, `480p`, `720p HD`, `1080p Full HD`, `1440p QHD`, `2160p 4K`, or `Highest Available`), trigger a **Force Max** request, re-check stream status, and inspect requested, active, and available quality levels.
- **Interface Scaling:** Scale the UI dynamically between **Compact** (`0.9x`), **Standard** (`1.0x`), **Large** (`1.1x`), and **Extra Large** (`1.2x`).

---

## 🛠️ Technical Stack

| Component | Architecture |
| --- | --- |
| **Frontend** | Vanilla HTML5, Modern ES6+ JavaScript, CSS3 |
| **Styling** | Warm-Obsidian & Anodized Aluminum Custom Properties, Backdrop Blur, `Plus Jakarta Sans` & `JetBrains Mono` Fonts |
| **Storage** | Browser `localStorage` for persistent session queue, playback history, cue markers, and preferences |
| **API Integration** | Official YouTube IFrame Player API |

git clone [https://github.com/breaultalex44-cmd/MMC.git](https://github.com/breaultalex44-cmd/MMC.git)
cd MMC
# Open index.html directly in your browser
