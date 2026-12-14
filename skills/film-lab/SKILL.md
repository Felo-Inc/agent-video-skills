---
name: film-lab
description: >-
  Emulate photochemical film instead of dropping a filter on top: negative stock, print stock and
  format, with tone curves, layer crosstalk, halation, bloom and grain that scale with the gauge, then
  export the colour-only part as a .cube LUT. Use when asked for a film look, 16mm or 35mm texture,
  "make this feel like cinema", a consistent look across a project, or a LUT the user can reuse in
  Resolve, Premiere, Final Cut, CapCut or ffmpeg. Local only: ffmpeg, numpy, OpenCV, Pillow.
---

# Film lab

A film look is a **transform you can author**, not a property of a camera. It is built from three
stages in order — negative, print, format texture — and the print is where most of the "cinema" comes
from. A 2383 LUT alone is not film: order, exposure into the negative, and texture carry the rest.

## The five things that make it read as film

1. **A negative curve first** — the image is exposed onto a stock with a toe and a shoulder, so
   highlights roll instead of clipping and shadows compress gradually.
2. **Layer crosstalk** — the three emulsion layers contaminate each other slightly, which is why film
   colour never looks mathematically clean.
3. **A print curve second** — dense blacks, rolled whites, and a dye tint. This is the stage people skip.
4. **Halation** — light scatters back off the base, so bright edges glow red-orange. Radius scales with
   the gauge: an 8mm frame glows far more relative to its size than a 65mm frame.
5. **Grain in density, not in RGB** — strongest in the mids, weakest at both ends, slightly chromatic.
   Heavy chroma grain reads as video noise, so keep the colour component moderate.

## Stock pairing to talk in

| Intent | Negative | Print |
|---|---|---|
| Modern cinema daylight, soft highlights | 250D (50D for cleaner) | 2383 classic, 2393 cleaner |
| Night, practicals, mood | 500T, or 800T for red halos | 2383 |
| Muted, desaturated, Japanese cinema | Eterna-class 500 | 3513 |
| Warm skin, wedding, lifestyle | Portra-class 400 | photo print or scan |
| Vivid architecture, landscape, property | Ektar-class 100 | 2393 or scan |
| Nostalgic snapshot | Gold-class 200 | photo print |
| Airy pastel | 400H-class | scan |
| Black and white | HP5 (classic), Tri-X (gritty) | 2383 for deep blacks, scan for flat |

Gauges: 8mm, 16mm, 35mm, 65mm, 120, 4x5 — grain size and halation radius scale with it.

These are **parametric approximations of published stock behaviour, not measured profiles.** Say that
out loud. Never claim a result is "identical to real Kodak".

## Workflow

1. **Identify the input encoding.** Phone photo or video is sRGB / Rec.709; Sony S-Log3, ARRI LogC3 and
   Panasonic V-Log carry far more scene range and emulate much better. Feeding a log file as if it were
   Rec.709 is the most common way this looks wrong.
2. **Render a contact sheet before committing.** Three to five negatives × two or three prints, one
   frame each, laid out in a grid. Show it, look at it, pick with the user. Choosing from a verbal
   description wastes a render.
3. **Tune in film terms.** Exposure *into the negative* in stops; push for more contrast and grain;
   printer lights in red, green, blue in steps of about 1/40 log (more red reads warmer); halation and
   bloom strength; grain amount and colour; a final strength blend against the original.
4. **Deliver the picture and the LUT.** The `.cube` carries colour only — no texture — so the look
   survives in the user's own tools. Halation, grain and gate weave stay in the render.
5. **Check with the scopes.** Run a grade review on the result: film blacks are meant to be lifted, but
   clipped highlights and green shadows are still errors.

## A starting chain in ffmpeg

Textures are the part ffmpeg does well; treat this as a first pass and read one still before a full
render.

```bash
ffmpeg -i in.mp4 -vf "\
curves=all='0/0.04 0.25/0.23 0.5/0.5 0.75/0.77 1/0.96',\
colorbalance=rs=0.03:gs=0.01:bs=-0.02:rm=0.01:bm=-0.01,\
split=2[base][hl];[hl]lumakey=threshold=200:softness=40,boxblur=18:2,format=yuv444p[glow];\
[base][glow]blend=all_mode=screen:all_opacity=0.30,format=yuv444p,\
noise=alls=7:allf=t+u" \
  -c:v libx264 -crf 18 -pix_fmt yuv420p out.mp4
```

- The `curves` pair is the negative toe/shoulder; move the 0.25 and 0.75 points, not the ends, to change
  the roll-off.
- `colorbalance` gives the print dye tint — small values only; 0.03 is already visible.
- The split branch is halation: bright areas blurred and screened back. If the mids wash out, lower
  `all_opacity` to 0.2 before touching anything else.
- `noise` with `allf=t+u` is temporal and uniform; scale `alls` with the gauge (8mm ≈ 12, 35mm ≈ 6).

## LUT export

The colour-only stage can be exported for reuse:

```
LUT_3D_SIZE 33
DOMAIN_MIN 0 0 0
DOMAIN_MAX 1 1 1
<33^3 lines of R G B, blue fastest>
```

Sample the same curve and tint math over a 33³ grid and write the rows in that order — Resolve,
Premiere, Final Cut, CapCut and ffmpeg's `lut3d` all read it. State plainly that the LUT carries tone
and colour, and that grain, halation and weave do not transfer.

## Rules

- Never call it "a filter". If the words negative and print are not in the explanation, it is not this skill.
- Never promise an exact stock match. The honest claim is "reads as 250D with a 2383 print".
- Never bake grain into a LUT, and never deliver a LUT as a substitute for the textured render.
- Always show a contact sheet before a batch render — the cost of guessing is a whole re-render.
- Nothing leaves the machine and nothing is uploaded.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `film-lab` from qiyascc/ai-skills.
Upstream's `scripts/filmlab.py`, its stock parameters and 65³ video tables are external and not
bundled; the chain above is a simplified textbook version of the same order of operations.

- Source: https://github.com/qiyascc/ai-skills (path `skills/film-lab`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
