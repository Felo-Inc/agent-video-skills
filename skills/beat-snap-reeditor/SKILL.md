---
name: beat-snap-reeditor
description: >-
  Re-time an already-finished edit so every cut lands on the music grid — nearest eighth note by
  default, nearest 8-beat phrase start for the biggest visual changes — using speed changes of a few
  percent, small trims or one-frame holds, without reordering anything or touching the story. Use when
  an edit feels "almost" on the beat, when asked "can you snap this to the music", or before posting a
  montage, product reel or highlight cut. Local only: ffmpeg, numpy.
---

# Beat snap re-editor

Most edits are *almost* on the beat. Viewers feel the miss and cannot name it. This skill moves each
cut onto the grid and changes nothing else: same shot order, same story, same total length within a
frame or two.

## The planner's rules

- Every cut snaps to the **nearest eighth note**. The strongest visual changes — the top quarter by cut
  strength — prefer the nearest **8-beat phrase start** when it is within 0.6s.
- A segment reaches its new length by a speed change within **±8%** (invisible at normal viewing), else
  by trimming its tail, else by holding its last frame.
- No segment shorter than **0.25s**. Order never changes. The final cut lands on a beat.
- Shifts above 0.25s are a signal, not a fix: the edit was cut to a different tempo. Report that instead
  of forcing it.

## Measure the grid first

```bash
# cut times
ffmpeg -i edit.mp4 -vf "select='gt(scene,0.30)',showinfo" -f null - 2>&1 \
  | grep -o 'pts_time:[0-9.]*' | cut -d: -f2 > cuts.txt
```

Beat length is `60 / bpm`. Eighth is half that. If the user knows the BPM, take it — automatic
detection lands on half or double time often enough to matter. `librosa.beat.beat_track` locally gives
tempo and the first beat without any API. If the edit starts partway into the track, the offset into
the music matters as much as the BPM: get `--music-start` in seconds, then confirm the first kick by
ear.

## Plan, then look at the plan

For each cut, compute target = nearest grid point, shift = target − actual, and the method:

| Shift | Method |
|---|---|
| ≤ 0.25s and speed factor within ±8% | speed the segment slightly (`setpts` / `atempo`) |
| ≤ 0.25s, speed would exceed ±8% | trim the tail, or hold the last frame if the shot can take it |
| > 0.25s | do not snap; report a tempo mismatch |

Print a table: cut number, actual time, target time, grid type (eighth / phrase), shift, method. This
table is the deliverable the user approves — rendering first and asking later is wasted work.

Sanity checks before rendering: shifts over 0.25s mean a tempo mismatch; a hold on a talking shot looks
frozen (prefer a trim there); two adjacent segments both needing a big speed change will read as a
ramp.

## Render

Per segment, retime then concatenate; mux the music once at the end rather than per segment.

```bash
# speed a segment by factor s (1.04 = 4% faster), keep audio in sync
ffmpeg -ss 3.20 -to 6.05 -i edit.mp4 -filter:v "setpts=PTS/1.04" -filter:a "atempo=1.04" \
  -c:v libx264 -crf 18 -c:a aac seg_003.mp4

# a segment that is too short: hold its last frame for 0.08s
ffmpeg -ss 6.05 -to 8.40 -i edit.mp4 -vf "tpad=stop_mode=clone:stop_duration=0.08" \
  -af "apad=pad_dur=0.08" -c:v libx264 -crf 18 -c:a aac seg_004.mp4
```

```bash
# concat, then lay the music under the finished picture
printf "file 'seg_%03d.mp4'\n" 1 2 3 4 > list.txt
ffmpeg -f concat -safe 0 -i list.txt -i music.mp3 -ss 31.5 \
  -map 0:v -map 1:a -c:v copy -c:a aac -shortest out.mp4
```

Cut with `-ss` before `-i` for speed and after `-i` when frame accuracy matters more; for a music video
the picture is what has to be frame exact, so seek on the input and verify the first frame of each
segment.

## Verify

1. Open the frames around two or three cuts and confirm the music hit lands on the **first new frame**,
   not one frame late.
2. Run a retention-style check: off-beat cuts should now be zero, and total length should have moved by
   less than a frame or two per cut.
3. Listen across each join — no doubled syllable, no click. A speed change on a talking segment is
   usually audible as pitch drift even when the picture looks right.

## When not to snap

- **Dialogue cuts**: words must not be clipped or pitched. Snap only cuts that sit in silence or on
  B-roll; leave speech cuts where they are and say so.
- **Slow music under 80 BPM**: snap to beats, not eighths, and keep phrase snapping off — otherwise the
  picture starts hurrying the music.
- **Cuts that carry meaning**: a deliberate early cut on a reaction is a directing choice, not an error.

## Rules

- Never reorder segments, never drop a shot, never change the story to make the math work.
- Never apply a speed change above ±8% silently; if the plan needs more, say the edit was cut to another tempo.
- Never render before the plan table is approved.
- Nothing is uploaded; the run ends with a file and the plan table.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `beat-snap-reeditor` from
qiyascc/ai-skills. Upstream's `scripts/beatsnap.py` planner and renderer are external and not bundled;
the plan/render/verify loop above is expressible in ffmpeg and a short script.

- Source: https://github.com/qiyascc/ai-skills (path `skills/beat-snap-reeditor`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
