---
name: product-launch-video
description: >-
  Produce a 15-30 second product launch video in Remotion: gather the brief, storyboard as a table
  before writing any code, build scenes from real product UI, audit single frames, run four
  independent review passes, iterate, then ship a per-platform pack. Use for a feature launch, an app
  demo, a before/after transformation, a landing-page hero or a launch post video for X, LinkedIn,
  YouTube Shorts or a product hunt. This skill owns the launch narrative and the review loop; the
  Remotion build mechanics live in remotion-video.
---

# Product launch video

A launch video is one claim, one piece of visible proof, and an end card. Everything else is setup for
that proof. Fifteen to thirty seconds is the whole budget.

## Relationship to `remotion-video`

- **This skill** owns the launch arc: brief extraction, storyboard, real-UI fidelity, the four-critic
  review loop, and the platform deliverable pack.
- **`remotion-video`** owns the build: project setup, composition structure, rendering flags.
- **`remotion-best-practices`** answers API questions once code exists.

If there is no Remotion project yet, scaffold it first, then come back. Do not invent a second build
system here.

## 1. Gather inputs before writing anything

- **The brief** — launch post, landing page, one-pager. Extract headline, tagline, features, tone.
- **Brand tokens** — fonts, colours, logo files, radii. From the design system if one exists, otherwise
  from the live product.
- **A screen recording of the real product**, 30–60s. It is design reference *and* the source of truth
  for copy.
- **Voice sample** (optional) — recent posts or clips, if captions or narration must match a cadence.

Missing brand tokens or a recording is a blocker for quality, not for progress: say so, and produce a
storyboard that marks what still needs the real asset.

## 2. Storyboard as a table, before code

| Beat | Time | Visual | On-screen text | Why it earns its seconds |
|---|---|---|---|---|

Rules that save a re-render:

- **Never invent product labels.** Screenshot the app and mirror the copy exactly. Invented labels are
  the single biggest source of launch-video cringe.
- **Lead with the viewer's problem**, not the product name.
- **The product appears within 3 seconds.** Later than that and the viewer has already classified the
  video as an ad.
- **Before/after is the money shot.** Design the whole video around it if the product has one.
- **Every text element is readable at 720p** — phone feed, muted, glanced at. Treat 18px-equivalent as
  the floor.
- **Assume muted.** Roughly 85% of social views have sound off: burn captions in, and add narration
  only when the user asks.
- **One differentiator gets the most screen time.** Do not spread the runtime evenly across features.

Show the table. Get a yes before building — a storyboard edit costs seconds, a scene rebuild costs an
afternoon.

## 3. Build

Keep the composition thin: scenes, theme, fonts and mock data in their own files. Register one
composition per aspect ratio when shipping to more than one platform.

Font loading that avoids clipping and layout thrash:

```tsx
const [handle] = useState(() => delayRender('fonts'));
useEffect(() => {
  const font = new FontFace('Brand', `url(${staticFile('fonts/brand.otf')})`);
  font.load().then(f => { document.fonts.add(f); continueRender(handle); });
}, [handle]);
```

Handle crossfades at the root/orchestrator, not per scene — per-scene exit fades fight the orchestrator
and double-fade at the join.

## 4. Audit single frames before rendering anything long

```bash
npx remotion still <comp-id> out/audit/frame-60.png --frame 60
```

One frame per scene first. Check for clipped descenders (line-height ≥ 1.2 on serif faces), panels
stacking unexpectedly (`AbsoluteFill` defaults to `flex-direction: column`), and text truncated inside
cards, bubbles or chat UI. Fix layout at the still, not after a 4-minute render.

## 5. Four independent review passes

After two or three self-iterations, render about twenty frames — peak moments and transition frames —
then read them through four separate lenses:

1. **Design / layout** — misalignment, off-kilter elements, proportions, cropping.
2. **Text / readability** — legibility at 720p, contrast, truncation, typos.
3. **Narrative / pacing** — story arc, attention peaks and drops, whether each hold is earned, CTA
   strength.
4. **Brand consistency** — fonts, colours, UI chrome matching the real product.

Run them in parallel when the host supports subagents; otherwise run them back to back and **reset the
lens between passes** — the point is four independent readings, not one reading repeated. After fifty
renders you stop seeing your own video; this step is the substitute for fresh eyes.

Compile all four into one revision plan before touching code. Then re-render only what the plan
changes.

## 6. Iterate

| Feedback | Fix |
|---|---|
| "Text is cut off" | line-height, overflow, or a container that grew |
| "Feels clunky" | animation timing; check per-frame digit flicker on counters |
| "You invented this label" | replace with real UI copy from the recording |
| "Hold longer here" | extend the scene, keep the animation timing identical |
| "A bit long overall" | cut the scene the narrative critic flagged — usually the second setup beat |

Before/after beats land harder staggered than simultaneous: hold the "before" 0.7–1s, then crash the
"after" in with a spring overshoot and a colour flash.

## 7. Ship the right pack

Ask which platforms before the final render — a 16:9 crop re-cut to 9:16 usually looks bad, so each
aspect gets its own composition.

| Platform | Aspect | Size | Max duration |
|---|---|---|---|
| X feed / LinkedIn landscape | 16:9 | 1920×1080 | 2:20 X / 10 min LinkedIn |
| X vertical / Shorts / Reels / TikTok | 9:16 | 1080×1920 | 60s Shorts, 90s Reels |
| Instagram feed | 4:5 | 1080×1350 | 60s |
| LinkedIn square | 1:1 | 1200×1200 | 10 min |

```bash
npm run studio                                            # hot-reload preview
npx remotion render <comp-id> out/video.mp4 --codec=h264 --crf=18
ffmpeg -y -i out/video.mp4 -vf "fps=15,scale=960:-1:flags=lanczos,split[s0][s1];\
[s0]palettegen=max_colors=128[p];[s1][p]paletteuse=dither=bayer:bayer_scale=3" out/video.gif
```

Deliver: MP4 per requested aspect, a GIF for embeds and chat, caption variants per platform, and one
end card with a single headline plus the real landing-page tagline — not three stacked lines.

## Rules

- Never invent UI copy, features, agent names or metrics that do not exist in the product.
- Never let the end card carry three messages.
- Never claim a number the repo cannot source.
- Never publish or post. Rendering ends with files and a note on what was verified.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `product-launch-video` from
EveryInc/product-launch-video. Its Remotion scaffold and starter composition are external and not
bundled.

- Source: https://github.com/EveryInc/product-launch-video
- License: MIT, Every Inc.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
