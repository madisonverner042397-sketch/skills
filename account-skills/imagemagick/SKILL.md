---
name: "imagemagick"
description: "Process images with ImageMagick: resize, crop, convert formats, compress, watermark or annotate, composite, thumbnails, montages, side-by-side strips, collages and batch jobs on PNG/JPG/GIF/WebP. Use for any image file edit."
---

# ImageMagick

Process static images with ImageMagick. Adds safety rules and decision logic on top of general ImageMagick knowledge.

Triggers include: merge/combine images side by side, image strip or grid, collage, montage, resize, crop, convert PNG to JPG, compress image, watermark, thumbnail, rotate, overlay, annotate, adjust brightness, batch convert.

## Version check
ImageMagick 7 uses `magick`; version 6 uses `convert`, `identify`, `montage`, `composite` directly. Check once:
```bash
command -v magick >/dev/null && echo v7 || echo v6
```
On v6, drop the `magick` prefix (`convert in.png out.jpg`, `identify in.png`, `montage ...`).

## Safety Policy
- Never overwrite an input file; write to a new path unless the user asks for in-place edits. Uploaded files are originals, so work on copies.
- Quote all paths. Only pass local files, not user-supplied URLs.
- Never delete inputs unless asked. Clean up temp files.
- For large batches, add `-limit memory 256MiB -limit disk 512MiB`.
- If a command fails with a `not authorized` / policy error (commonly PDF, PS, EPS), don't try to bypass the policy. Tell the user, and for PDFs use a PDF tool instead.
- Verify every output:
  ```bash
  magick identify -format "%f  %wx%h  %m  %b\n" "$OUTPUT"
  ```

## Inspect First
```bash
magick identify "$INPUT"
magick identify -format "%m %wx%h %[colorspace] %b\n" "$INPUT"
magick identify -verbose "$INPUT" | head -30
```

## Syntax rule
Input first, operations in the middle, output last: `magick "$INPUT" [ops] "$OUTPUT"`.

## Core Recipes

### Merge into a strip (side by side)
"Merge images", "combine side by side", "one long image" mean arranging in a row, not blending.
```bash
magick montage img1.jpg img2.jpg img3.jpg -resize x1200 -geometry +20+0 -tile x1 -background none "$OUTPUT.png"
```
`-tile x1` = one row; `-tile 1x` = one column. Use `-background white` for JPG output. Without spacing, `magick img1.jpg img2.jpg +append out.png` (horizontal) or `-append` (vertical) is simpler.

### Grid / collage
```bash
magick montage *.jpg -resize 600x600^ -gravity center -extent 600x600 -tile 3x -geometry +10+10 -background white "$OUTPUT.jpg"
```

### Resize
```bash
magick "$INPUT" -resize 800x600 "$OUTPUT"     # fit inside, keep aspect
magick "$INPUT" -resize 800x "$OUTPUT"        # width 800
magick "$INPUT" -resize x600 "$OUTPUT"        # height 600
magick "$INPUT" -resize '800x600!' "$OUTPUT"  # exact (distorts)
magick "$INPUT" -resize '800x600>' "$OUTPUT"  # shrink only
```

### Crop
```bash
magick "$INPUT" -crop 400x300+0+0 +repage "$OUTPUT"
magick "$INPUT" -gravity center -crop 1:1 +repage "$OUTPUT"   # square center crop (IM 7)
magick "$INPUT" -trim +repage "$OUTPUT"                        # remove borders
```
Always `+repage` after `-crop`.

### Convert and compress
```bash
magick "$INPUT" -quality 85 "$OUTPUT.jpg"
magick "$INPUT" -quality 80 "$OUTPUT.webp"
magick "$INPUT" -define webp:lossless=true "$OUTPUT.webp"
magick "$INPUT" -strip -quality 82 -sampling-factor 4:2:0 "$OUTPUT.jpg"   # smaller web JPG
```
JPG has no transparency: flatten first with `-background white -flatten`.

| Format | Quality | Notes |
|---|---|---|
| JPEG | 1–100 | 82–85 is a good balance |
| PNG | 0–9 compression | Lossless |
| WebP | 1–100 | Lossy by default |

### Text and watermarks
```bash
magick "$INPUT" -gravity south -pointsize 36 -fill white -annotate +0+20 "Caption" "$OUTPUT"
magick "$INPUT" -gravity center -pointsize 72 -fill "rgba(255,255,255,0.3)" -annotate +0+0 "DRAFT" "$OUTPUT"
```
For user-supplied text, write it to a file with `printf '%s'` and use `-annotate +0+20 "@$file"` to avoid shell and escape problems.

### Composite / overlay
```bash
magick "$INPUT" "$LOGO" -gravity northeast -geometry +10+10 -composite "$OUTPUT"
magick "$INPUT" \( "$OVERLAY" -alpha set -channel A -evaluate set 50% \) -gravity center -composite "$OUTPUT"
```

### Thumbnails
```bash
magick "$INPUT" -thumbnail 200x200 "$OUTPUT"
magick "$INPUT" -thumbnail 200x200^ -gravity center -extent 200x200 "$OUTPUT"   # exact square
```

### Adjustments
```bash
magick "$INPUT" -auto-orient "$OUTPUT"                        # fix phone rotation from EXIF
magick "$INPUT" -rotate 90 "$OUTPUT"
magick "$INPUT" -brightness-contrast 10x15 "$OUTPUT"
magick "$INPUT" -colorspace Gray "$OUTPUT"
magick "$INPUT" -strip "$OUTPUT"                              # remove metadata (incl. GPS)
```

### Batch
```bash
mkdir -p out
magick mogrify -path out -resize 1600x1600\> -quality 85 -format jpg *.png   # writes to out/, inputs untouched
```
Always use `-path` with `mogrify`; without it, mogrify overwrites the originals.

## Common Failures

| Error | Fix |
|---|---|
| `not authorized` / policy error | Coder disabled by policy (often PDF/PS). Tell the user; don't bypass. |
| Output 0 bytes | Check input exists and format is supported |
| Crop region wrong | Add `+repage` |
| Text shows boxes | Font missing; `magick -list font`, pass `-font <name>` |
| Colors off | Add `-colorspace sRGB` before output |
| Transparency turned black in JPG | `-background white -flatten` |
| Out of memory | Add resource limits |
| Photo sideways | `-auto-orient` |

If a command fails, read the error and adjust; don't rerun the same command.

## Checklist
1. Inspect the input.
2. New output path and format chosen.
3. Crop → `+repage`. JPG output → flatten transparency.
4. User text → `@file`.
5. Batch → `mogrify -path` and resource limits.
6. Verify with `identify`, then send the result.