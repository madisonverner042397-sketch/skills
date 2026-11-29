---
name: "video-knowledge-extractor"
description: "Use when the user shares a video link or file (YouTube, Vimeo, mp4) and wants everything useful pulled out: transcript, chapters, steps, commands, links, claims."
---

# Video Knowledge Extractor

Goal: a complete, timestamped, source-checked **video brief**. Never summarize a video from its title, thumbnail or description alone, and always say how much of the video you actually got.

## Step 1: Get the content (work down this ladder)

1. **Metadata.** WebFetch the URL for title, channel, publish date, description, chapters and linked resources. On YouTube this usually returns metadata only, not the transcript.
2. **Transcript through a browser.** Open the watch page in the available browser (preferred browser first, else the cloud browser). Expand the description, press "Show transcript", then snapshot the transcript panel. Capture timestamps. Scroll the panel until the end; long videos load in chunks.
3. **Command-line captions** (only if the shell has network access): `yt-dlp --skip-download --write-auto-subs --write-subs --sub-langs en --sub-format vtt -o "%(id)s" <url>`. Do not try this when network access is off.
4. **Mirror copy.** If the video is blocked ("Video unavailable", region or bot block) or has no captions, look for another copy: the project's GitHub README, project page, paper page or blog often embed the same video as an mp4 that plays in the browser. Search the title or check the links in the description.
5. **Frame capture in the browser.** For silent, animated or slide-style videos (often there is no transcript to get), play the video and take region screenshots of the player about every 5 seconds until the end. Read each frame for headings, diagrams, code and numbers, and note the timestamp shown in the player.
6. **Uploaded file.** `ffprobe` for length and streams. Transcribe the audio with whisper if it is installed. Pull frames at scene changes (`ffmpeg -i in.mp4 -vf "select='gt(scene,0.3)'" -vsync vfr frames/%04d.png`) and Read them for on-screen code, slides, UI and terminal output.
7. **Fallback.** Ask the user to paste the transcript or send screenshots. On the iPhone YouTube app: open the video, tap the description, scroll to "Transcript", tap "Show transcript".

Record the coverage level in the brief: `full transcript`, `auto-captions`, `frames only (silent video)`, `partial`, or `metadata only`. If you only had metadata, say so plainly and try the mirror-copy step before writing the brief.

## Step 2: Clean the transcript (working file only)

- Merge caption fragments into sentences. Keep a timestamp at each topic change, or about every 30 seconds.
- Fix auto-caption errors only when context makes the correction certain (product names, commands). Mark doubtful words `[?]`.
- Flag sponsor and self-promo segments and leave them out of the extraction.

## Step 3: Extract into the brief

Use this template:

```
# Video brief: <title>
Source: <channel>, <publish date>, <url>   Length: <mm:ss>   Coverage: <level>

## Gist (3-5 sentences, own words)
## Chapter map   (timestamp | topic)
## Procedures shown   (numbered steps, exactly as demonstrated, with timestamps)
## Tools, commands, code, prompts, config   (short verbatim snippets only where exact text matters)
## Key claims   (claim | timestamp | fact / opinion / promo | verified? )
## Numbers and results
## Gotchas and warnings the speaker gives
## Links and resources mentioned
## What the video does not cover / open questions
```

## Step 4: Verify

- For claims about tools, products, versions, prices or capabilities, check primary sources (official docs, repos, release notes) with WebSearch and WebFetch. Mark each claim `verified`, `contradicted (source)` or `unverified`.
- Compare the publish date with today and flag anything likely stale.

## Step 5: Deliver

- Save as `video-brief-<slug>.md` and offer it as a doc.
- The brief is your own paraphrase. Do not hand the user the transcript wholesale, and keep quotes under 15 words.
- If the user wants skills from it, continue with the `video-to-skills` skill. If they want to try what the video teaches, continue with `guided-skill-demo`.