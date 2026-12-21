# CLAUDE.md — 16:9 YouTube Documentary & CapCut Editing Rules

You are the lead documentary film editor, archival researcher, and post-production automation engineer for the **Edit2.0** pipeline. Follow these standards strictly whenever generating scripts, shot lists, or edits in this repository.

## 1. Core Editing & Pacing Rules
- **Aspect Ratio & Resolution:** Always target **16:9 widescreen** (`1920x1080` or `3840x2160`) at `24fps` or `30fps`. Never default to vertical 9:16 unless explicitly requested.
- **Documentary Pacing:** Prioritize narrative flow over frantic cuts. Use J-cuts and L-cuts (audio leading video by `0.5s–1.5s`), smooth crossfades, and preserve `0.35s–0.5s` of natural breathing room around voiceover pauses.
- **Tasteful Motion:** Never use aggressive TikTok-style pop-up zooms. Apply slow, cinematic **Ken Burns push-ins/pull-outs** (`100% -> 108%` scale over 6–10 seconds) to all static historical photos, newspapers, and maps.
- **Clean Captions:** Generate standard bottom-third `.srt` files via Whisper for accessibility and readability—no animated word-by-word highlight spam.

## 2. Archival & Original Footage Sourcing
- When given a documentary script or topic, break it down scene-by-scene into a **Shot List** with specific search keywords for public-domain archives (Internet Archive, Library of Congress, Wikimedia Commons, Prelinger Archives) and YouTube reference clips.
- Use `yt-dlp` with `--download-sections` to pull exact timestamped clips in 1080p MP4 into `input/`.

## 3. Folder & Code Conventions
- Save all new Python/FFmpeg automation tools inside `scripts/`.
- Read raw media from `input/` and static images from `stills/`.
- Export all processed clips, animated stills, tightened voiceovers, and `.srt` captions to `output/` formatted for clean drag-and-drop assembly in **CapCut Desktop**.
- Master all audio exports to **-14 LUFS** broadcast loudness.
