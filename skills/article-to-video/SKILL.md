---
name: article-to-video
description: >-
  Turns a web article, blog post, research page or changelog into a 1920×1080 explainer video:
  harvest the page's real structure, full-resolution figures and design tokens, mine it for the point
  worth watching, commit to a reviewable `storyboard.json`, then render with Remotion and locally
  subset CJK fonts. Includes a 口播 narration mode that re-times the cut to speech. Use for
  "文章转视频", "网页转视频", "make this article a video", url-to-video, or "写一版口播稿".
---

# Article to video

The hard part is not rendering. It is deciding what deserves to be on screen — and what separates this
from a slideshow is treating a page's figures and their captions as primary material, not decoration.

```
HARVEST ──→ READ ──→ STORYBOARD ──→ RENDER
 command     you      storyboard.json   Remotion
```

The two outer stages are mechanical; the two middle ones are editorial judgement and are your job.
Default output is 1920×1080, 30fps, H.264, Chinese; translate an English source during READ.

## 1. HARVEST — the page's real content, not a text dump

```bash
curl -sL "$URL" -o work/page.html
```

For rendered pages and computed design tokens, open the page in headless Chromium and save the facts
you need as `work/harvest.json`:

```js
// work/harvest.mjs — node work/harvest.mjs <url> <outdir>
import { chromium } from "playwright";
import fs from "node:fs";
const [url, out] = process.argv.slice(2);
const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto(url, { waitUntil: "networkidle" });
const data = await page.evaluate(() => ({
  title: document.title,
  sections: [...document.querySelectorAll("h1,h2,h3")].map(h => h.textContent.trim()),
  figures: [...document.querySelectorAll("img")].map(img => {
    const fig = img.closest("figure");
    const cap = fig?.querySelector("figcaption");
    return { src: img.currentSrc, alt: img.alt, w: img.naturalWidth, h: img.naturalHeight,
             caption: cap?.textContent.trim() ?? null, captionSource: cap ? "figcaption" : "none" };
  }),
  tokens: Object.fromEntries(["--bg", "--text", "--accent"]
    .map(k => [k, getComputedStyle(document.documentElement).getPropertyValue(k)])),
}));
fs.writeFileSync(`${out}/harvest.json`, JSON.stringify(data, null, 2));
await browser.close();
```

Download every kept figure at full resolution into `work/<run>/media/fig-NN.png`; record each real
pixel size. If the page comes back thin, retry attached to a logged-in Chrome over CDP
(`chromium --remote-debugging-port=9222`, then `chromium.connectOverCDP("http://localhost:9222")`).

Read `harvest.json` in this order:

1. **Figure captions and where they came from.** A real `<figcaption>` is a finding compressed into a
   sentence with its illustration attached — the densest editorial material on the page. But check
   provenance: `figcaption` is authoritative; caption text found merely *near* an image may belong to
   a different figure; many sites give `none`. When there is no real caption, open the image and read
   the finding off the chart itself — its embedded title is usually the best source — and put the
   original wording in the asset's `sourceCaption`.
2. **Intrinsic pixels.** A 2688px figure can be pushed into; a 1590px figure cannot fill 1920 at all.
3. **Sections.** The article's real spine, with nav noise already dropped.
4. **Tokens.** The site's own colours and type, read from a real browser.

## 2. READ — the judgement stage

- State the core message in **≤ 40 Chinese characters** (or ≤ 12 English words). If it does not fit,
  the video has no subject yet.
- Pick **3–5 supporting points and order them by audience relevance, not by article order**.
- Triage every remaining item: keep / simplify / visualise / omit.
- Go looking for what the article half-buries: the limitation it admits, the number that contradicts
  expectation, the one example that makes it click. These are the moments other tools skip, and the
  reason a video is worth watching instead of skimming.

Write narrative headlines, not category labels: "26% 的题目它知道自己在被测" beats "评测结果". Keep
the original URL and section title beside each claim so you can attribute it on screen.

## 3. STORYBOARD — `storyboard.json`

Three rules the schema enforces; cheaper to follow than to fight:

- **Never author frames.** Scene length is a dimensionless `weight`; the renderer converts weights to
  frames while respecting a reading floor computed from your text. Anything time-like inside a scene
  is normalised `0..1`.
- **Crops are normalised rects in source-image space.** A crop that needs more pixels than the image
  has is rejected before rendering.
- **Assets are local files.** No URLs anywhere — the render never waits on the network.

```json
{
  "meta": { "title": "…", "width": 1920, "height": 1080, "fps": 30 },
  "audio": { "mode": "silent", "bed": null },
  "scenes": [
    {
      "id": 1, "shot": "figure-full", "weight": 1.0,
      "headline": "26% 的题目它知道自己在被测",
      "asset": { "src": "media/fig-03.png", "fit": "contain", "crop": [0, 0, 1, 1],
                 "sourceCaption": "…original caption…" },
      "motion": { "type": "push-in", "from": 1.0, "to": 1.06 }
    }
  ]
}
```

`weight * base_duration` gives a scene's seconds; use `weight` 0.6–1.0 for a headline beat and 1.0–1.5
for a scene that asks the viewer to read a chart. Shot names stay a small set — full-bleed figure,
figure plus headline, statement, quote, number, list, split, band, inset, end card — each with fixed
composition and motion so the whole piece reads as one system.

## 4. RENDER — Remotion, stills first

Hand `storyboard.json` to a Remotion composition whose scene components read `shot`, `weight`, `asset`
and `motion` from props. Never check a layout change with a full render — pull a still at the middle
of the scene you touched:

```bash
npx remotion still src/index.ts Article out/still-520.png --frame=520
npx remotion render src/index.ts Article out/video.mp4 --concurrency=3
```

Use `--concurrency 3` or lower. Eight parallel tabs against the system Chrome die with
`Visited "http://localhost:3001/index.html" but got no response`; three is stable, and stills always
work because they open a single tab. Mid-scene is `from + duration * fps / 2`.

## 5. 口播 (spoken) mode

When the user asks for 口播 / 配音稿 / a narration script / voice-over, set `audio.mode: "voice"` and
give **every** scene a `narration` line. That does three things:

- writes `narration.md` — a recordable script with timecodes, what is on screen, and a per-scene
  duration budget;
- **re-times the cut to speech** rather than to reading speed, so script and picture line up;
- relaxes the reading floor, since the viewer is listening rather than reading.

The video renders **silent** — the user records over it. No TTS, no key. The one rule that matters:
**narration must not read the on-screen text aloud.** The screen says what it is; the narration says
why, what it means and where it came from. Budget speech at roughly 4 Chinese characters per second
and leave air between beats; verify against the recording with `ffprobe` before locking timing.

## 6. Remotion constraints that fail only in the render

- **No CSS animations, transitions or Tailwind `animate-*`.** Frames render across parallel tabs that
  share no animation state, so anything not driven by `useCurrentFrame()` flickers. Animate with
  `interpolate()`.
- **`interpolate()` returns a number, never a string.** Wrap it in a template literal for
  `translate`/`rotate`, and use the two-value `translate`: a bare number is translateX only.
- **`<Audio volume={(f) => …}>` receives audio-local frames**, not composition frames. Mount the
  music bed at frame 0 outside any `Sequence` so the two coincide.
- **A cut is the absence of a transition**, not a zero-frame one.

## 7. CJK type: subset locally, never ship 36MB

Routing CJK through `@remotion/google-fonts` means ~101 unicode-range subsets × 9 weights, each its
own `FontFace` and render-blocking `delayRender()` — hundreds of network fetches per render tab.
Subset two variable faces locally with `pyftsubset` to exactly the characters the storyboard uses:
~310 codepoints becomes ~125 KB instead of ~36 MB, with zero network at render.

```bash
# work/chars.txt = unique characters across every storyboard string
pyftsubset "NotoSansSC[wght].ttf" --text-file=work/chars.txt --flavor=woff2 \
  --layout-features='*' --output-file=public/fonts/NotoSansSC-sub.woff2
```

Load the subset in the composition with `FontFace` wrapped in `delayRender()` / `continueRender()`.
Type rules that survive video: Chinese breaks mid-word without an explicit `\n` — write the break
yourself; hairlines and dividers under 2px vanish in motion; keep all text inside the safe area
(bottom 12% and the right 6% belong to platform UI at 9:16 re-crops).

## 8. Iterating on the visuals

Pull stills at the middle of the scenes you touched and look for, specifically:

- text landing on top of a figure, or on a busy part of one;
- a headline competing with type already inside the figure;
- a crop that cuts a word, a chart title or an axis label — for charts this is the most common
  problem, and the fix is `"fit": "contain"`;
- rules and dividers that vanished;
- Chinese lines breaking mid-word.

When a figure fights you, the answer is usually a different slot or fit, not a smaller font. A chart
or schematic wants `contain`; a wide schematic wants `band`; a screenshot wants `inset`; a
photograph wants `full` with `cover` and a push-in. If every figure ends up `contain` + hold, the
middle reads as slides — give at least one figure that has the pixels for it a gentle `push-in`.

## 9. Requirements and assets

| Needs | For | Check |
|---|---|---|
| Node 20+ | harvest script and Remotion | `node -v` |
| Chromium via Playwright | rendered harvest and render | `npx playwright --version` |
| `pyftsubset` (fonttools + brotli) | CJK font subsetting | `pyftsubset --help` |
| CJK variable font on disk | subsetting source | — |
| ffmpeg | measuring recorded narration, final mux | `ffmpeg -version` |

No music ships with this skill, because shipping music means shipping a licence. Drop your own file
into the run folder and point `audio.bed` at it; without one the video renders silent.

## Rules

- Never author frames; use dimensionless weights.
- Never put a URL in an asset field.
- Never ship CJK through google-fonts in Remotion — subset locally.
- Never let narration read the on-screen text aloud.
- Never verify a visual change with a full render; pull a still.
- Never ship music or imagery you do not have a licence for.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `html2video` from
cclank/lanshu-html2video-skill. Its Python/Node engine and Remotion template are external and not
bundled; the pipeline, schema rules and commands above are self-contained.

- Source: https://github.com/cclank/lanshu-html2video-skill
- License: MIT, cclank.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
