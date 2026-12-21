---
name: ffmpeg-skill
description: 'Edit video and audio with local FFmpeg: cut, join, reframe, speed, captions, overlays, silence removal, sync, loudness, HDR to SDR, platform exports. Use for mp4, mov, wav, m4a, footage, captions, reels, shorts, YouTube/TikTok delivery, or LUFS, even without saying edit. Needs FFmpeg 6.1+; stdlib only.'
---

# ffmpeg-skill


## Before you run anything: what to ask, what to assume

Ask only when the answer changes the output and the request does not imply it; bundle open choices
into one proposal ("Reels: 9:16 padded, 60 s, -14 LUFS, no captions — OK?"). Never ask what a probe tells.

- **Destination** sets aspect, length, loudness, codec; "export/post/deliver" with none named: ask.
- **Duration** without a method: choose what to keep first. Drop dead air (`silence.py`) and unwanted spans, or `fit.py in.mp4 --duration 60 --method trim` for a simple trim; `--method speed` when asked to retime. Ask when the intended edit is unclear. A large implicit retime fails with `fit_method_required`.
- **Captions** without text: `--transcribe --language ja` (name the spoken language; other than English needs a Whisper engine) if an engine exists, else ask; never invent dialogue.
- **Brand, CJK text, crop position:** `references/workflow.md` (ask/assume section).
- Anything else: pick the conventional default, say so, offer the alternative in one line.


## Things that look right but are wrong

One line each; open the linked `references/gotchas.md` section when the job is in that area.

- HDR re-encoded through an SDR path goes flat. -> [#hdr-and-colour](references/gotchas.md#hdr-and-colour)
- Log footage is tagged SDR and looks grey. -> [#log-footage](references/gotchas.md#log-footage)
- Re-encodes drop alpha unless `--keep-alpha`. -> [#alpha-channels](references/gotchas.md#alpha-channels)
- A `-c copy` cut can start on a wrong frame. -> [#keyframe-cuts](references/gotchas.md#keyframe-cuts)
- VFR phone/screen clips go CFR on re-encode. -> [#variable-frame-rate](references/gotchas.md#variable-frame-rate)
- Sync `confidence` under 0.3 is suspect. -> [#sync-multicam-and-drift](references/gotchas.md#sync-multicam-and-drift)
- Normalised audio can still clip. -> [#loudness-and-ambience](references/gotchas.md#loudness-and-ambience)
- Captions before a crop land off-frame. -> [#captions-…](references/gotchas.md#captions-fonts-and-text-order)
- Colour emoji need `--emoji-assets DIR`. -> [#emoji](references/gotchas.md#emoji)
- No font for the script = failed job. -> [#fonts-by-script](references/gotchas.md#fonts-by-script)
- `--fit crop` 16:9→9:16 drops 70% of width. -> [#reframing-…](references/gotchas.md#reframing-fps-and-duration)
- TikTok/Reels UI covers the bottom and right. -> [#platform-safe-zones](references/gotchas.md#platform-safe-zones)
- `--highlights` ranks by loudness, not meaning. -> [#highlights](references/gotchas.md#highlights)
- CPU re-encodes use x264 `medium`. -> [#chaining-and-speed](references/gotchas.md#chaining-and-speed)


## Map

| Section | Load |
|---|---|
| Quick start | [references/01-quick-start.md](references/01-quick-start.md) |
| Workflow (in this order) | [references/02-workflow-in-this-order.md](references/02-workflow-in-this-order.md) |
| What this skill does and does not decide | [references/04-what-this-skill-does-and-does-not-decide.md](references/04-what-this-skill-does-and-does-not-decide.md) |
| Report format | [references/05-report-format.md](references/05-report-format.md) |
| Request → script | [references/06-request-script.md](references/06-request-script.md) |
| References | [references/08-references.md](references/08-references.md) |
