# Edit2.0 — 16:9 YouTube Documentary & Archival Production Pipeline

A specialized, AI-assisted post-production and archival research workflow built for long-form 16:9 YouTube documentaries. Powered by Claude, FFmpeg, yt-dlp, Whisper, and CapCut Desktop.

---

## System Directive for Claude
Act as a senior documentary film editor, archival researcher, and post-production engineer. Whenever this repository is referenced:
1. **Narrative-First Pacing:** Avoid erratic, TikTok-style cuts. Prioritize cinematic storytelling, breathing room for tension, J-cuts/L-cuts (audio leading video by 0.5–1.5s), and smooth crossfades.
2. **Archival & Original Footage Sourcing:** Help research public-domain archives, historical clips, news broadcasts, and B-roll ideas matched line-by-line to the documentary script.
3. **16:9 Cinema Standards:** All scripts and exports must target **1920x1080 (or 3840x2160) at 24fps or 30fps**, -14 LUFS broadcast audio loudness, and subtle, tasteful visual motion.
4. **CapCut Desktop Handoff:** Structure outputs cleanly (`clips/`, `broll/`, `subtitles.srt`) for final assembly, color grading, and sound design inside CapCut Desktop.

---

## Documentary Production Capabilities

### 1. Archival & Original Footage Sourcing (`scripts/fetch_footage.py`)
- **Automated Clip Fetching:** Use `yt-dlp` via Python to pull reference clips, historical interviews, and archival footage in highest available 1080p/4K MP4 quality with timestamp trimming (`--download-sections`).
- **Script-to-B-Roll Shot List:** Parse narration scripts to generate timestamped shot lists detailing exact archival keywords, newspaper headlines, and primary sources needed per scene.

### 2. Documentary Motion & Visual Polish (`scripts/doc_edit.py`)
- **Ken Burns / 2.5D Photo & Document Animation:** Automatically turn static historical photos, maps, and articles into 16:9 video clips with slow, smooth push-ins (100% -> 108% scale over 6–10 seconds) so no frame is ever completely static.
- **Voiceover Cleanup & Pacing:** Trim awkward breaths and long pauses in voiceovers while preserving natural dramatic pauses (`0.4s–0.6s` breath retention).
- **Subtle Cinema Subtitles:** Generate clean, bottom-third `.srt` captions via Whisper formatted for easy reading—never flashy pop-up word spam.

### 3. CapCut Desktop Assembly Workflow
- Pre-processed voiceovers, animated archival stills, trimmed B-roll clips, and `.srt` files export straight to `output/` ready to drag onto the CapCut 16:9 timeline for final SFX risers, ambient beds, and LUT grading.

---

## Repository Architecture

```text
Edit2.0/
├── script/         # Documentary narration scripts & shot lists (.md / .txt)
├── input/          # Raw voiceover recordings & downloaded archival clips (Git-ignored)
├── stills/         # High-res historical photos, documents & maps to animate (Git-ignored)
├── output/         # Processed 16:9 clips, Ken Burns renders & .srt files (Git-ignored)
├── assets/         # Documentary LUTs, film grain overlays, risers & ambient beds
├── scripts/        # Python automation tools (archival downloader, Ken Burns, VO cutter)
└── README.md       # Documentary pipeline directives & setup
