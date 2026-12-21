## ⚡ Step 1: Track Routing Matrix

| Sub-Command / Need | Engine(s) Loaded | Best Used For |
| :--- | :--- | :--- |
| **`/ai-video-editor edit [media]`** | [`../ffmpeg-skill/SKILL.md`](../../ffmpeg-skill/SKILL.md) | Cutting real video/audio, silence/filler removal, B-roll, multicam sync, HDR→SDR, stabilization, karaoke subtitles, LUFS loudness, audiograms, platform exports (`reels`, `tiktok`, `youtube`, `linkedin`) |
| **`/ai-video-editor create [topic]`** | [`../hyperframes/SKILL.md`](../../hyperframes/SKILL.md) | Building motion-graphics films from scratch: product launches, explainers, animated charts/maps, kinetic typography, title cards, vertical clips, Studio preview renders |
| **`/ai-video-editor hybrid [footage]`** | **Both (`ffmpeg-skill` + `hyperframes`)** | Full studio pipeline: clean real camera/screen footage (`ffmpeg-skill`) → wrap with animated intros, UI callouts & overlays (`hyperframes`) → finish captions/LUFS/exports (`ffmpeg-skill`) |
| **`/ai-video-editor audit [file]`** | `probe.py`, `check.py`, `look.py` · `hyperframes check` | Inspect codec/LUFS/FPS compliance & pixel contact sheets (`--tiles 3x2`) before shipping |
| **`/ai-video-editor remotion [topic]`** | [`remotion-best-practices`](../modules/remotion-best-practices/SKILL.md) | React/Remotion programmatic video: compositions, captions, render, Studio, maps. Remotion is free for individuals and companies up to 3 people; larger companies need its paid licence |
| **`/ai-video-editor manim [concept]`** | [`manim-skill`](../modules/manim-skill/SKILL.md) | 3Blue1Brown-style math, proof and algorithm explainers, optional TTS + subtitles (needs Python `manim` + LaTeX) |
| **`/ai-video-editor motion-canvas [scene]`** | [`motion-canvas`](../modules/motion-canvas/SKILL.md) · [`motion-canvas-agent`](../modules/motion-canvas-agent/SKILL.md) · [`animation-basics`](../modules/animation-basics/SKILL.md) | Code-driven animation in the Motion Canvas editor, with agent screenshot/render checks |
| **`/ai-video-editor canva [design]`** | [`canva-edit`](../modules/canva-edit/SKILL.md) | Edit a video or design in the Canva desktop app through computer-use; asks before export, share, delete or Pro items |
| **`/ai-video-editor thumbnail [video]`** | [`thumbnail-first-frame`](../modules/thumbnail-first-frame/SKILL.md) | CTR thumbnails and first-frame (frame 0) optimization per platform |

---
