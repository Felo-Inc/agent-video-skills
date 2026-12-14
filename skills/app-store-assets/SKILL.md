---
name: app-store-assets
description: >-
  Produce and validate App Store product page assets and metadata against Apple's own rules:
  screenshots, app preview videos, the app icon, iOS 27 creative assets, plus name, subtitle, keywords,
  description, promotional text and What's New. Checks exact pixel sizes, alpha channels, preview
  length, frame rate and bitrate, keyword byte limits and the review guidelines that cause rejections
  (2.3.x, 4.1, 5.2). Use when preparing a submission or update, when a screenshot or preview was
  rejected, when asked "what size does Apple want", "is my preview valid", or "fix my ASO copy".
  Local only: ffprobe, Pillow; no API, no account access.
---

# App Store assets

Three things have to be true at once: App Store Connect accepts the file, App Review approves it, and
the page converts. Most rejections come from a short list of mechanical mistakes, not from taste.

Ground every answer in the actual app. Invented features are themselves a rejection (2.3.1), and copy
written about an app you have not looked at is copy written badly.

## Specs that matter most

| Asset | Requirement |
|---|---|
| iPhone screenshots, 6.9" | 1320×2868 (also 1290×2796, 1260×2736) — best master size |
| iPhone screenshots, 6.1" | 1206×2622 or 1179×2556 — this is the size App Store Connect requires |
| iPad screenshots, 13" | 2064×2752 or 2048×2732, required if the app runs on iPad |
| Screenshot format | PNG or JPEG, RGB, **no alpha**, 1–10 per device size per language |
| App preview, modern iPhone | 886×1920 portrait or 1920×886 landscape, **15–30s**, **≤30 fps**, H.264 10–12 Mbps or ProRes 422 HQ, ≤500 MB, up to 3 per size per language |
| App preview, iPad 13"/11" | 1200×1600 / 1600×1200, same video rules |
| App icon | 1024×1024, square, unmasked, layered via Icon Composer |
| Product page header (iOS 27) | 21:9 3840×1646, image or 5–30s looping video |
| Search results asset (iOS 27) | 3:2 1920×1280 (up to 3840×2560), always muted |
| In-App Event media | 16:9 or 9:16, 15–30s video, 30/60 fps |
| Promoted In-App Purchase image | 1024×1024, flattened, no rounded corners, no text, not a screenshot |

Text limits, measured exactly:

| Field | Limit |
|---|---|
| App name | 2–30 characters |
| Subtitle | 30 characters |
| Promotional text | 170 characters, editable without a new review |
| Description / What's New | 4000 characters, plain text |
| Keywords | **100 UTF-8 bytes**, comma-separated, no space after commas |
| IAP display name / description | 30 / 45 characters |
| In-App Event name / short / long | 30 / 50 / 120 characters |

Pixel sizes are exact. A 1290×2796 screenshot is accepted; 1290×2795 is rejected. Keyword limits are
bytes, not characters — count them with `len(s.encode("utf-8"))`, never by eye.

## Non-negotiables

- **Truthful.** Screenshots show the app in use, not a splash or title screen (2.3.3). Previews use
  only screen captures of the app itself (2.3.4). Nothing promises a feature that does not exist (2.3.1).
- **Paid content disclosed.** If featured items need an IAP or subscription, say so in the description,
  the screenshots and the preview (2.3.2).
- **No prices, discounts, URLs or © in visual assets.** No prices or irrelevant terms in name, subtitle
  or keywords (2.3.7).
- **No other platforms.** No Android, Google Play, other marketplaces, their logos or devices (2.3.10).
- **No unearned Apple signals.** No "Editor's Choice", "App of the Day", no implied Apple endorsement
  and no unverifiable "#1" claims (5.2.4).
- **4+ for everything shown.** Icons, screenshots, previews and creative assets must suit a 4+ rating
  even when the app itself is 17+ (2.3.8).
- **Rights and privacy.** You must own or license every image, font, song, map tile and brand shown;
  use fictional account data, never a real person's (2.3.9).
- **No third-party trademarks** in name, icon or keywords (2.3.7, 4.1(c), 5.2.1).
- **Localize** every text overlay for each language you ship; missing localized media silently falls
  back to another language.
- **Preview poster frames cannot be edited after approval** — a change means resubmitting the preview.

## Validate, do not eyeball

```bash
# video: size, frame rate, codec, duration, bitrate sanity
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,avg_frame_rate,codec_name,bit_rate \
  -show_entries format=duration,size -of default=nw=1 preview.mp4
```

```python
from PIL import Image
import glob, json
for p in sorted(glob.glob("shots/*")):
    im = Image.open(p)
    alpha = im.mode in ("RGBA", "LA", "P") and ("transparency" in im.info or im.mode != "P")
    print(p, im.size, im.mode, "HAS ALPHA -> re-export RGB" if alpha else "flat")
meta = json.load(open("metadata.json", encoding="utf-8"))
print("keywords bytes:", len(meta["keywords"].encode("utf-8")), "/ 100")
```

Report in a fixed table, most severe first:

```
| Severity | Asset / field | Problem | Fix | Rule |
| BLOCKER | preview.mp4 | 60 fps | re-encode at 30 | Apple preview spec |
| BLOCKER | keywords | 112 bytes | drop "kebab" (already in name) | ASC limit |
| WARNING | 03.png | RGBA | flatten to RGB | ASC asset rule |
```

**BLOCKER** = Connect refuses the upload or a guideline is explicitly violated. **WARNING** = breaks an
Apple best practice, hurts conversion or risks a reviewer flag. **TIP** = optional. Label your own
heuristics as heuristics; never present a taste opinion as an Apple rule.

## Deliverables

- **Screenshot plan** — one row per shot: number, screen to capture, caption (≤6 words per language),
  what it proves, notes (IAP disclosure, dark mode). The first three carry the story because they are
  what appears in search results.
- **Preview storyboard** — beats with timestamps (0–3s hook through loop back), poster frame, overlay
  text, audio plan, and the export command.
- **Copy** — every field ready to paste, with its count beside it, per language, in the storefront's
  language (European Portuguese for `pt-PT`, not Brazilian).
- **Review of existing assets** — the severity table above, then the corrected text or the exact sizes
  to re-export.

Preview export that satisfies the spec:

```bash
ffmpeg -i raw_capture.mov -vf "scale=886:1920:flags=lanczos,fps=30" \
  -c:v libx264 -profile:v high -b:v 11M -maxrate 12M -bufsize 24M -pix_fmt yuv420p \
  -an -movflags +faststart preview.mp4
```

## Gotchas

- Simulator screenshots at the right device are already exact — do not resize them unless the target
  size differs, and never round a dimension.
- Previews use *accepted* resolutions like 886×1920, not the device's native screen size; a raw
  Simulator recording always needs a re-encode.
- Promotional text does not affect search ranking; name, subtitle and keywords do. Repeating a word
  across all three wastes bytes that are already indexed.
- Changing the app icon needs a new binary; screenshots and previews need a new version unless you go
  through Asset Library, custom product pages or product page optimization.
- iOS 27 creative assets are separate from screenshots and optional, but they still must relate to the
  app's functionality and obey the 4+, no-prices, no-other-platforms rules.
- Keep Apple trademarks in English (App Store, iPhone, Apple Watch) even in localized copy.

## Rules

- Never invent a feature, a metric or a screen that the app does not have.
- Never resize a screenshot to "close enough" — Apple compares exact pixels.
- Never quote a spec from memory when a current source is available; specs change between iOS releases,
  so say which release you checked.
- Never submit, upload or sign in on the user's behalf. This skill ends with files and a report.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** the `app-store-assets` skill from
SoldergG/app-store-assets-skill. Its `references/` spec tables and `scripts/check_assets.py` /
`check_metadata.py` validators are external and not bundled; the checks above are re-expressed with
ffprobe and Pillow so nothing else needs installing.

- Source: https://github.com/SoldergG/app-store-assets-skill
- License: MIT, SoldergG.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
