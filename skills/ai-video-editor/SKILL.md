---
name: ai-video-editor
description: "AI video editor and post-production: local FFmpeg editing (cut, captions, loudness, exports), HTML-to-video motion graphics (HyperFrames), Remotion React video, Manim explainers, Motion Canvas, thumbnails, and Canva desktop editing. Triggers: edit video, make a video, cut footage, captions, reel, short, remotion, manim, canva edit."
argument-hint: "[edit|create|hybrid|audit] [input/topic]"
---

# 🎬 AI Video Editor — Master Video Production Combo

Combines **[`ffmpeg-skill`](../ffmpeg-skill/SKILL.md)** (precision local footage & audio surgery via 41 stdlib Python/FFmpeg scripts) with **[`hyperframes`](../hyperframes/SKILL.md)** (programmable HTML/GSAP/Lottie/3D motion-graphics rendering). **Load ONLY the active engine(s) needed** to keep tokens low and output verified.

---

## 🛡️ Iron Law Reporting & Tooling Notes

- **Verified Output Only**: Report exact measured numbers from `probe.py --json`, `check.py`, or `npx hyperframes check --json` (duration, resolution, fps, codec, LUFS, and `Look: <sheet.png>`). Never guess dimensions or skip visual checks after picture changes.
- **No Cloud Dependencies**: `ffmpeg-skill` runs 100% locally (`FFmpeg` + Python stdlib; `doctor` command diagnoses missing optional tools like Whisper/Parakeet only on error). Use `ctx_execute` / file outputs per [`/context-mode`](../context-mode/SKILL.md) if probing huge multi-file JSON batches.

## Map

| Section | Load |
|---|---|
| ⚡ Step 1: Track Routing Matrix | [references/01-step-1-track-routing-matrix.md](references/01-step-1-track-routing-matrix.md) |
| 🎥 Step 2: The 3-Stage Hybrid Studio Workflow (`/ai-video-editor hybrid`) | [references/02-step-2-the-3-stage-hybrid-studio-workflo.md](references/02-step-2-the-3-stage-hybrid-studio-workflo.md) |
| 🧩 Extra engines (Remotion, Manim, Motion Canvas), Canva desktop, thumbnails | [modules/INDEX.md](modules/INDEX.md) |
| 🎞️ Which animator for the job | [references/03-which-animator-for-which-job.md](references/03-which-animator-for-which-job.md) |
| 🖥️ ArtCraft apps by CLI (FilmCraft, EffectCraft, SoundCraft, VectorCraft, DesignCraft) | [`/art_connect`](../art_connect/SKILL.md) |
| 👁️ Look check for thumbnails, frames and title cards | [`/design-craft`](../design-craft/SKILL.md) |
