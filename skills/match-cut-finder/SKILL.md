---
name: match-cut-finder
description: >-
  Find frames across a folder of clips that share shape, colour, position, size or motion, and render
  the chosen pairs as match cuts — an invisible aligned cut, a whip, or a short aligned blend — so raw
  footage cuts like a commercial. Use when asked for match cuts, a seamless transition, "cut from this
  to that", "make these clips flow", or when building a montage where joints keep feeling arbitrary.
  Local only: ffmpeg, numpy, Pillow, OpenCV.
---

# Match cut finder

A match cut joins two different shots through something they share: a round door handle becomes a
steering wheel, a turning head continues as a turning car, a bright window becomes a sunrise. Finding
these by hand takes hours. Finding them by measurement takes seconds; **judging** them still needs
eyes.

## Score the pairs

Sample every 0.2s from every clip and describe each frame, then compare all pairs on a weighted 0–1
score:

| Weight | Signal | How it is measured |
|---|---|---|
| high | **Motion continuity** | optical-flow direction and magnitude — continuing a movement is the strongest match of all |
| high | **Shape** | Hu moments of the main silhouette, after ignoring floor and sky that touch the frame edge |
| medium | **Position** | centroid of the subject, in normalized frame coordinates |
| medium | **Size** | silhouette area as a share of the frame |
| medium | **Colour** | HSV histogram distance, weighted toward what occupies the frame |
| low | **Brightness** | mean luma, so a dark shot does not pair with a bright one by accident |

```python
import cv2, numpy as np
def describe(path):
    img = cv2.imread(path); hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    _, mask = cv2.threshold(gray, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)
    mask[:40, :] = 0; mask[-40:, :] = 0          # ignore sky and floor bands
    hu = cv2.HuMoments(cv2.moments(mask)).flatten()
    ys, xs = np.nonzero(mask)
    return dict(shape=-np.sign(hu[0]) * np.log10(np.abs(hu) + 1e-30),
                pos=(xs.mean() / img.shape[1], ys.mean() / img.shape[0]) if len(xs) else (0.5, 0.5),
                area=mask.mean() / 255, hist=cv2.calcHist([hsv], [0, 1], None, [24, 24], [0, 180, 0, 256]))
```

Report the top pairs with the reason that carried them — `strongest: motion` — and a contact sheet of
the two frames side by side. A pair that matches only on flat colour is not a match cut.

## Search scope

- **tailhead** — pair only the last 1.5s of one clip with the first 1.5s of another. Use when the shot
  order is already fixed and you need the best joint at a known boundary.
- **any** — search all frames against all frames. Use when building a montage from a folder and the
  order is still open.

## Pick the style

| Style | Looks like | Best when |
|---|---|---|
| **cut** | invisible join: B is shifted so its subject lands where A's was, then eases to centre over ~0.5s | the shapes match and both shots are fairly static |
| **whip** | 4-frame directional slide with motion blur | both shots move the same direction |
| **morph** | 6-frame aligned blend | colour or light matches, such as a window into a sunrise |

```bash
# morph / blend across the join (offsets in seconds on the finished timeline)
ffmpeg -i A.mp4 -i B.mp4 -filter_complex "\
[0:v]trim=end=3.0,setpts=PTS-STARTPTS[a];[1:v]trim=start=0.4,setpts=PTS-STARTPTS[b];\
[a][b]xfade=transition=fade:duration=0.2:offset=2.4[v]" -map "[v]" -an match.mp4

# whip: same graph, different transition, plus a short directional blur
ffmpeg -i A.mp4 -i B.mp4 -filter_complex "\
[0:v]trim=end=3.0,setpts=PTS-STARTPTS,boxblur=8:1[a];[1:v]trim=start=0.4,setpts=PTS-STARTPTS[b];\
[a][b]xfade=transition=slideleft:duration=0.13:offset=2.9[v]" -map "[v]" -an whip.mp4
```

For the aligned **cut**, the shift is a crop/offset per clip rather than a transition: compute the
centroid delta between the two chosen frames, pan B by that delta over the first 0.5s with `crop` plus
a moving `x`/`y` expression, and join hard.

## Workflow

1. Put the clips in one folder and state the search scope.
2. Run the measurement, then **open the contact sheet and reject pairs a viewer would not read as one
   continuous thing.** The score proposes; the eye decides.
3. Render only the chosen pairs. One to three match cuts per short video — they are signature moments,
   not every cut.
4. Check frame by frame around each join: no jump in exposure, no doubled subject, no visible warp at
   the blend.
5. Place the match cut on a strong beat and give it a sound; an unaccented match cut lands as a glitch.

## Rules

- Never ship a pair the user has not seen as two frames side by side.
- Never present a flat-colour or sky-only match as a match cut.
- Always name the signal that carried the pair, so the user can disagree with the reasoning and not just the result.
- Never put a match cut on every joint; the technique works because it is rare.
- Nothing is uploaded.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `match-cut-finder` from
qiyascc/ai-skills. Upstream's `scripts/matchcut.py` and its renderer are external and not bundled; the
scoring table and the ffmpeg transitions above are the parts worth keeping in one file.

- Source: https://github.com/qiyascc/ai-skills (path `skills/match-cut-finder`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
