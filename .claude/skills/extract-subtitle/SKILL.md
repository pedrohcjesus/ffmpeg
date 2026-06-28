---
name: extract-subtitle
description: Use when the user asks to extract, rip, or save a subtitle stream from a video file using ffmpeg. Triggers on requests like "extract subtitles", "save subtitle track", or "get srt from video".
---

# Extract Subtitle Stream

## Overview

Probe a video for subtitle streams, let the user pick one if there are multiple, then extract it without re-encoding. Output is named `<basename>.<language>.<ext>` and saved alongside the source file.

## Source directory

`/Users/pedrojesus/Movies`

## Workflow

### 1. Ask for the video file

Use `AskUserQuestion` — list the `.mkv/.mp4/.avi/.mov/.m4v/.ts/.webm` files in `/Users/pedrojesus/Movies` as options.

### 2. List subtitle streams

```bash
ffprobe -v error -select_streams s \
  -show_entries stream=index:stream_tags=language,title \
  -of csv=p=0 "<file>"
```

Output columns: `index, language, title`

| Result | Action |
|--------|--------|
| No output | Inform user — no subtitle streams found. Stop. |
| One stream | Proceed automatically. |
| Multiple streams | Show the list and ask the user to pick one via `AskUserQuestion`. |

### 3. Detect codec → extension

```bash
ffprobe -v error -select_streams s \
  -show_entries stream=codec_name \
  -of csv=p=0 "<file>"
```

| Codec | Extension |
|-------|-----------|
| subrip | .srt |
| ass / ssa | .ass |
| dvd_subtitle | .sub |
| hdmv_pgs_subtitle | .sup |
| webvtt | .vtt |

### 4. Extract

`-map 0:s:<N>` uses the subtitle stream index **within subtitle streams** (0-based), not the absolute stream index.

```bash
ffmpeg -i "<file>" -map 0:s:<N> -c:s copy "<output>"
```

### 5. Output naming

```
<video_basename>.<language_tag><extension>
```

Examples:
- `movie.mkv` + eng SRT → `movie.eng.srt`
- `show.S01E01.mkv` + spa ASS → `show.S01E01.spa.ass`

Save in the same directory as the source file.

## Acceptance criteria

- Output file exists at the expected path.
- File content is the raw subtitle stream (codec copy, no re-encoding).
