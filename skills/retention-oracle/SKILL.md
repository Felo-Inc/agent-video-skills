---
name: retention-oracle
description: >-
  Predict where viewers will swipe away, before the video is posted. Measures the signals that decide
  early drop-off in short-form video — a static first frame, a hook that arrives late, shot length,
  dead stretches with no motion and no cut, too many words on screen at once, text hidden under
  platform UI, silence at the start, loudness, cuts off the beat — and returns a score with
  timestamped fixes ordered by impact. Use when asked "will this hold attention", "why is retention
  bad", "check this Reel before I post", or after any re-cut. Local only: ffmpeg, numpy, OpenCV,
  optional tesseract for text detection.
---

# Retention oracle

The decision to stay happens in the first one to two seconds. Everything after that is a series of
small renewals. This skill measures the things that renew or break them, before the algorithm gets a
vote.

The output is a score plus **a short list of timestamped changes**, ordered by impact. A score with no
fix list is a failed run.

## What is measured, and the target

| Signal | Target | Why it decides drop-off |
|---|---|---|
| First-frame motion | present at frame 0 | a still first frame reads as a photo; people swipe past photos |
| Hook (first cut or first on-screen text) | under 1.0s | the stay/leave decision is already made by 1–2s |
| Shot length | 1.2–1.6s average, none over 2.5s without camera motion | long static shots are where the curve breaks |
| Dead stretches | none over 0.8s | no motion and no cut means nothing new to look at |
| Words on screen | ≤ 14 at once; reading time 0.3s per word + 0.5s | overload makes people leave rather than read |
| Text inside UI zones | none | text under the caption row or the action rail does not exist |
| Audio start | sound at frame 0; no gap over 0.6s | silence feels like a broken file on a phone |
| Loudness | about −13 LUFS, true peak ≤ −1 dBTP | too quiet loses to the next video even at the same content |
| Cuts on the beat | on a beat or an eighth | off-beat cuts read as sloppy without the viewer knowing why |
| Loop seam (if looping) | last frame close to the first | a visible seam kills the second view |

## Measure

```bash
# cuts (scene changes) with timestamps
ffmpeg -i v.mp4 -vf "select='gt(scene,0.30)',showinfo" -f null - 2>&1 \
  | grep -o 'pts_time:[0-9.]*' | cut -d: -f2 > cuts.txt

# silence windows
ffmpeg -i v.mp4 -af silencedetect=noise=-35dB:d=0.5 -f null - 2>&1 | grep silence_

# loudness, integrated and true peak
ffmpeg -i v.mp4 -af loudnorm=print_format=summary -f null - 2>&1 | grep -E 'Input Integrated|True Peak'

# frozen runs (motion check)
ffmpeg -i v.mp4 -vf freezedetect=n=0.003:d=0.8 -an -f null - 2>&1 | grep freeze_
```

Then per-second statistics from sampled frames — motion energy (mean absolute frame difference),
presence of text (tesseract or a text-region heuristic), and where bright text sits relative to the
safe zones:

```python
import cv2, numpy as np
cap = cv2.VideoCapture("v.mp4"); prev = None; rows = []
while True:
    ok, f = cap.read()
    if not ok: break
    g = cv2.cvtColor(cv2.resize(f, (270, 480)), cv2.COLOR_BGR2GRAY).astype(np.float32)
    rows.append(0.0 if prev is None else float(np.mean(np.abs(g - prev))))
    prev = g
a = np.array(rows)
print("first_frame_motion", a[0], "| dead_seconds", int((a < 1.0).sum() / 30))
```

If the beat grid is unknown, ask for the BPM; detection can land on half or double time. `librosa`
locally gives beat times without any API.

## Score and report

Weight by what the platform rewards: hook and first three seconds carry the most, then dead stretches,
then text load and UI collisions, then audio, then beat alignment. Print:

```
Score 72/100 — most likely leave at 0:02.4

Top fixes
1. 0:00.0 static first frame -> start on the pour, not the title card
2. 0:02.4 dead stretch 1.1s, no cut, no motion -> trim 0.8s or add a push-in
3. 0:06.0 19 words on screen at once -> split into two beats of 9 and 8

Quick wins
- loudness −17.2 LUFS -> normalize to −13 (one command)
- caption sits under the action rail at y=1680 -> lift to y≤1500
```

Bands: **85+** post it; **70–84** one or two fixes pay off; **under 70** re-edit the first three seconds
before anything else.

The score is a heuristic model of risk, not a platform metric. If the user has real retention graphs,
calibrate against them rather than defending the number.

## Confirm what the tool saw

Open the frames around the highest-risk second before reporting. OCR misses stylised or low-contrast
text: if the measurement says "no text" and the frames show text, trust the frames and report it as a
readability problem instead.

## Rules

- Never report a score without opening at least one flagged frame.
- Never quote a target as a platform rule. These are craft thresholds, and saying so is part of the job.
- Loudness and UI-zone fixes are cheap; say which fixes are one command and which need a re-cut.
- Do not re-edit the piece here. Recommend the fix, name the skill that does it, stop.
- Nothing here uploads anything.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `retention-oracle` from
qiyascc/ai-skills. Upstream's `scripts/retention.py` is an external tool and is not bundled; the
measurements above use plain ffmpeg plus a few lines of OpenCV.

- Source: https://github.com/qiyascc/ai-skills (path `skills/retention-oracle`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
