# Goal
Extract a subtitle stream from a video file using ffmpeg.

# Inputs
- Ask the user for the video filename (files are in `/Users/pedrojesus/Movies`) using AskUserQuestion.

# Steps
1. List available subtitle streams:
   ```
   ffprobe -v error -select_streams s -show_entries stream=index:stream_tags=language,title -of csv=p=0 "<file>"
   ```
2. If no subtitle streams exist, inform the user and stop.
3. If multiple streams exist, show the list and ask the user to pick one.
4. Extract the chosen stream without re-encoding:
   ```
   ffmpeg -i "<file>" -map 0:s:<stream_index> -c:s copy "<output>"
   ```

# Outputs
- Saved in `/Users/pedrojesus/Movies` (same folder as the source).
- Named `<video_basename>.<language_tag>.<extension>`, where extension matches the stream format (`.srt`, `.ass`, etc.).
- Example: `movie.mkv` with English SRT stream → `movie.eng.srt`.

# Acceptance criteria
- Output file exists in `/Users/pedrojesus/Movies` with the correct name and extension.
- File content is the raw subtitle stream (no re-encoding).
