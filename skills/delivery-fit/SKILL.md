---
name: delivery-fit
description: >-
  Hit a delivery constraint without guessing bitrates: solve the bitrate for a target file size, choose
  the resolution that fits it, encode two-pass, then measure the quality you actually got (VMAF) and
  report the trade in numbers. Also covers per-platform ceilings and the export flags that stop a file
  from failing a platform's checks. Use when a file is too big for WeChat, Discord, email or a form
  upload, when asked "compress this under 20MB", "make it smaller but keep quality", or "what bitrate
  for 1080x1920". Local only: ffmpeg with libx264 and libvmaf.
---

# Delivery fit

"Just lower the bitrate" produces either a file that still misses the limit or one that looks like a
compressed GIF. The constraint is a **budget**: solve it, spend it where the picture needs it, then
measure the result and report the cost in quality, not in adjectives.

## 1. Solve the budget

```
total_kbps  = target_MB * 8 * 1024 / duration_s
video_kbps  = total_kbps - audio_kbps          # use 128 for speech, 192 for music
```

Then pick the resolution that the video bitrate can actually support:

| Video bitrate | Sane resolution (16:9) | Vertical equivalent |
|---|---|---|
| ≥ 5 Mbps | 1920×1080 | 1080×1920 |
| 2.5–5 Mbps | 1600×900 | 900×1600 |
| 1.2–2.5 Mbps | 1280×720 | 720×1280 |
| 0.6–1.2 Mbps | 960×540 | 540×960 |
| < 0.6 Mbps | 640×360 | 360×640 |

A 4K source forced into 0.8 Mbps at 1080p looks worse than the same budget spent at 540p. Lower the
resolution before you starve the encoder, and say which one you lowered.

## 2. Encode two-pass

Two-pass spends the budget across the whole clip instead of guessing per scene. It also gives you a
predicted size **before** the final encode.

```bash
# pass 1: analysis only, no output picture
ffmpeg -y -i src.mp4 -c:v libx264 -b:v 1800k -preset slow -pass 1 -an -f mp4 /dev/null

# pass 2: the real encode, audio added, faststart for network playback
ffmpeg -y -i src.mp4 -c:v libx264 -b:v 1800k -preset slow -pass 2 \
  -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart out.mp4
```

Windows shell: use `NUL` instead of `/dev/null`, or write pass 1 to a temp file.

Useful knobs, in the order that actually helps:

1. `-preset slow` (or `slower` when the clip is short) buys roughly 10–20% quality at the same bitrate.
2. `-tune stillimage` when the clip is mostly slides or a static product shot.
3. `-x264-params keyint=60:min-keyint=30` for social, where seeking and looping matter.
4. `-maxrate` and `-bufsize` only when a platform caps peak bitrate — set `maxrate = 1.5 × b:v`.

## 3. Measure what you got

Size limits are checkable; quality is not, unless you measure it. VMAF compares the output against the
source on a 0–100 scale.

```bash
ffmpeg -i out.mp4 -i src.mp4 -lavfi \
 "[0:v]scale=1920:-2:flags=bicubic[d];[1:v]scale=1920:-2:flags=bicubic[r];[d][r]libvmaf" \
 -f null - 2>&1 | grep -E "VMAF score"
```

Then report honestly:

| VMAF | Reads as |
|---|---|
| 95+ | visually transparent at normal viewing distance |
| 90–95 | indistinguishable on a phone, slightly soft on a monitor |
| 85–90 | acceptable for social, soft on gradients and fine text |
| 80–85 | visible on text and detail; fine only for messaging apps |
| < 80 | do not ship as a deliverable; lower the resolution instead |

If the result misses the size target by more than 2%, adjust `b:v` by the miss ratio and re-run pass 2
rather than blindly halving the bitrate. If it lands far under the target, spend the headroom on
resolution or `preset`.

## 4. Platform ceilings worth knowing

| Destination | Practical ceiling | Notes |
|---|---|---|
| WeChat / QQ chat | ~20–25MB | the hard wall most files hit |
| Discord free upload | 10MB (25MB on some tiers) | vertical clips usually need 540p |
| Email attachment | ~20–25MB | many providers reject above 25MB |
| Web form / ATS upload | often 10–50MB | check the actual field limit before encoding |
| TikTok / Reels / Shorts | no practical size cap | keep 1080×1920, 6–12 Mbps |
| YouTube 1080p | no hard cap | 12–16 Mbps for upload headroom |
| Apple app preview | ≤500MB, 10–12 Mbps, ≤30fps | see `app-preview-video` |

For messaging apps, dropping to 540p and adding `-movflags +faststart` is usually the difference
between "sends" and "compresses badly on the other end".

## 5. Verify before handing over

```bash
ffprobe -v error -show_entries format=size,duration,bit_rate \
  -show_entries stream=codec_name,width,height,r_frame_rate -of default=nw=1 out.mp4
```

- Size under the limit, with the margin stated ("19.4MB against a 20MB cap").
- Duration unchanged to the frame — a re-encode must not trim.
- Audio present and in sync; `-an` in pass 1 does not mean dropping audio in pass 2.
- Plays from a network path (that is what `+faststart` buys), not only from local disk.

## Rules

- Never overwrite the source. Write a new file and keep the original next to it.
- Never report "looks fine" without a number; run VMAF or say the quality is unverified.
- Never reduce resolution silently — name the trade: "1080p at 3 Mbps becomes 720p at 2.4 Mbps".
- Never use one-pass average bitrate for a size-critical delivery; two-pass exists for this.
- Nothing is uploaded; the run ends with a file, a size and a quality score.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `halfsize` from YKLovePython/halfsize,
which solves the same target-size problem with an npm CLI and ships a VMAF report. The CLI is external
and not bundled; the budget math, ladder and two-pass recipe above are the portable part.

- Source: https://github.com/YKLovePython/halfsize
- License: MIT, YKLovePython.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
