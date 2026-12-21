## 🎥 Step 2: The 3-Stage Hybrid Studio Workflow (`/ai-video-editor hybrid`)

Use when combining recorded footage with motion graphics (or pick Stage 1/3 for pure `edit`, Stage 2 for pure `create`):

```mermaid
flowchart LR
    P0["Stage 0: Protect\n/version-control save\nNever overwrite raw source"] --> S1["Stage 1: Ingest & Clean (ffmpeg-skill)\nprobe → silence/cut → stabilize/color/audio"]
    S1 --> S2["Stage 2: Motion Compose (hyperframes)\nassets/ video + GSAP overlays → check → preview → render"]
    S2 --> S3["Stage 3: Finish & Deliver (ffmpeg-skill)\ncaption/loudness → render --template → check & look"]
```

### Stage 0: Version & Source Safety
- **Keep Originals Untouched**: Never pass `--overwrite` against raw source footage.
- **Checkpoint Project Work**: If editing inside a code/video project repo, run [`/version-control save "pre-video"`](../../version-control/SKILL.md) so compositions and project configs revert cleanly in 1 prompt.

### Stage 1: Footage & Audio Prep (`ffmpeg-skill`)
- Run scripts directly via `python` (Windows) / `python3` (POSIX) from `../ffmpeg-skill/scripts/`:
  1. `probe.py input.mp4 --json` (read real dimensions, VFR/CFR, HDR/SDR, channels, LUFS).
  2. Lossless trim/cut (`cut.py`), jump cuts/pauses (`silence.py --speech-aware`), iPhone HDR (`color.py --to-sdr`), stabilization (`stabilize.py`), voice cleanup (`audio.py --voice`), sync (`sync.py --replace-audio`).
  3. Place cleaned clip(s) into `assets/` if mounting into HyperFrames.

### Stage 2: Motion Graphics & Film Composition (`hyperframes`)
1. Initialize/open composition (`npx hyperframes init <dir> --skip-skills --skill=hyperframes`; capture live UI via `npx hyperframes capture <url> --json`).
2. Follow the strict HyperFrames contract:
   - Mount cleaned footage via `assets/...` (no leading `/`) with `<video data-has-audio="true">` (else `muted`) and separate `<audio id="...">`.
   - Use `.clip` with `data-start` / `data-duration`, register `window.__timelines[...]`, keep copy inside `90%` action-safe / `80%` title-safe zones, and apply footage grades via `npx hyperframes media-treatment` (never CSS filters).
3. Validate (`npx hyperframes check --json`) + inspect (`npx hyperframes snapshot --review`) → open HyperFrames desktop app preview → render master `.mp4`.

### Stage 3: Mastering, Captions & Platform Export (`ffmpeg-skill`)
1. Add styled/karaoke subtitles (`caption.py master.mp4 --transcribe --animate pop --karaoke` or `--srt subs.srt` **after** cropping so captions stay on-frame).
2. Normalize audio loudness (`loudness.py`, e.g. `-14 LUFS`) or duck BGM (`audio.py --music bed.mp3 --duck`).
3. Render target format (`render.py --template reels|tiktok|youtube|linkedin|x` or `export.py`).
4. **Mandatory Verification Gate**:
   - Format compliance: `check.py final.mp4 --platform <X> --expect-identity <S:M>` + `probe.py final.mp4 --json`.
   - Visual pixel inspection: `look.py final.mp4 --tiles 3x2` → view generated PNG contact sheet and confirm safe zones, crisp contrast, and zero overlap.

---
