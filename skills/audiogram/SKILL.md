---
name: audiogram
description: >-
  Turn podcast or voice audio into a social video that works on mute: cover art, a waveform that
  visibly reacts to the voice, word-by-word captions inside the platform safe area, title and handle,
  exported 9:16 for Reels, TikTok and Shorts, 1:1 for feed or 16:9 for YouTube and LinkedIn. Use when
  the user says "make a video from this podcast", "audiogram", "waveform video", "turn this episode
  into a Reel", "add captions to this audio", or asks for a quote clip from an interview or voiceover.
  Needs ffmpeg and ffprobe; captions need a local Whisper-class ASR or an existing transcript.
---

# Audiogram

Audio-only content loses the feed. An audiogram fixes exactly three things: a visual that proves there
is sound, captions that carry the words for viewers watching muted, and a branded frame — cover art,
title, handle, progress. Nothing else belongs in it.

## 1. Agree the shape before rendering

| Field | Options | Default |
|---|---|---|
| Format | 9:16 (Reels, TikTok, Shorts), 1:1 (feed), 16:9 (YouTube, LinkedIn) | 9:16 |
| Length | 15–60s per social clip; 60–90s ceiling for Reels | cut to a self-contained thought |
| Cover art | ≥ 1080px square, no text that will collide with captions | ask if missing |
| Theme | `night` (dark, glow), `paper` (light), `ocean` | `night` |
| Captions | word-by-word, line-level, or off | word-by-word |

The clip must open on a line that makes sense on its own. If the speaker needs the previous minute,
move the cut — do not add a title card to explain it.

## 2. Cut, then normalize

```bash
ffmpeg -ss 00:12:30 -to 00:13:15 -i episode.wav \
  -af "afade=t=in:d=0.3,afade=t=out:st=44.5:d=0.5,loudnorm=I=-14:TP=-1" \
  -ar 48000 clip.wav
```

Fade both ends to avoid clicks. One-pass `loudnorm` is fine for a short clip; use two passes for a
master. Never hand-flatten levels per word — the wave must still show the speaker's rhythm.

## 3. Captions

```bash
whisper clip.wav --model medium --output_format srt \
  --word_timestamps True --max_line_width 26 --max_line_count 2
```

- If a transcript already exists, prefer it and align its words to ASR timings — spelling stays the
  script's, timing comes from the audio.
- Proofread proper nouns. Lines break at sentence ends, pauses and speaker changes; ≤ 6 words and
  ≤ 30 characters per page.
- Highlight the current word in the speaker's colour, dim what is coming. When two people overlap, the
  most recently started line wins.
- `--captions off` is legitimate: the lanes then take the whole middle of the frame.

## 4. Still frame first, then render

Rendering blind wastes minutes; a single still takes seconds. Render one frame at a moment where the
waveform peaks and a caption is on screen, then **look at it** before encoding:

```bash
ffmpeg -ss 14 -i clip.wav -loop 1 -i cover.jpg \
  -filter_complex "[0:a]showwaves=s=1080x240:mode=cline:rate=30:colors=0xFFD400,format=rgba[w];\
[1:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=30:2,eq=brightness=-0.25[bg];\
[1:v]scale=720:720[art];[bg][art]overlay=(W-w)/2:360[a];[a][w]overlay=0:1290[v]" \
  -map "[v]" -frames:v 1 still.png
```

Check on the still: nothing important inside the shaded zones, caption legible at phone size, art not
cropped, wave width sane. Iterate here, never on a full render.

Then the full export:

```bash
ffmpeg -loop 1 -i cover.jpg -i clip.wav \
  -filter_complex "[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=30:2,eq=brightness=-0.25[bg];\
[0:v]scale=720:720[art];\
[1:a]showwaves=s=1080x240:mode=cline:rate=30:colors=0xFFD400,format=rgba[wave];\
[bg][art]overlay=(W-w)/2:360[a];\
[a][wave]overlay=0:1290[b];\
[b]subtitles=clip.srt:force_style='FontName=Inter,FontSize=54,PrimaryColour=&HFFFFFF,OutlineColour=&H80000000,BorderStyle=3,MarginV=470,Alignment=2'[v]" \
  -map "[v]" -map 1:a -shortest \
  -c:v libx264 -pix_fmt yuv420p -crf 18 -c:a aac -b:a 192k -ar 48000 \
  -movflags +faststart out.mp4
```

`showfreqs` or `showcqt` can replace `showwaves` for a spectrum look; `mode=cline` draws a filled
mirrored bar, `mode=p2p` a thinner line. Pick one and keep it for the series — the visual is the
format's signature.

## Safe area

Vertical keeps the top 220px, bottom 480px and right 140px clear at 1080×1920 (mirror the right inset
on the left so centred text stays centred). That is the union of Instagram Reels and TikTok overlays —
account row, caption and audio row, nav bar, like/comment/share rail; Shorts fits inside it. 1:1 and
16:9 keep a ~6% margin.

The bottom quarter of a vertical video is **deliberately plain background**: the platform's caption
and buttons live there. Relax the inset only for a website embed or a presentation, where no UI covers
the frame.

## 5. Deliver

Save to the user's Downloads (or the named path), then give the full path. H.264 + AAC 48 kHz with
`+faststart` uploads as-is to Instagram, TikTok, YouTube, LinkedIn and Telegram.

Report what you made: format, duration, caption source, and whether the still was visually checked.
Never upload, post or schedule on the user's behalf.

## Notes for a custom renderer

If you build the visual in code instead of ffmpeg filters:

- Drive bar height from the frame number, not a live analyser. A rendered clip paints frames out of
  order and faster than real time, so a real-time analyser desynchronises or freezes. Decode amplitude
  once, then compute each frame from it.
- One shared dB reference for all voices (98th percentile across the file), a −30 dB floor and a curve
  around 1.8, so a quieter speaker also looks quieter instead of being normalized flat.
- 55 ms of audio per bar with a short fade at the tail of each run reads as speech; 200 ms reads as a
  blob.
- A progress bar or a mini overview strip of the whole clip tells viewers where the next speaker comes
  in and lets them scrub.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `audiogram` from glebis/claude-skills.
Upstream's Python renderer, theme files and secret handling are external and not bundled; the workflow
here uses plain ffmpeg filters.

- Source: https://github.com/glebis/claude-skills (path `audiogram/`)
- License: MIT, glebis.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
