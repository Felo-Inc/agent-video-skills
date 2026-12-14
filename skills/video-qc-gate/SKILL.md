---
name: video-qc-gate
description: >-
  The last gate between a rendered master and the publish button. Measures what a machine can decide
  — exact frame size, audio and motion in the first second, frozen runs, dead air, black frames, the
  brand logo actually present on the end card, end-card colour against the brand palette — and builds
  one contact sheet with platform UI safe zones shaded for the checks that need eyes: font, product
  likeness, product consistency, caption placement. Use before publishing any finished vertical ad or
  social video, when asked "is this ready to ship", "check this video before I post", "why did my ad
  get rejected", or after any re-render. Needs ffmpeg and ffprobe on PATH. Reports PASS, FAIL or
  ERROR and never lets an ERROR be published blind.
---

# Video QC gate

A finished video has to look like the brand's video and play like a video, not like a pile of clips.
This skill is the gate: it measures, reports what to fix, and stops. It does not re-edit.

Run it on **every master** before it is pinned or uploaded. Re-run it after every repair — a fix that
is not re-measured is a guess.

## Preflight

```bash
ffmpeg -version && ffprobe -version   # both required
```

Missing either one is an **ERROR**, not a FAIL: report it and stop. Never publish on an unrun check.

## Inputs to settle first

| Input | Default | Why it matters |
|---|---|---|
| Master file | — | The file that will actually be uploaded, not the project |
| Expected size | `1080x1920` | Ads and shorts are 9:16 unless the brief says otherwise |
| End-card length | `3.0s` | A long static end card otherwise reads as a freeze |
| Speech expected | yes | Music-only and kinetic-text formats must declare it |
| Brand logo file | — | The **actual file composited**, never a generated logo |
| Brand palette | — | 2–4 hex values, compared against the end card only |

If the logo exists only as a favicon, or the video sets the brand name as text, say so and judge the
wordmark on the sheet instead of measuring a logo that is not there.

## Machine checks

Six ffprobe/ffmpeg passes, each judged against a fixed threshold. Report every result, passing or not.

| Check | Command (essentials) | Fails when |
|---|---|---|
| `ratio` | `ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=p=0` | not exactly the expected size |
| `hook` | `ffmpeg -i m.mp4 -t 1.0 -af silencedetect=noise=-30dB:d=0.2 -f null -` plus a freeze read of frame 1 | no sound in the first 1.0s, or the opening frame holds still > 1.5s |
| `pacing` | `ffmpeg -i m.mp4 -vf freezedetect=n=0.003:d=2.5 -an -f null -` | picture frozen > 2.5s before the end card |
| `dead_air` | `ffmpeg -i m.mp4 -af silencedetect=noise=-30dB:d=1.0 -f null -` | silence > 1.0s mid-video (skip when no speech) |
| `black_frames` | `ffmpeg -i m.mp4 -vf blackdetect=d=0.3:pix_th=0.10 -an -f null -` | a black stretch > 0.3s |
| `end_card` | last-frame extraction + palette distance | logo absent, or no brand colour among the card's main colours (warn only) |

Read the audio track players read: the one flagged default, else the most channels. A stretch holding
only sparse clicks or ticks counts as silence — nothing lasting 40ms, fewer than six a second. A
hi-hat bed is a rhythm and counts as sound.

**Motion** is judged on a 270px copy by ffmpeg's own detector, so thin low-contrast text on a light
background can look frozen. When a still run would fail `hook` or `pacing`, re-read at 540px and split
where pixels clearly moved: a new state holding 0.3s that never returns (text beats), or continuous
motion across 15% of the frame. Encoder refinement of a starved still moves edges, not averages — that
is still frozen. Judge 1px strokes on the sheet, not in the measurement.

**End of file:** when audio runs past the last picture frame, judge what players show — the last frame
held through the tail. Up to 0.5s of overrun is encoder padding; more is a warning; more than both the
freeze limit and the end-card length is a FAIL. Report `picture_duration` and `audio_overrun_s`.

### Silent-text profile

A silent, text-led format (kinetic typography) fails the default profile for the wrong reasons: no
audio track, dark beats between text beats read as black frames, a first beat held for reading reads
as a still opening. Declare the profile and change exactly three checks:

- `hook` — no audio needed; the first beat must arrive with motion, then may hold up to
  `max(1.5s, longest planned text beat)`.
- `dead_air` — not applicable with no track or an inaudible one (peak below -45 dB); an audible music
  bed still fails if it drops out or stops > 1.0s before the picture ends.
- `black_frames` — judge **blank** frames (black or one flat colour with no text): a blank beat between
  two text beats may last 1.0s, blank opening or ending keeps 0.3s, all blanks together stay under 25%.

`pacing` never changes: a frozen picture still fails. Set the freeze limit to the longest planned text
beat when one holds beyond 2.5s, never higher.

### Logo matching

Grayscale correlation with a fine size search, so a correct logo scores high at any scale: transparent
marks are matched in either polarity (a white version on a dark card counts), opaque logos as the whole
image. Pass from 0.85; between roughly 0.75 and 0.85 is a warning to inspect on the sheet; below that
is a FAIL. Another brand's wordmark scores near 0.6–0.7 and a same-font near-copy near 0.8. A
favicon-sized asset (long side under 256px or under 40,000 px²) fails `logo_asset` — do not upscale it.

## Eye checks — read the sheet every time

```bash
ffmpeg -i m.mp4 -vf "select='not(mod(n\,45))',scale=270:-1,tile=6x4:padding=4:margin=4" \
  -frames:v 1 review/sheet.png
```

Render samples across the body plus each shot midpoint and the end card, with the platform UI areas
shaded. Open the PNG and answer each line explicitly:

- **Safe zones** — at 1080×1920 keep the top 220px, bottom 400px and right 140px clear of captions,
  CTA, price, logo and product name. Nothing in the red.
- **Font** — on-screen text uses the brand font, not a fallback that fell back.
- **Product likeness** — every product shot matches the reference images: shape, label, colour. A
  stand-in or another product's catalogue image is a FAIL.
- **Product consistency** — the product looks the same in every scene.
- **Logo unaltered** — not stretched, recoloured, cropped or redrawn.
- **Text complete** — every text beat spelled as approved and readable at phone size.

Any eye check failing is a FAIL, equal to a machine check. Continuous formats with no cuts still need
early, middle and late coverage: at least six samples across a body of 1.5s or more.

## Verdict and fix loop

One line per finding: `PASS` / `FAIL` / `WARN`, the check name, the measured value, the threshold, and
the concrete fix. Then the overall verdict:

```
PASS   — every machine and eye check clear; publish is the user's call
FAIL   — failed[] lists the checks; each note names what to change
ERROR  — a check could not run (missing file, missing ffmpeg); never publish blind
```

Fix only the failing window — re-composite the end card, re-render one shot, re-time one line — then
re-run the gate. **Two repair rounds maximum.** Still failing after two: report the master as blocked
with its failed checks, in plain words, so nobody ships it by accident.

## Rules

- The gate measures and reports; it does not decide the cut, the grade or whether the story works.
- Never re-encode to fix a size failure silently — every clip should have been scaled and padded to the
  target before the concat. Say that instead.
- Never regenerate, retype or trace a logo to make the match pass, and never accept a favicon.
- Never publish, upload or post. The run ends with the verdict and the fix list.
- Skill that spends nothing, calls no API, writes only inside the working directory.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `review-finished-ad` from
gooseworks-ai/goose-skills. It reimplements the checks with plain ffmpeg/ffprobe measurements and
bundles none of the upstream Python scripts.

- Source: https://github.com/gooseworks-ai/goose-skills (path `skills/video/review-finished-ad`)
- License: MIT, gooseworks-ai contributors.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
