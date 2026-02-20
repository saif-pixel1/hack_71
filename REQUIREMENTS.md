# LipForge — Requirements Specification

**Project:** Video Gen Lip-Sync Dubbing Engine
**Version:** 1.0
**Date:** February 2026
**Status:** Draft

---

## 1. Purpose

LipForge automatically dubs a video into a target language while modifying the speaker's lip movements to match the translated audio. The system must be indistinguishable from native-language footage — voice, lip motion, and facial expression must remain coherent and natural.

---

## 2. Functional Requirements

### 2.1 Video Input

| ID | Requirement |
|---|---|
| F-01 | The system SHALL accept video files in MP4, MOV, MKV, AVI, and WebM formats |
| F-02 | The system SHALL support input resolutions up to 4K (3840×2160) |
| F-03 | The system SHALL support input videos up to 10 minutes in duration |
| F-04 | The system SHALL support input frame rates of 24, 25, 30, 60 fps |
| F-05 | The system SHALL display a waveform preview of the extracted audio after upload |
| F-06 | The system SHALL reject files that are not valid video formats with a descriptive error |

### 2.2 Language Support

| ID | Requirement |
|---|---|
| F-07 | The system SHALL support dubbing into a minimum of 9 target languages at launch: Spanish, French, German, Japanese, Hindi, Portuguese, Arabic, Mandarin, Italian |
| F-08 | The system SHALL auto-detect the source language of the video |
| F-09 | The system SHALL prevent selection of the same source and target language |
| F-10 | The system SHOULD support expansion to 32+ languages via configuration |

### 2.3 Audio Processing

| ID | Requirement |
|---|---|
| F-11 | The system SHALL separate speech audio from background/ambient audio before processing |
| F-12 | The system SHALL transcribe the source speech with word-level timestamps |
| F-13 | The system SHALL translate the transcript into the target language |
| F-14 | The system SHALL synthesize target-language speech using a voice clone of the original speaker |
| F-15 | The system SHALL align synthesized audio duration to match original segment timings within ±5% |
| F-16 | The system SHALL preserve background audio and re-merge it with the final output |
| F-17 | The system SHALL output audio at minimum 48kHz, 16-bit stereo |

### 2.4 Voice Cloning

| ID | Requirement |
|---|---|
| F-18 | The system SHALL clone the speaker's vocal timbre, pitch range, and speaking style |
| F-19 | The system SHALL support toggling voice cloning on/off; when off, a neutral TTS voice SHALL be used |
| F-20 | The voice clone SHALL maintain speaker identity with a mean opinion score (MOS) ≥ 3.8 |

### 2.5 Lip Synthesis

| ID | Requirement |
|---|---|
| F-21 | The system SHALL detect and track all speaker faces in the video per-frame |
| F-22 | The system SHALL generate a phoneme sequence from the synthesized target-language audio |
| F-23 | The system SHALL map phonemes to visemes (mouth shapes) using a language-appropriate phoneme-viseme table |
| F-24 | The system SHALL synthesize per-frame lip mesh deformations aligned to the target audio timeline |
| F-25 | The system SHALL blend synthesized lip regions seamlessly with the original face using neural inpainting |
| F-26 | The lip sync accuracy SHALL achieve a sync confidence score ≥ 80% by default, configurable between 50–100% |
| F-27 | The system SHALL support lip precision levels 1–5, where level 5 uses full 3D facial mesh deformation |
| F-28 | The system SHALL retain non-lip facial expressions (eyebrows, eyelids, cheeks) unchanged |

### 2.6 Output

| ID | Requirement |
|---|---|
| F-29 | The system SHALL output a single MP4 file (H.264/AAC) at the same resolution and frame rate as the input |
| F-30 | The system SHALL provide a download link upon pipeline completion |
| F-31 | The system SHALL preserve all original video metadata (creation date, codec info) where possible |
| F-32 | The system SHOULD support optional subtitle burn-in of the translated transcript |

### 2.7 Pipeline & Progress

| ID | Requirement |
|---|---|
| F-33 | The UI SHALL display a 5-stage pipeline with real-time step status (pending / active / done) |
| F-34 | The UI SHALL display a percentage progress bar updated at minimum every 500ms |
| F-35 | The UI SHALL display a scrollable log console with timestamped processing events |
| F-36 | The UI SHALL show a live viseme animation panel during the lip synthesis stage |
| F-37 | The user SHALL be able to cancel a job in progress and reset the UI |

---

## 3. Non-Functional Requirements

### 3.1 Performance

| ID | Requirement |
|---|---|
| NF-01 | A 1-minute 1080p video SHALL be processed in under 4 minutes on reference hardware (see §6) |
| NF-02 | GPU acceleration SHALL be used for both audio synthesis and lip mesh inference |
| NF-03 | The system SHALL support concurrent job processing for up to 10 simultaneous users (SaaS mode) |

### 3.2 Accuracy

| ID | Requirement |
|---|---|
| NF-04 | Lip sync offset SHALL not exceed ±1 video frame (±41ms at 24fps) |
| NF-05 | Translation quality SHALL achieve BLEU score ≥ 35 on standard benchmarks for supported language pairs |
| NF-06 | Speaker re-identification accuracy after voice cloning SHALL be ≥ 90% in blind listening tests |

### 3.3 Usability

| ID | Requirement |
|---|---|
| NF-07 | The UI SHALL be fully operable via keyboard and mouse |
| NF-08 | The UI SHALL be responsive and functional on screens ≥ 375px wide |
| NF-09 | Core UI interactions SHALL respond within 100ms |
| NF-10 | Error states SHALL display a human-readable message and suggested resolution |

### 3.4 Security

| ID | Requirement |
|---|---|
| NF-11 | Uploaded videos SHALL be transmitted over HTTPS/TLS 1.3 only |
| NF-12 | Uploaded files SHALL be stored ephemerally and purged within 24 hours of job completion |
| NF-13 | No user video data SHALL be used for model training without explicit opt-in consent |

### 3.5 Compatibility

| ID | Requirement |
|---|---|
| NF-14 | The frontend SHALL support Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| NF-15 | The backend SHALL run on Linux (Ubuntu 22.04+) with CUDA 11.8+ or ROCm 5.4+ |

---

## 4. System Architecture (High-Level)

```
┌─────────────────────────────────────────────────────────┐
│                     Browser Client                      │
│  Upload → Language Select → Settings → Progress UI      │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS / WebSocket
┌──────────────────────▼──────────────────────────────────┐
│                   API Gateway / Queue                   │
└──────────┬──────────────────────────────────┬───────────┘
           │                                  │
┌──────────▼──────────┐          ┌────────────▼──────────┐
│  Audio Pipeline     │          │  Video Pipeline       │
│  · ASR (Whisper)    │          │  · Face Detection     │
│  · Translation      │          │  · Landmark Tracking  │
│  · TTS + VC         │          │  · Lip Mesh Synthesis │
└──────────┬──────────┘          └────────────┬──────────┘
           │                                  │
┌──────────▼──────────────────────────────────▼──────────┐
│                  Compositor / Renderer                  │
│   Merge synthesized lips + preserved expressions        │
│   Re-attach background audio → encode MP4 output        │
└─────────────────────────────────────────────────────────┘
```

---

## 5. Engine Settings Reference

| Setting | Type | Range / Options | Default | Description |
|---|---|---|---|---|
| Target Language | Enum | 9 languages | Spanish | Language for dubbing output |
| Voice Cloning | Boolean | On / Off | On | Preserve speaker vocal identity |
| Lip Precision | Integer | 1–5 | 4 | Neural mesh deformation detail level |
| Emotion Retain | Boolean | On / Off | On | Preserve non-lip facial expressions |
| Sync Confidence | Integer | 50–100% | 82% | Minimum phoneme alignment threshold |
| Background Audio | Boolean | On / Off | On | Preserve and re-merge ambient sound |

---

## 6. Reference Hardware

| Component | Specification |
|---|---|
| CPU | 16-core x86-64, 3.0GHz+ |
| GPU | NVIDIA RTX 3090 (24GB VRAM) or equivalent |
| RAM | 64GB DDR4 |
| Storage | NVMe SSD, 500GB+ |
| OS | Ubuntu 22.04 LTS |
| CUDA | 11.8+ |

---

## 7. Out of Scope (v1.0)

- Multi-speaker diarization (multiple voices in one video)
- Real-time / live-stream dubbing
- Dubbing of on-screen text or graphics
- Subtitle generation as a standalone feature
- Mobile native apps (iOS / Android)
- Offline / on-device processing

---

## 8. Open Questions

1. Should the system support multiple speakers in a single video for v1.1?
2. What is the maximum acceptable processing time before a user expects asynchronous notification (email/webhook)?
3. Should translated transcripts be editable by the user before synthesis begins?
4. Is watermarking of output videos required for free-tier users?

---

## 9. Glossary

| Term | Definition |
|---|---|
| ASR | Automatic Speech Recognition — converts audio to text |
| TTS | Text-to-Speech — synthesizes audio from text |
| VC | Voice Conversion / Cloning — transfers vocal identity to synthesized speech |
| Viseme | Visual phoneme — the mouth shape corresponding to a spoken sound |
| Phoneme | The smallest unit of sound in a language |
| Lip Mesh | A 3D geometric representation of lip surface used for deformation |
| MOS | Mean Opinion Score — perceptual quality rating scale (1–5) |
| BLEU | Bilingual Evaluation Understudy — machine translation quality metric |
| Inpainting | Neural technique to seamlessly fill or replace regions in an image/video |
