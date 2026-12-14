---
name: product-photo-to-video
description: >-
  Turn one flat product photo or illustration into a 60fps 2.5D parallax loop: split it into 3-6 depth
  planes, keep the hero subject on its own plane, assign each plane a Z depth, and render a slow camera
  move that separates them without a single frame of AI morphing. Use when the user has one image and
  wants motion, a product hero loop, a store or listing video, or asks "can you animate this photo",
  "make this 3D", "2.5D parallax". Local only: ffmpeg, Pillow, OpenCV, optional rembg for cutouts.
---

# Product photo to video

One still image becomes a loop with depth. Nothing is generated and nothing morphs: the picture is
**separated into planes**, each plane is moved at a speed that matches its distance, and the camera
drifts. A viewer reads parallax as depth, which is why this looks more expensive than it costs.

The failure mode to avoid is obvious: 60 frames of a warped, melting image. Planes move rigidly.

## 1. Decide the layer count from the picture, not from habit

Let the artwork's real spatial planes decide. Never pad the count and never merge two elements that sit
at clearly different distances.

| Layers | Scene |
|---|---|
| 3 | clean minimal scene, portrait: background + hero subject + one framing element |
| 4 | far horizon + midground + hero + near framing prop |
| 5–6 | rich multi-plane landscape with independent living details (foliage, birds, motes, hanging props) |

- **L1 — opaque background plate.** Everything behind the subject, with the subject, props, watermarks
  and distracting reflections removed and inpainted.
- **L2…LN — transparent PNGs**, ordered far to near. Each keeps its original pixel position.

A framing element that has a notch carved around the hero must sit **behind** the hero in painter
order, otherwise the parallax move exposes the gap as a hole.

## 2. Cut the planes

Two honest routes, depending on hardware:

```bash
# local, free: background removal gives the hero plane, then hand-mask the rest
pip install rembg pillow
python -c "from rembg import remove; from PIL import Image; \
Image.open('src.png').save('hero.png'); \
remove(Image.open('src.png'), alpha_matting=True).save('hero_cut.png')"
```

- **Automatic**: `rembg` for the subject, plus coarse polygon masks in any editor for the mid and near
  props. 10 minutes of masking is normal for 4 planes.
- **Manual**: mask each plane in an image editor and export PNG with alpha. This is the route when the
  subject has hair, glass or motion-blurred edges.

Verify each plane: `L1` opaque and gap-free where the hero was; `L2…LN` genuine RGBA with real
transparency, not a white or green fill.

```python
from PIL import Image
for p in ["L1.png", "L2.png", "L3.png"]:
    im = Image.open(p)
    print(p, im.mode, im.size, "alpha_min", im.getchannel("A").getextrema()[0] if "A" in im.mode else None)
```

## 3. Assign Z and motion

Larger Z means farther, which means **slower** movement. Keep the ratio physical: a plane at twice the
distance moves half as much.

| Preset | amp_x | amp_y | base_zoom | feel |
|---|---|---|---|---|
| low | 24 | 8 | 1.10 | grounded portrait, restrained |
| medium (default) | 44 | 14 | 1.14 | balanced commercial depth |
| high | 68 | 22 | 1.22 | dramatic, needs more zoom headroom |

`base_zoom` exists to stop black edges entering frame. Raise it before raising amplitude.

The loop must be seamless: the camera path is a full sine cycle over the clip, so frame 0 and the last
frame are identical. 8 seconds at 60fps is a safe default.

## 4. Render with ffmpeg

Per-plane drift is a sine on the overlay offset; the background also gets a slow dolly via zoom.

```bash
ffmpeg -loop 1 -i L1.png -loop 1 -i L2.png -loop 1 -i L3.png -loop 1 -i L4.png \
 -filter_complex "\
[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,\
zoompan=z='1.14+0.02*sin(2*PI*on/480)':d=1:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1080x1920:fps=60[bg];\
[1:v]scale=1080:1920[b1];[2:v]scale=1080:1920[b2];[3:v]scale=1080:1920[b3];\
[bg][b1]overlay=x='(W-w)/2 - 40*sin(2*PI*t/8)':y='(H-h)/2 - 12*sin(2*PI*t/8)'[o1];\
[o1][b2]overlay=x='(W-w)/2 - 26*sin(2*PI*t/8)':y='(H-h)/2 - 8*sin(2*PI*t/8)'[o2];\
[o2][b3]overlay=x='(W-w)/2 - 14*sin(2*PI*t/8)':y='(H-h)/2 - 4*sin(2*PI*t/8)'[v]" \
 -map "[v]" -t 8 -r 60 -c:v libx264 -crf 16 -pix_fmt yuv420p -movflags +faststart out.mp4
```

- Amplitudes descend from near to far — 40 / 26 / 14 above is the depth ordering. Reverse them and the
  image reads inside-out, which viewers notice even when they cannot explain it.
- `sin(2*PI*t/8)` over `-t 8` guarantees the seam matches.
- Optional atmosphere: a colour-graded haze layer at 3% opacity between L1 and L2 is enough to separate
  planes; embers or motes only if the artwork already implies them.

## 5. Verify before delivering

1. **Composite check** — stack all planes at rest and compare to the source. Any halo, missing edge or
   shifted element is a mask failure, not a render failure.
2. **Keyframe check** — extract frames at 0s, 2s, 4s, 6s and look for black edges, exposed notches,
   plane chatter at the subject boundary.
3. **Seam check** — compare frame 0 to the last frame; a visible jump breaks the loop on every replay.

```bash
ffmpeg -i out.mp4 -vf "select='eq(n,0)+eq(n,120)+eq(n,240)+eq(n,359)',tile=4x1" -frames:v 1 qa.png
```

## Rules

- Never animate by morphing or interpolating the whole image; planes move rigidly or not at all.
- Never claim 3D. This is 2.5D, and saying so is part of the craft.
- Never pad the layer count to look thorough, and never separate a flat surface into fake planes.
- Never deliver without the seam check; a loop with a seam gets replayed zero times.
- Nothing is uploaded and no image leaves the machine.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `banana3-25d-parallax` from
maobao-ai/banana3-25d-parallax. Upstream drives layer extraction through a hosted image generator with
batched concurrency; this version keeps the depth-planning method and re-expresses the render in
ffmpeg so the pipeline works with local cutouts and no API spend.

- Source: https://github.com/maobao-ai/banana3-25d-parallax
- License: MIT, maobao-ai.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
