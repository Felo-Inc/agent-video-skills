---
name: app-preview-video
description: >-
  Make the store preview itself, not just check it: a 15-30s screen-capture-only preview built from the
  real app, with a hook in the first three seconds, the product in use by second five, and a loop seam
  that matches. Covers Apple's 886x1920 / <=30fps / 10-12 Mbps envelope, the Promo video route on Play,
  and a 1920x1080 website demo cut from the same scenes. Use when asked for an App Store preview, a
  Play promo, a product demo video from the app, or "make the store video". Validation lives in
  app-store-assets; this skill produces the file.
---

# App preview video

A store preview is not a trailer. Apple's rules make that structural: **only screen captures of the
app itself**, no hands, no actors, no device mockup footage, no voice claiming results. What is left is
pacing, hierarchy and the loop — and those decide whether anyone watches past second three.

## Envelope (check before you design anything)

| Field | Requirement |
|---|---|
| Resolution, modern iPhone | 886×1920 portrait, or 1920×886 landscape |
| Duration | 15–30s |
| Frame rate | ≤30fps |
| Codec / bitrate | H.264 10–12 Mbps (or ProRes 422 HQ), ≤500 MB |
| Count | up to 3 per device size per language |
| Content | screen captures of the app only (2.3.4) |
| Poster frame | fixed after approval — pick it deliberately, changing it means resubmitting |

Play takes a **YouTube link** for its promo video rather than a file, so the same cut usually goes to
both, with a 16:9 export for the web version.

## 1. Capture from the real app

- Simulator or device recording at native size, then re-encode **down** to 886×1920 — a raw capture
  never matches the accepted resolution.
- Clean the status bar: full signal, fixed time, 100% battery, no carrier name, no notification.
- Record at 60fps and conform to 30fps at the end; motion stays smooth and the file stays small.
- Capture every screen you plan to use twice — once with real data, once with fictional data. Real
  customer data is a guideline violation (2.3.9).

## 2. Write the beats before the timeline

| Beat | Time | What is on screen | Why |
|---|---|---|---|
| Hook | 0.0–2.5s | the single most recognisable moment of the app, already in motion | the stay/leave decision is made here |
| Core action | 2.5–9s | the one flow the app exists for, one action per shot | proves the product, not the marketing |
| Proof | 9–18s | the result state: a chart, a finished list, a before/after inside the app | the payoff has to be visible, not claimed |
| Second surface | 18–24s | one secondary screen worth knowing about | breadth without a feature tour |
| Loop close | 24–30s | return to the hook composition | previews loop; a matching seam buys a second view |

Three previews is the common setup: one for the core flow, one for a specific audience, one for a
recent feature. They must not be the same video with different colours.

## 3. Build the frames

Two viable routes, pick per project:

- **Screenshots + camera moves (ffmpeg).** Capture stills per state, animate slow push-ins and pans with
  `zoompan`, join with hard cuts on the beat. Cheapest and fully deterministic.
- **Code-built scenes (Remotion).** Real UI components, springs and springs-based transitions, typed
  text. Use when the demo needs moving UI that a simulator capture cannot produce cleanly.

```bash
# stills to a 886x1920 push-in, 30fps, then concat
ffmpeg -loop 1 -i shot1.png -vf "scale=886:1920:force_original_aspect_ratio=increase,crop=886:1920,\
zoompan=z='1+0.06*on/90':d=90:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=886x1920:fps=30" \
  -t 3 -c:v libx264 -crf 16 -pix_fmt yuv420p seg1.mp4
```

Text overlays: max five words, one idea, no prices, no "best/#1", no other platform names, nothing that
implies an Apple endorsement (2.3.7, 2.3.10, 5.2.4). Anything purchasable must be disclosed (2.3.2).

## 4. Export inside the envelope

```bash
ffmpeg -i master.mov -vf "scale=886:1920:flags=lanczos,fps=30" \
  -c:v libx264 -profile:v high -b:v 11M -maxrate 12M -bufsize 24M -pix_fmt yuv420p -an \
  -movflags +faststart preview.mp4
```

No audio track is allowed in an Apple preview, so drop it rather than muting it. Check the file:

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,codec_name,bit_rate \
  -show_entries format=duration,size -of default=nw=1 preview.mp4
```

## 5. Verify

1. Envelope: exact size, ≤30fps, 15–30s, ≤500MB, no audio stream.
2. Loop seam: compare the first and last frame. A jump is a failed preview.
3. Poster frame: choose it explicitly and note which second it is.
4. Policy pass: screen captures only, no invented features, nothing purchasable undisclosed, no other
   platforms, nothing above a 4+ rating.
5. Hand the file to `app-store-assets` for the formal BLOCKER / WARNING / TIP review before submitting.

## Rules

- Never mix live-action, hands, faces or device renders into an Apple preview.
- Never upscale a low-resolution capture to 886×1920; recapture instead.
- Never state a result the app does not produce. Preview copy is a claim like any other.
- Never change the poster frame casually — it is fixed once approved.
- Never upload or submit. This ends with a file, a poster frame timecode and a spec report.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `appshot` from trunghaiy/appshot. Its
`tsx` primitives library and project scanner are external and not bundled; the beat structure, envelope
and verification steps above stand on their own.

- Source: https://github.com/trunghaiy/appshot
- License: MIT, trunghaiy.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
