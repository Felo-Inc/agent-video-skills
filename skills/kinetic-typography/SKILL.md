---
name: kinetic-typography
description: >-
  Animate text that actually reads: mask-up line reveals, blur-in, directional clip wipes, per-character
  stagger, variable-font weight transitions and text on a path — across CSS, GSAP, Framer Motion and
  Remotion. Use for headline entrances, animated title cards, lyric or caption reveals, split-text
  effects, or when asked "animate this headline", "make a kinetic typography open", "stagger the text
  by word". Produces one standalone HTML file with a freeze harness so any frame can be screenshotted
  and checked.
---

# Kinetic typography

Motion cannot rescue bad type. Fix the static setting first — line-height, tracking, weight, measure —
then split and animate. Skipping that order is why most animated headlines look cheap.

This skill owns the **text animation craft**. If the deliverable is a full motion-graphics piece with
scenes and transitions, `motion-graphics-video` owns the composition and this owns the type inside it.

## 1. Lock the static setting

| Property | Display headline | Body |
|---|---|---|
| Line-height | 1.1–1.2 | 1.4–1.6 |
| Tracking | tighten 1–3% (`letter-spacing: -0.02em`) | 0 |
| Weight | one weight, or a named variable range | one weight |
| Alignment | left or centre, never mixed | left |

Set these before any animation. A reveal that lands on badly set type just makes the bad setting
legible.

## 2. Choose the split granularity

| Split | Feel | Use for |
|---|---|---|
| **Line** | calm, premium | multi-line paragraphs, elegant headlines |
| **Word** | energetic | taglines, lyric hits, short statements |
| **Character** | playful, kinetic | short strings only — busy on anything long |

Web: `SplitType`, GSAP `SplitText`, or a small manual split on spaces. Remotion: `text.split(' ')` plus
`interpolate` per index. Framer Motion: staggered children.

**Accessibility is not optional.** Per-character spans destroy the text for screen readers and break
copy-paste. Put the full string in an `aria-label` on the container, and `aria-hidden="true"` on every
split fragment.

## 3. Pick one of four reveals

| Reveal | How | When |
|---|---|---|
| **Mask-up (default)** | parent `overflow: hidden`; child `translateY(110%) → 0` | almost everything; no blur artefacts, GPU-cheap |
| **Blur-in** | `filter: blur(12px) → blur(0)`, `opacity 0 → 1` | premium "focus pull"; keep radius modest, duration short |
| **Clip wipe** | `clip-path: inset(0 100% 0 0) → inset(0 0 0 0)` | directional reveal without moving glyphs |
| **Char stagger** | split to characters, fade + rise, 20–40ms offset | short, punchy, playful |

Mask-up, copy-paste, zero build step:

```html
<h1 class="reveal" aria-label="Designed for motion">
  <span class="line"><span>Designed for</span></span>
  <span class="line"><span>motion</span></span>
</h1>

<style>
  .reveal .line { overflow: hidden; display: block; }
  .reveal .line > span {
    display: inline-block; transform: translateY(110%);
    animation: rise 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
  }
  .reveal .line:nth-child(2) > span { animation-delay: 0.08s; }
  @keyframes rise { to { transform: translateY(0); } }
</style>
```

## 4. Timing that reads as expensive

- Enter on ease-out: `cubic-bezier(0.16, 1, 0.3, 1)`.
- Per-fragment duration 400–600ms.
- Stagger: lines 60–100ms, words 40–70ms, characters 20–40ms apart.
- **Total reveal under ~800ms.** Longer strings: cut the per-character offset or drop to word/line.
- One reveal technique per element. Mask-up plus blur plus scale reads as a template.

## 5. Variable-font weight transition

```css
@keyframes thicken { from { font-variation-settings: "wght" 200; } to { font-variation-settings: "wght" 800; } }
.headline { font-family: "Inter var", sans-serif; animation: thicken 0.8s cubic-bezier(0.65, 0, 0.35, 1) forwards; }
```

Animate `font-variation-settings`, not `font-weight` — it covers `wght`, `wdth`, `slnt`, `opsz` and
custom axes, and interpolates smoothly. Confirm the font is genuinely variable and check its axis range
first; an out-of-range value clamps silently.

Text on a curve: SVG `<textPath href="#curve">` and animate `startOffset` from `0%` to `100%`. Stroke
draw-on: convert text to a path and animate `stroke-dashoffset`.

## 6. Deliver as one runnable HTML file

One file that opens directly in a browser, no build step — the right tier for a headline, title card or
single reveal.

- Markup with `aria-label` on the container, reveal in inline `<style>`, or one inline GSAP timeline from
  CDN. **One animation driver**, never CSS keyframes **and** GSAP.
- Include the freeze harness so any moment can be pinned for a screenshot:

```html
<script>
  const t = new URLSearchParams(location.search).get("t");
  if (t !== null) {
    document.querySelectorAll(".reveal *").forEach(el => {
      el.style.animationDelay = (-parseFloat(t)) + "s";
      el.style.animationPlayState = "paused";
    });
  }
  window.__ready = true;
</script>
```

Split **after** `document.fonts.ready` so line breaks are correct in the frozen frame. For GSAP, use
`tl.pause(); tl.seek(t)` instead of the delay trick.

For a rendered MP4 rather than an HTML deliverable, hand the same reveal values to Remotion
(`useCurrentFrame()` + `interpolate`), never CSS animations — parallel render tabs share no animation
state and the result flickers.

## 7. Verify before handing over

```bash
npx playwright screenshot --wait-for-timeout=500 "file://$PWD/type.html?t=0.4" frame-mid.png
```

1. Screenshot at `?t=0`, mid and end. Look for clipped descenders, a mask that does not fully hide the
   baseline, blur fringing, and wrong line breaks before fonts loaded.
2. Open the file normally: no console errors, no missing CDN or font.
3. `prefers-reduced-motion` shows the final state with no motion.
4. `aria-label` present, fragments `aria-hidden` — copy-paste returns the full string.

## Rules

- Never animate before the static typography is set; never animate everything.
- Never split long copy by character.
- Never ship a split-text component without the screen-reader label.
- Never use two reveal drivers in one file.
- Nothing is uploaded; the deliverable is a file path and the screenshots that prove it.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `kinetic-typography` from
iart-ai/kinetic-typography-skills. Its packaged screenshot helper scripts are external and not bundled;
the timing tables, reveal recipes and freeze harness above are self-contained.

- Source: https://github.com/iart-ai/kinetic-typography-skills (path `skills/kinetic-typography`)
- License: MIT, iart.ai.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
