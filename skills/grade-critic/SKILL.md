---
name: grade-critic
description: >-
  Review a grade the way a colorist's scopes do, instead of by eye on a phone screen: black point and
  highlight clipping, crushed shadows, colour cast in neutral areas, saturation, skin-tone hue against
  the vectorscope skin line, and consistency across a set of shots. Returns concrete numbers to change,
  not adjectives. Use when a clip or a photo set looks "off", before delivering a batch, when shots from
  different cameras do not match, or when asked "is this grade right", "why do the skin tones look
  wrong", "do these shots match". Local only: ffmpeg, numpy, OpenCV, Pillow.
---

# Grade critic

Eyes adapt in about thirty seconds and phone screens lie about black. Scopes do not. Measure the
grade, show the measurement, and name the change in numbers.

## Measure

Sample frames rather than judging a single representative one — a grade that reads well at the
midpoint often clips at the ends.

```bash
# one frame per second, as PNGs
ffmpeg -i in.mp4 -vf "fps=1" work/f_%03d.png
```

```python
import cv2, numpy as np, glob
def stats(p):
    b, g, r = [c.astype(np.float32) / 255 for c in cv2.split(cv2.imread(p))]
    y = 0.2126 * r + 0.7152 * g + 0.0722 * b
    lab = cv2.cvtColor(cv2.imread(p), cv2.COLOR_BGR2LAB).astype(np.float32)
    L, A, B = lab[..., 0] * (100 / 255), lab[..., 1] - 128, lab[..., 2] - 128
    chroma = np.sqrt(A ** 2 + B ** 2)
    neutral = chroma < 12
    return dict(
        black=np.percentile(y, 1), white=np.percentile(y, 99),
        median=np.median(y), contrast=np.percentile(y, 95) - np.percentile(y, 5),
        clipped=float((y > 0.98).mean()), crushed=float((y < 0.02).mean()),
        cast_a=float(A[neutral].mean()) if neutral.any() else 0.0,
        cast_b=float(B[neutral].mean()) if neutral.any() else 0.0,
        sat=float(chroma.mean()),
    )
for p in sorted(glob.glob("work/f_*.png"))[:12]:
    print(p, stats(p))
```

`black`, `white`, `median`, `contrast` are normalized 0–1 luma. `cast_a` / `cast_b` are Lab a*/b* of
low-chroma pixels: a magnitude over ~4 is a visible cast in neutrals.

## Targets by look

Pick the look before judging — a lifted black is an error in a clean commercial grade and the point of
a film grade.

| Measure | natural | film | bright |
|---|---|---|---|
| Black point (p1) | 0.02–0.08 | 0.03–0.12 (lifted) | 0.02–0.10 |
| White point (p99) | 0.88–0.98 | 0.80–0.95 (rolled) | 0.90–0.99 |
| Median level | 0.38–0.52 | 0.36–0.50 | 0.45–0.60 |
| Contrast (p95−p5) | 0.45–0.80 | 0.40–0.75 | 0.40–0.75 |

Flag, in this order:

1. **Clipping** — more than 1% of pixels above 0.98, or more than 2% below 0.02. Name the direction and
   the frame.
2. **Cast** — neutral-pixel a*/b* distance over 4. Name the axis: `b* +6` is yellow, `a* +5` is magenta.
3. **Skin** — take pixels in the plausible skin band and compare their mean Cb/Cr against the
   vectorscope skin line, which sits near 123° from the +Cb axis. Flag beyond ±10°. Ignore the check
   when skin is not a plausible share of the frame — wood, brick and beige walls are not faces.
4. **Saturation** — mean chroma far outside the set's own median, or isolated extreme pixels that read
   as posterised colour.
5. **Highlight and shadow tint** — one channel dominating at the top or bottom of the range.
6. **Set consistency** — across all shots, rank exposure, contrast, saturation and white balance, and
   name the outliers first. On a multi-camera shoot this is usually the real finding.

## Report

Lead with the verdict, then set consistency, then one to three fixes per image in plain language with
numbers:

```
Verdict: two of nine shots are out of set. Fix those two, the rest are consistent.

Set consistency
- 03.jpg exposure +0.6 stop vs median, contrast 0.34 vs 0.52 -> lift shadows, drop the curve
- 07.jpg white balance b* +7 (yellow) -> remove yellow cast in neutrals

03.jpg
- black 0.11 -> lower black point to ~0.05 (lifted, reads washed out against the rest)
- clipped highlights 2.4% -> pull highlights ~1/3 stop

07.jpg
- skin hue 12 deg off the skin line toward green -> add +2 magenta in the mids only
```

Never write "a bit flat" or "needs more pop". Every line carries the measurement, the target and the
amount.

## Rules

- Never judge a grade from a phone screenshot or from a single frame.
- Never report a cast without saying which axis and how much.
- Never use one target set for every look; ask or infer the intent first, and say which set you judged against.
- Do not fix the image here. Report, then hand off: this skill measures, a grading pass changes pixels.
- Nothing leaves the machine.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `grade-critic` from qiyascc/ai-skills.
Upstream's `scripts/critic.py` and scope-image renderer are external and not bundled; the measurement
above is ~20 lines of OpenCV.

- Source: https://github.com/qiyascc/ai-skills (path `skills/grade-critic`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
