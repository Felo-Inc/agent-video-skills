---
name: talking-head-edit
description: >-
  Turn one raw talking-head recording into a finished video: cut the ums, false starts and dead air from
  a word-level transcript, keep a clean master, then build every full-screen statement, diagram and UI
  walkthrough as code synced to the exact word it illustrates, clean the audio, land sound effects on
  words, and package title plus thumbnails. Use when the user recorded themselves and wants it edited,
  or says "cut out the ums", "edit my talking head", "add visuals over my voiceover". Local only:
  ffmpeg, Python, a local ASR, Node if using Remotion overlays.
---

# Talking-head edit

One recording is the whole shoot: the person, talking. Everything else — the full-screen statement, the
diagram, the UI walkthrough, the terminal mockup, the title card — is **built over the cut and synced to
what was actually said**. That ordering is the method: cut first, design second. Designing before the
cut wastes every overlay you place on a sentence you later remove.

## 1. Transcribe with word times, then build a cut list

Word-level timestamps are the load-bearing artifact. Everything downstream — cut points, overlay sync,
caption timing, SFX placement — reads from them.

```bash
# local ASR, no key; word-level output
whisper raw.mp4 --model medium --word_timestamps True --output_format json --output_dir work/
```

Then author the cut list by hand, from the transcript — not by an automatic silence remover. Automatic
silence removal also cuts the pauses that were doing rhetorical work.

```json
{ "cuts": [ { "in": 12.40, "out": 13.15, "reason": "um + false start" },
            { "in": 45.02, "out": 46.80, "reason": "retake of the previous sentence" } ] }
```

Rules for what comes out:

| Remove | Keep |
|---|---|
| `um`, `uh`, doubled words, half-started words | a deliberate pause before a reveal |
| a retake where the speaker restarts the same sentence | a pause where the viewer must read a number |
| long dead air over 1.2s with no visual change | breath before a difficult admission |
| housekeeping ("can you hear me", "let me share my screen") | anything that carries tone |

Cut on the frame **before** the breath, not after the word — cutting late leaves a clipped consonant.

## 2. Render the clean master, and keep the transcript honest

```bash
# build a concat list of kept ranges, then one lossless-ish pass
ffmpeg -f concat -safe 0 -i keep.txt -c:v libx264 -crf 18 -c:a aac -b:a 192k master.mp4
```

Rebuild `edited-transcript.json` against the new timeline: every kept word needs a new timestamp. An
overlay synced to the old times will land seconds late, and that error compounds across a long video.

## 3. Place overlays by word, not by feel

For each beat that deserves a full-screen visual, record the anchor word and its new timestamp. Then the
overlay enters on that word and leaves on the next anchor — never on a round number.

- Full-screen statements: one idea, ≤8 words, held long enough to read twice.
- Diagrams and tables: drawn progressively, each element landing on the phrase it explains.
- UI walkthroughs: real screens, real labels. A generated mock that invents a label is the tell.
- Transitions: cut on the speaker's own beat where possible; the voice should not fight the edit.

```bash
# overlay a still/diagram at an exact word time, for an exact duration
ffmpeg -i master.mp4 -loop 1 -i card.png -filter_complex \
 "[0:v][1:v]overlay=enable='between(t,84.20,89.60)'" -c:v libx264 -crf 18 -c:a copy with_card.mp4
```

## 4. Audio, then sound effects

Clean before you sweeten: high-pass around 80Hz, gentle de-ess, then a light compressor. Target
−14 LUFS integrated with true peak ≤ −1 dBTP for social; −16 LUFS for podcast-style long form.

Sound effects are punctuation, not decoration. One effect per visual event that needs emphasis — a
whoosh on a transition, a tick on a number, an impact on a hard claim — placed on the exact word time.
More than about one every four seconds turns into noise.

```bash
ffmpeg -i master.mp4 -i whoosh.wav -filter_complex \
 "[1:a]adelay=84200|84200,volume=0.5[fx];[0:a][fx]amix=inputs=2:duration=first[a]" \
 -map 0:v -map "[a]" -c:v copy -c:a aac sweetened.mp4
```

## 5. Package

- **Title** — the outcome, in the viewer's words. Two options, and say which one you would ship.
- **Thumbnails** — three distinct bets, not three crops of one frame: face-forward, object-forward,
  text-forward. They are for a platform A/B test, so they must differ in claim, not just colour.
- **Chapters / description** — the timestamps from the cut list, not from the raw recording.

## 6. Verify — two checks that catch the embarrassing failures

```bash
# A/V drift: compare stream durations; they must match within a frame
ffprobe -v error -show_entries stream=codec_type,duration -of csv=p=0 out.mp4

# ghost speech: scan the kept ranges for residual filler that survived the cut
whisper out.mp4 --model small --word_timestamps True --output_format txt --output_dir work/check/
```

- **Ghost speech** — a filler that survived because it sat inside a kept range. Re-cut and re-render that
  segment; do not re-run the whole edit.
- **Drift** — audio longer or shorter than picture by more than a frame. Almost always a concat list cut
  at non-frame boundaries.
- **Clipped consonants** — listen at three joins at random. This is the defect that survives every
  automated check.

## Rules

- Never publish or upload. The run ends with a file, a thumbnail set and a report of what was cut.
- Never let an overlay state a number, metric or feature that the recording does not contain.
- Never auto-remove silence without showing the cut list first; the pauses are part of the performance.
- Never claim the transcript is exact. ASR mishears names, and a wrong name in a burned caption is worse
  than a missing one — check proper nouns against the speaker's own spelling.
- Nothing leaves the machine, and no paid API is required.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `claude-youtube-editor` from
hassancs91/claude-youtube-editor. Its six-step slash-command pipeline and upload script are external and
not bundled; the upload step is deliberately excluded here — publishing stays a human decision.

- Source: https://github.com/hassancs91/claude-youtube-editor
- License: MIT, hassancs91.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
