---
name: split-edit-builder
description: >-
  Turn hard dialogue cuts into J-cuts and L-cuts: the next scene's voice arrives early, or the last
  scene's voice lingers over a listener's face, with room tone filling every hole and a CMX3600 EDL
  written beside the render. Use on any dialogue scene, interview, talking-head or narrative cut where
  every line is currently hard-cut, or when asked "why does this conversation feel stiff", "make the
  dialogue flow". Needs the source clips with handles, not just a flattened export. Local only: ffmpeg,
  numpy.
---

# Split edit builder

Dede Allen broke the habit of cutting sound and picture at the same instant: she let the next scene's
sound arrive early, or the last scene's sound linger. Every dialogue scene since is cut this way. Hard
cuts on every line read like a slideshow, however good the performances are.

## The grammar

| Shape | What happens | Use when |
|---|---|---|
| **L-cut** | A is still talking, we cut to B listening; A's voice carries over B's face | the reaction matters more than the speaker's face |
| **J-cut** | B starts talking while we are still on A, then we cut to B; the voice pulls us in | moving a scene forward, or bridging two scenes |
| **Hard cut + 2–4 frame crossfade** | sound and picture change together | both people talk across the cut, or you want impact |
| **Room tone** | every hole an overlap leaves is filled with the room's own quiet | always — never digital silence |

Non-negotiables: never cut a word in half; never use media past a clip's real end; never show a mouth
moving with no sound; never let a shot lose all of its own sound and picture to the overlap.

## What you need

The source clips with **handles** (extra media beyond the cut points) and an edit list. A flattened
export cannot be split-edited — say that, and offer a different fix rather than faking it.

```json
{ "fps": 25,
  "events": [
    { "clip": "a.mp4", "in": 1.0, "out": 4.2 },
    { "clip": "b.mp4", "in": 0.5, "out": 3.8 }
  ] }
```

`in` and `out` are seconds inside each source clip. Trim every event inward by the handle at both ends
so the overlaps have media to borrow.

## Propose the overlaps

| Situation at the cut | Proposal | How it is built |
|---|---|---|
| A speaking at its out, B silent at its head | **L** | sound cut rolls later, until A's line ends, inside A's handle (cap around 25 frames) |
| B's line starts at its in, A quiet | **J** | picture cut rolls later — we stay on A up to ~20 frames while B's voice starts |
| Both speaking | hard | 3-frame crossfade |
| Neither speaking | hard | free choice; prelapping ambience is a taste call |

Cap each overlap so the outgoing shot keeps some of its own sound and the incoming shot keeps some of
its own picture. Print the plan as a table — event, type, overlap in frames, reason — and let the user
override any row before rendering.

## Render

The trick is that **picture and sound have different split points**. Build them as two concatenated
tracks, then combine:

```bash
ffmpeg -i a.mp4 -i b.mp4 -filter_complex "\
[0:v]trim=1.0:4.45,setpts=PTS-STARTPTS[vA];\
[1:v]trim=0.5:3.8,setpts=PTS-STARTPTS[vB];\
[vA][vB]concat=n=2:v=1:a=0[v];\
[0:a]atrim=1.0:4.2,asetpts=PTS-STARTPTS[aA];\
[1:a]atrim=0.28:3.8,asetpts=PTS-STARTPTS[aB];\
[aA][aB]concat=n=2:v=0:a=1[a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 18 -c:a aac out.mp4
```

`vA` runs 0.25s longer than `aA`, and `aB` starts 0.22s before `vB` — that pair of offsets **is** the
split edit. For a hard cut with a crossfade, use `acrossfade=d=0.12` between the two audio segments
instead of concat.

Fill from the room, not from silence: take 0.5–1.0s of ambience from a quiet moment in one of the
clips and lay it under the whole scene at low level. A hole with true silence in it is audible as a
dropout on headphones.

## EDL beside the render

Write the record of what you did, so the edit can be reopened in an NLE:

```
TITLE   SPLIT_EDIT
FCM: NON-DROP FRAME
001  A001  V  C  01:00:05:12 01:00:08:20 01:00:00:00 01:00:03:08
001  A002  A  C  01:00:01:00 01:00:05:00 01:00:03:08 01:00:07:08
```

Separate `V` and `A` events with different record in-points are the whole point — one event per track
per cut, source in/out, then record in/out. Verify the import once with the user's NLE version; do not
promise a menu path you have not seen.

## Check before delivering

1. Watch every join twice: picture once, then audio only.
2. No doubled word, no clipped first syllable, no click at the overlap, room tone continuous across the cut.
3. No mouth moving in silence, and no listener reaction cut so early that A's line lands on the back of
   their head.

## Rules

- Never split-edit without handles. If only a flattened file exists, say so and offer a different fix.
- Never overlap so far that a shot has no picture or no sound of its own.
- Never cut inside a word to make the overlap fit — change the overlap instead.
- Never present a J/L plan the user has not seen; the type of cut is a directing choice, not a technical one.
- Nothing is uploaded, nothing is published.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `split-edit-builder` from
qiyascc/ai-skills. Upstream's `scripts/splitedit.py` planner and EDL writer are external and not
bundled; the grammar, proposal table and ffmpeg structure above are the reusable part.

- Source: https://github.com/qiyascc/ai-skills (path `skills/split-edit-builder`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
