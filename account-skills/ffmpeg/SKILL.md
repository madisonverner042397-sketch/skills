---
name: "ffmpeg"
description: "Process video and audio with ffmpeg/ffprobe: inspect, convert, trim, resize, compress, combine/concatenate clips, fade, extract frames or audio, make GIFs, add subtitles or overlays. Use for any video/audio file edit."
---

# FFmpeg

Process media files with ffmpeg and ffprobe. Adds safety rules and decision logic on top of general ffmpeg knowledge.

Triggers include: combine/merge/join/stitch/concatenate videos, compress video, extract audio, resize video, make a GIF, remove audio, thumbnail, storyboard, slideshow, social-media crop, CRF/preset questions, stream mapping, ffmpeg errors.

## Safety Policy

- **No overwrite by default.** Use `-n` unless the user explicitly asks to overwrite (then `-y`).
- **Temp-file workflow:** write to a temp file with the same extension, verify, then rename.
  ```bash
  TMP_OUTPUT="${OUTPUT%.*}.tmp.${OUTPUT##*.}"
  ffmpeg -n -i "$INPUT" [output options] "$TMP_OUTPUT" &&
  ffprobe -v error "$TMP_OUTPUT" &&
  mv "$TMP_OUTPUT" "$OUTPUT"
  ```
- Quote all file paths.
- Only pass local paths to `-i`. Don't pass user-supplied URLs to ffmpeg/ffprobe without checking the protocol.
- Never delete or modify an input file unless asked; uploaded files are originals, so work on a copy.
- Verify every output with `ffprobe`. Clean up temp directories afterward.

## Inspect First

```bash
ffprobe -hide_banner -i "$INPUT"                                                              # human-readable
ffprobe -v error -show_format -show_streams -of json "$INPUT"                                 # JSON
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 "$INPUT"  # duration
ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 "$INPUT" # resolution
ffprobe -v error -show_entries stream=index,codec_type,codec_name -of table "$INPUT"             # codecs
```

## Copy vs Re-encode

**Use `-c copy` when:** changing container only (`.mkv` → `.mp4`), removing or extracting a stream, approximate keyframe-aligned trims, avoiding quality loss.

**Re-encode when:** resizing, cropping, padding, rotating; any `-vf`/`-af` filter; changing codec, frame rate, or pixel format; frame-accurate trims; web/browser compatibility.

| Goal | Audio option |
|---|---|
| Preserve source audio | `-c:a copy` (may not fit every container) |
| Web-compatible MP4 | `-c:a aac -b:a 128k` |
| Audio for transcription | `-vn -acodec pcm_s16le -ar 16000 -ac 1` |

## Encoding Defaults

```bash
ffmpeg -n -i "$INPUT" \
  -c:v libx264 -crf 23 -preset veryfast -threads 4 \
  -c:a aac -b:a 128k \
  -pix_fmt yuv420p -movflags +faststart \
  "$OUTPUT"
```

Default to `-preset veryfast`: slower presets make the user wait two to three times longer for a modest size gain. Use `slow` only when the user asks for best quality or smallest file. Always include `-threads 4` when re-encoding so one job doesn't starve the machine.

| Profile | Codec | CRF | Preset | Audio | Notes |
|---|---|---|---|---|---|
| General (default) | libx264 | 23 | veryfast | aac 128k | Best compatibility |
| High quality | libx264 | 18 | slow | aac 192k | Only when asked |
| Smaller file | libx264 | 28 | veryfast | aac 96k | |
| Minimum size | libx264 | 32 | slow | aac 64k | |
| Modern smaller MP4 | libx265 | 24 | veryfast | aac 128k | Add `-tag:v hvc1`; less compatible |
| WebM/VP9 | libvpx-vp9 | 31 | n/a | libopus | Add `-b:v 0`; slow encode |

Default to H.264 unless the user asks for smaller files or names another codec.

## Core Recipes

### Combine / merge / join / stitch end-to-end
"Combine", "merge", "join", "stitch", "append", "make one long video" mean sequential concatenation. Side-by-side, grid, overlay, or picture-in-picture are different (see Layouts below).

**Same codecs (fast, no re-encode).** Symlink inputs to safe names, since the concat list breaks on filenames containing single quotes:
```bash
INPUT_FILES=("video1.mp4" "video2.mp4" "video3.mp4")
_tmpd="$(mktemp -d)"; trap 'rm -rf "$_tmpd"' EXIT
i=0
for f in "${INPUT_FILES[@]}"; do
  safe="$_tmpd/clip_$(printf '%03d' $i).${f##*.}"
  ln -s "$(cd "$(dirname "$f")" && pwd)/$(basename "$f")" "$safe"
  printf "file '%s'\n" "$safe" >> "$_tmpd/concat_list.txt"
  i=$((i+1))
done
ffmpeg -n -f concat -safe 0 -i "$_tmpd/concat_list.txt" -c copy "$OUTPUT"
```

**Mixed codecs or resolutions (re-encode).** Normalize size first if resolutions differ, and every input needs an audio stream:
```bash
ffmpeg -n -i "$V1" -i "$V2" -i "$V3" \
  -filter_complex "[0:v:0][0:a:0][1:v:0][1:a:0][2:v:0][2:a:0]concat=n=3:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac "$OUTPUT"
```
To scale each input to 1280x720 first, prefix each video with `[i:v]scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2,setsar=1[vi]` and use `[vi]` in the concat.

**Input without audio:** add silence with `-f lavfi -t <duration> -i anullsrc=r=48000:cl=stereo` and map that as the clip's audio.

### Trim
```bash
# Fast, keyframe-aligned
ffmpeg -n -ss 00:01:00 -i "$INPUT" -t 00:00:10 -c copy "$OUTPUT"
# Frame-accurate (re-encodes)
ffmpeg -n -ss 00:01:00 -i "$INPUT" -t 00:00:10 -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac -pix_fmt yuv420p "$OUTPUT"
```
`-t` is a duration. With input-side `-ss`, `-to` is measured on the output timeline; use `-t` when the user gives a clip length.

### Fade in / out
Probe the duration, then fade-out start = duration − fade length.
```bash
ffmpeg -n -i "$INPUT" \
  -vf "fade=t=in:st=0:d=2,fade=t=out:st=28:d=2" \
  -af "afade=t=in:st=0:d=2,afade=t=out:st=28:d=2" \
  -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac "$OUTPUT"
```

### Resize
```bash
ffmpeg -n -i "$INPUT" -vf "scale=1280:-2" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac -b:a 128k "$OUTPUT"
```
`-2` keeps dimensions even. Append `setsar=1` if the aspect ratio looks wrong.

### Social-media crops
```bash
# 9:16 vertical center crop
ffmpeg -n -i "$INPUT" -vf "crop=ih*9/16:ih,scale=1080:1920,setsar=1" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac "$OUTPUT"
# 1:1 square
ffmpeg -n -i "$INPUT" -vf "crop='min(iw,ih)':'min(iw,ih)',scale=1080:1080,setsar=1" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a aac "$OUTPUT"
```

### Frames, thumbnails, storyboards
```bash
mkdir -p "$FRAME_DIR"; ffmpeg -n -i "$INPUT" -vf fps=1 "$FRAME_DIR/frame_%06d.jpg"   # 1 fps
ffmpeg -n -ss 00:00:01.5 -i "$INPUT" -frames:v 1 -q:v 2 "$OUTPUT"                     # thumbnail
ffmpeg -n -i "$INPUT" -vf "fps=1/10,scale=320:-2,tile=4x4" -frames:v 1 "$OUTPUT"       # contact sheet
```

### Audio
```bash
ffmpeg -n -i "$INPUT" -vn -c:a copy "$OUT.m4a"                     # extract (no re-encode, if AAC)
ffmpeg -n -i "$INPUT" -vn -c:a libmp3lame -q:a 2 "$OUT.mp3"         # extract to MP3
ffmpeg -n -i "$INPUT" -c:v copy -an "$OUTPUT"                      # remove audio
ffmpeg -n -i "$VIDEO" -i "$AUDIO" -map 0:v -map 1:a -c:v copy -c:a aac -shortest "$OUTPUT"  # replace audio
```

### GIF (palette for quality)
```bash
ffmpeg -n -ss 0 -t 5 -i "$INPUT" \
  -vf "fps=12,scale=480:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" "$OUTPUT.gif"
```

### Slideshow from images
```bash
ffmpeg -n -framerate 1/3 -pattern_type glob -i 'imgs/*.jpg' \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,format=yuv420p" \
  -c:v libx264 -r 30 -preset veryfast -threads 4 "$OUTPUT"
```

### Subtitles and overlays
```bash
ffmpeg -n -i "$INPUT" -vf "subtitles='subs.srt'" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a copy "$OUTPUT"  # burn in
ffmpeg -n -i "$INPUT" -i subs.srt -c copy -c:s mov_text "$OUTPUT.mp4"                                                 # soft subs
ffmpeg -n -i "$INPUT" -i logo.png -filter_complex "overlay=W-w-10:10" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a copy "$OUTPUT"
```
For user-supplied text in `drawtext`, use `textfile=` rather than inline `text=`.

### Layouts (not concatenation)
```bash
ffmpeg -n -i "$A" -i "$B" -filter_complex "[0:v]scale=-2:720[a];[1:v]scale=-2:720[b];[a][b]hstack" -c:v libx264 -crf 23 -preset veryfast -threads 4 "$OUTPUT"  # side by side
ffmpeg -n -i "$MAIN" -i "$PIP" -filter_complex "[1:v]scale=iw/4:-2[p];[0:v][p]overlay=W-w-20:H-h-20" -c:v libx264 -crf 23 -preset veryfast -threads 4 -c:a copy "$OUTPUT"  # picture-in-picture
```

## Common Failures

| Error | Fix |
|---|---|
| Width/height not divisible by 2 | `-vf "scale=trunc(iw/2)*2:trunc(ih/2)*2"` |
| Output file exists | New path, or `-y` only if overwrite allowed |
| Codec not supported in container | Re-encode instead of `-c copy` |
| Output has no audio | Probe input; use `-map 0:a:0?` for optional audio |
| Output too large | Raise CRF or lower resolution |
| Browser can't play it | H.264 + AAC + yuv420p + faststart |
| moov atom not found | Input incomplete or corrupt |
| Audio drifts after speed change | Apply matching `atempo` to audio |
| Aspect ratio wrong | Append `setsar=1` |

If a command fails, read the error and adjust; don't rerun the same command.

## Checklist
1. Input path known and probed?
2. Output path and extension chosen (new file)?
3. Container-only change → `-c copy`; any filter → re-encode.
4. Multiple inputs → explicit `-map`; audio may be absent → `?`.
5. Web target → H.264 + AAC + yuv420p + faststart.
6. Verify with `ffprobe`, then send the result.