---
name: video-recap
description: >-
  Cuts a recap or narrated explainer from long source footage: probe and contact-sheet the source, read a
  timestamped transcript, plan a 30–240s hook-first edit, measure voice-over before cutting, render one
  `timeline.json` to a loudness-normalised MP4, then run deterministic physical checks with review hints.
  Use for recap videos, 解说, commentary tracks, multi-part recaps, or "turn this long video into a
  narrated short". Local-first: ffmpeg/ffprobe plus a local Whisper model, no paid API.
---

# Video recap

The creative calls — what the story is, which pictures to keep, where the original sound breathes — are
yours. The mechanical steps are plain `ffmpeg` / `ffprobe` commands, and the only hand-off between the
two is one machine-readable file, `timeline.json`. Never hand-patch a render; change the plan or the
timeline and re-run one step.

This skill sits next to `video-to-shorts` (finds the moment), `talking-head-edit` (cleans a monologue)
and `video-understanding` (indexes a source). It owns the **assembly**: source footage + written
narration + measured timing → a finished recap.

## 1. The workspace contract

| File | Written by | Holds |
|---|---|---|
| `BRIEF.md` | you, after asking | brief, target aspect, duration, language, audio mode, network permission |
| `MEDIA_NOTES.md` | you, after watching | usable in/out ranges, on-screen facts, the best original-sound lines |
| `EDIT_PLAN.md` | you | story spine, hook, shot picks, where narration yields to original sound |
| `timeline.json` | you | clips, narration, music, SFX, overlays, subtitles, mix — the single source of truth |
| `check.json` | the check step | physical result: hard failures and `review_hints` with timestamps |
| `media/`, `out/` | commands | caches (probe, sheets, transcript, WAV, `preview.mp4`) and `final.mp4` |

## 2. Ask before planning — the aspect gate

Probe source orientation first. If the user has not named the target aspect, **do not plan or render
before they confirm it**. Recommend from the source and platform:

| Source shape | Target | Framing |
|---|---|---|
| 16:9 landscape | 9:16 for Shorts / Reels / TikTok | `cover` — fill and crop |
| 16:9 landscape | 16:9 for YouTube / site | `contain` or native |
| 9:16 vertical | 9:16 native | keep; 3:4 for feed if asked |
| any | any when nothing may be lost | `contain` with bars, stated up front |

Record the answer in `BRIEF.md` together with language, narration vs original-sound mode, target
duration and whether network services may be used. Re-confirm if the user later changes platform.

## 3. Probe and actually watch the source

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate,channels:format=duration \
  -of json src.mp4 > media/probe.json
# cut candidates
ffmpeg -i src.mp4 -vf "select='gt(scene,0.30)',showinfo" -an -f null - 2>&1 | grep -o 'pts_time:[0-9.]*' > media/cuts.txt
# silences
ffmpeg -i src.mp4 -af silencedetect=n=-35dB:d=0.5 -f null - 2>&1 | grep silence_ > media/silences.txt
# timestamped contact sheet — look at it, do not skip this
ffmpeg -i src.mp4 -vf "fps=1/5,scale=320:-1,drawtext=text='%{pts\:hms}':x=6:y=6:fontsize=14:fontcolor=white:box=1:boxcolor=black@0.6,tile=4x4" \
  -frames:v 1 media/sheet.jpg
```

Transcript from a local model:

```bash
ffmpeg -i src.mp4 -vn -ac 1 -ar 16000 media/audio.wav
whisper-cli -m ggml-large-v3-turbo-q5_0.bin -f media/audio.wav -oj -of media/transcript
# or: faster-whisper media/audio.wav --model large-v3 --word_timestamps True --output_json media/transcript.json
```

Read the sheet and the transcript, then write `MEDIA_NOTES.md`: usable ranges with in/out, facts
visible on screen, the original-sound lines worth keeping, and what to delete. Never plan from the
transcript alone — the strongest picture is rarely the strongest sentence.

## 4. Write the edit plan

Recap short, 30–240s:

| Segment | Length | Job |
|---|---|---|
| Hook | 0–3s | the single strongest image or claim; no logo, no title card |
| Context | 3–15s | who / what / why in one sentence |
| Evidence | body | 3–5 beats, each one change, each adding new information |
| Turn | before the close | the caveat, the odd number, the twist — why the viewer stays |
| Close | last 3–5s | one line, one frame; no "like and subscribe" filler |

Multi-episode long-form is the same shape repeated with a through-line and a running open loop.
Write `EDIT_PLAN.md` and stop for approval if the direction is not obvious. Keep original sound under
narration wherever it carries emotion; duck the bed instead of muting it.

## 5. `timeline.json` is the contract

```json
{
  "canvas": { "w": 1080, "h": 1920, "fps": 30, "fit": "cover" },
  "video": [
    { "id": "v1", "src": "media/src.mp4", "in": 12.4, "out": 15.9, "at": 0.0 }
  ],
  "narration": [
    { "id": "n1", "text": "……", "audio": "media/vo/n1.wav", "at": 0.2, "slot_s": 3.5, "actual_s": 3.6 }
  ],
  "music": { "src": "media/bgm.wav", "gain_db": -18 },
  "subtitles": { "src": "media/subs.srt" },
  "mix": { "target_lufs": -14, "true_peak_db": -1.5 }
}
```

Everything the render needs lives here. An edit is a diff to this file, not a new command.

## 6. Measure voice-over before cutting

Synthesise or record each line, then measure the real duration:

```bash
ffprobe -v error -show_entries format=duration -of csv=p=0 media/vo/n1.wav
```

`overflow_s = actual_s - slot_s`. If it is positive, **rewrite the line shorter first, or extend the
shot to fit the speech. Never speed the voice up** (`atempo`, `setpts`) to squeeze it into a slot — a
squeezed line is where a good cut starts sounding cheap. Estimate before synthesising: about 4
Chinese characters per second or 2.6 English words per second at a calm narration pace; replace the
estimate with the measured value as soon as audio exists. No local TTS engine? Record the lines, or
leave `narration` empty and ship subtitles only.

## 7. Render

Preview at 640px first to judge rhythm, then render the master:

```bash
ffmpeg -i out/final.mp4 -vf "scale=640:-2" -preset veryfast -an -c:v libx264 out/preview.mp4

# loudness pass 1 — read measured_* from the JSON it prints to stderr
ffmpeg -i rough.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json -f null -
# pass 2 — crop to canvas, lock CFR, apply loudness, faststart
ffmpeg -i rough.mp4 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30,setsar=1" \
  -af "loudnorm=I=-14:TP=-1.5:LRA=11:measured_I=…:measured_TP=…:measured_LRA=…:measured_thresh=…:offset=…" \
  -c:v libx264 -preset slow -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart out/final.mp4
```

- `contain` instead of `cover`: replace the crop with `pad=1080:1920:(ow-iw)/2:(oh-ih)/2:black`.
- Lock CFR (`fps=30`) before concatenating. Mixed frame rates and rotation metadata are the top cause
  of drift between picture and voice.
- Subtitles: `subtitles=media/subs.srt:force_style='FontSize=42,Outline=3,MarginV=180'`.
- Music under narration: `[bgm][vo]sidechaincompress=threshold=0.02:ratio=8:attack=5:release=250`; a
  static −18 dB gain is enough when narration is continuous.

## 8. Physical check — deterministic, not aesthetic

Run after every render and write `check.json` (`{ "fail": [...], "warn": [...] }`).

| Check | Command | Hard fail | Warn + `review_hint` |
|---|---|---|---|
| Decode integrity | `ffmpeg -v error -i out/final.mp4 -f null -` | any error output | — |
| Black | `blackdetect=d=0.3:pix_th=0.10` | black at head or tail | black inside the body — is it intended? |
| Freeze | `freezedetect=n=0.003:d=0.5` | frozen > 2.0s | 0.5–2.0s — still frame or dead hold? |
| Dead air | `silencedetect=n=-45dB:d=1.0` | inside a narrated segment | elsewhere — planned pause? |
| Clipped audio | `ebur128=peak=true` | true peak > −1.0 dBTP or sample peak 0 dBFS | loudness off target by > 1.5 LU |
| Track overlap | parse `timeline.json` | two events on one track overlap in time | — |
| Canvas | `ffprobe` | size, fps, SAR 1:1 or duration off the plan by > 1 frame | — |

Only 100% deterministic defects fail. Everything that could be intentional is a warn with the
timestamp and what to look at. Do not produce aesthetic scores. Then cut a contact sheet of the final
and re-view it: composition, subtitles inside safe area, faces not cropped at the chin.

## 9. Local-first, and what would touch the network

Core steps — probe, sheets, render, check — never send anything anywhere; they are ffmpeg and a local
script. Two optional steps can call out, and only on explicit instruction:

- **Transcription**: local Whisper by default. If the source already carries subtitles, extract them
  and use no model at all. A remote ASR endpoint is used only when the user configures one and asks
  for it.
- **Narration**: local TTS engine by default. A hosted engine is used only when the user chooses it
  and supplies their own key; quote the cost before spending.

## Rules

- Never plan or render before the aspect ratio and framing are confirmed in `BRIEF.md`.
- Never speed up narration to fit a shot — shorten the words or lengthen the picture.
- Never plan from the transcript alone; look at the sheet.
- Never hand-edit a render; change `timeline.json` or a source document and re-run one step.
- Never treat a warn as a pass; read the hint and look at the timestamp.
- Nothing is uploaded; paid or network calls happen only with explicit approval.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `video-recap` from
zenstory-ai/video-recap-skills. The upstream atomic CLI scripts are external and not bundled; the
commands above are the ffmpeg/ffprobe equivalents and are self-contained.

- Source: https://github.com/zenstory-ai/video-recap-skills (path `skills/video-recap`)
- License: MIT, PiteChen.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
