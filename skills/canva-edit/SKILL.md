---
name: canva-edit
description: "Edit videos and designs in the Canva desktop app on this PC by driving it with computer-use (screenshots, clicks, keys): trim and split clips, reorder scenes, add text, captions, music, transitions, resize, export. Use when the user says canva edit or wants a Canva project changed. NOT for code-based video (ffmpeg-skill, hyperframes)."
argument-hint: "[open|edit|captions|music|resize|export] [design name or file]"
---

# Canva Edit (desktop app, computer-use)

Drives the installed **Canva desktop app** (`com.canva.CanvaDesktop`, `%LOCALAPPDATA%\Programs\Canva\Canva.exe`) the way a person would. Slow and visual by nature: one action, one screenshot, check, repeat.

## Requires

- Computer-use tools (`mcp__computer-use__*`). Load them all in one ToolSearch call (`computer-use`, max_results 30). Without them, stop and say so; do not fall back to Canva's API or the browser.
- The user signed in to Canva in the app. Never sign in, sign out, or change account, plan, team or billing settings.

## Gates (ask in chat first, every time)

| Action | Why |
|---|---|
| Export / Download / Share / Publish / Present-and-record | Creates a file or makes content public |
| Delete a design, page or folder | Not always recoverable |
| Anything marked Pro, a paid element, or "Try Pro" | Costs money or adds a watermark |
| Uploading the user's files into Canva | Sends their media to Canva's servers |
| Magic/AI features that use credits | Spends a limited allowance |

## Work loop

1. `request_access` for **Canva** only. Screenshot. Confirm the right design is open (name in the tab).
2. State the plan in one line (what changes, which pages or clips).
3. For each step: act -> screenshot -> verify. Never chain more than 2 actions blind.
4. After edits: play the affected part (Space), screenshot the timeline, report what changed.
5. Canva autosaves; still press `Ctrl+S`, then confirm "All changes saved".
6. Stop when the request is met. Offer export; do it only on a yes.

## Verified shortcuts (Windows, Canva Help Center)

| Key | Action | Key | Action |
|---|---|---|---|
| `Space` | Play / pause video | `M` | Mute / unmute video |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo | `Ctrl+S` | Save |
| `Ctrl+D` | Duplicate | `Delete` | Delete selected |
| `T` | Add text | `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup |
| `Ctrl+Enter` | Add empty page | `Alt+1` | Show layers |
| `Ctrl+/` | Toggle side pane | `/` or `Ctrl+E` | Quick actions |

No official split shortcut exists. Split, trim and transitions go through the clip's right-click menu or the toolbar; read the menu from a screenshot before clicking.

## Recipes

| Task | Steps |
|---|---|
| Split a clip | Click the clip in the timeline -> move the playhead to the cut -> right-click -> **Split** -> screenshot both halves |
| Trim | Select clip -> drag its start or end handle; or toolbar scissors -> set range -> **Done** |
| Reorder scenes | Drag the scene thumbnail in the timeline; verify order by screenshot |
| Add title / caption | `T` -> type -> set font and size in the toolbar -> position; for auto captions use the **Captions** toolbar control and review every line |
| Music | Side pane **Audio** -> search -> confirm it is free (no crown icon) -> drag to timeline -> set volume |
| Transition | Hover between two scenes -> **+** -> **Add transition** -> pick -> set duration |
| Resize | **Resize** -> choose format; if it is Pro-only, stop and ask |
| Export | Only after a yes: **Share** -> **Download** -> MP4 / PNG / PDF -> quality -> note the saved path |

## Failure rules

- A dialog, sign-in page, upgrade prompt or cookie banner appears: stop, describe it, ask.
- Two failed attempts at one step: stop, screenshot, report what you saw.
- Never type passwords or payment details. Never click links inside designs or emails.
- The app is unresponsive: wait 5 s, screenshot once more, then ask before restarting it.

## Pairs with

`/ffmpeg-skill` (frame-accurate local cuts, loudness), `/ai-video-editor` (code-based edits), `/hyperframes` (HTML motion graphics), `/designer` (layout and type direction).
