# LipForge — AI Lip-Sync Dubbing Engine

> Automatically dubs video into another language while perfectly modifying the speaker's lip movements using neural viseme synthesis.

---

## Overview

LipForge is a browser-based UI prototype for an AI-powered video dubbing pipeline. It demonstrates the full end-to-end workflow for translating spoken video content into a target language — including voice cloning, phoneme-to-viseme mapping, and per-frame lip mesh synthesis — all without altering the speaker's identity or emotional expression.

The interface is fully interactive and simulates each stage of the dubbing pipeline in real time.

---

## Features

- **Video Upload** — Drag-and-drop or file browser; supports MP4, MOV, AVI up to 4K resolution
- **Waveform Visualization** — Animated audio waveform displayed after video is loaded
- **9 Target Languages** — Spanish, French, German, Japanese, Hindi, Portuguese, Arabic, Mandarin, Italian
- **Voice Cloning** — Preserves the original speaker's timbre and vocal identity in the dubbed output
- **Lip Precision Control** — Neural mesh detail level (1–5 scale)
- **Emotion Retention** — Maps facial expressions through the synthesis process
- **Phoneme Sync Threshold** — Configurable confidence level (50–100%) for alignment accuracy
- **Background Audio Separation** — Isolates and preserves ambient sound independently of speech
- **5-Stage Pipeline Visualizer** — Animated step-by-step progress: Ingest → Audio Extract → Translate & TTS → Lip Synthesis → Final Render
- **Live Phoneme → Viseme Mapping** — Animated mouth-shape frames during the lip synthesis stage
- **Log Console** — Real-time processing log output
- **Download Trigger** — Output download button appears upon pipeline completion

---

## Pipeline Stages

| Stage | Description |
|---|---|
| 1. Video Ingest | Decodes video frames and indexes scene boundaries |
| 2. Audio Extract | Separates speech track from background/ambient audio |
| 3. Translate & TTS | Translates transcript, synthesizes dubbed audio with voice clone |
| 4. Lip Synthesis | Computes per-frame lip mesh aligned to new phoneme sequence |
| 5. Final Render | Composites synthesized lips onto original frames, merges audio |

---

## File Structure

```
lipforge/
├── index.html          # Main application UI (single-file)
├── README.md           # This file
└── REQUIREMENTS.md     # Functional & technical requirements
```

---

## Usage

1. Open `index.html` in any modern browser (Chrome 90+, Firefox 88+, Safari 14+)
2. Drop a video file into the upload zone or click **Browse**
3. Select a target language from the language grid
4. Adjust engine settings as needed
5. Click **▶ Start Dubbing** to run the simulated pipeline
6. Watch the pipeline progress and live lip-sync visualization
7. Click **Download .mp4** when complete

No build step or server required — runs entirely in the browser.

---

## Tech Stack (UI Prototype)

- Vanilla HTML5 / CSS3 / JavaScript (ES2020)
- Google Fonts: Bebas Neue, DM Mono, Playfair Display
- SVG-based viseme mouth frame animation
- CSS custom properties and keyframe animations
- `URL.createObjectURL` for local video preview
- `requestAnimationFrame` for smooth progress interpolation

---

## Backend Integration (Production)

To wire this UI to a real dubbing backend, replace the `startDubbing()` simulation with API calls:

```
POST /api/dub
  Body: { videoFile, targetLanguage, settings: { voiceClone, lipPrecision, emotionRetain, syncConfidence, separateBackground } }
  Returns: { jobId }

GET /api/dub/:jobId/status
  Returns: { stage, progress, logs[] }

GET /api/dub/:jobId/download
  Returns: video/mp4 stream
```

---

## Browser Support

| Browser | Minimum Version |
|---|---|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

---

## License

MIT — free to use, modify, and distribute.
