---
name: viral-video-breakdown
description: >-
  Take a video apart the way a producer does before making their own: shot-level teardown table,
  section map by job (hook, proof, reveal, payoff, CTA), the mechanical reason it travels, a reusable
  production template with fillable variables, a batch of next-video variants, and a machine-readable
  brief another agent can shoot from — plus explicit limits on what may not be copied. Use when asked
  to "break down this video", "拉片", "why did this go viral", "make something like this but not a
  copy", or to reverse-engineer a competitor's ad. Local only: yt-dlp/ffmpeg for frames and audio.
---

# Viral video breakdown

The output is not a review. It is **a production spec someone else can execute, plus the honesty to say
which parts are pattern and which parts are protected expression**.

Two rules govern the whole run:

- **Analyse methods, not expression.** Structure, rhythm, timing and production logic are fair game.
  Exact scripts, distinctive shot sequences, watermarks, creator identity and brand assets are not.
- **Facts first.** Timecodes, durations and shot boundaries are the value. "Strong opening" is not.

## Inputs

Any of these, and say which you had: a URL (Xiaohongshu, Douyin, Bilibili, YouTube, TikTok, Kuaishou,
Instagram, an ad library), a local file, screenshots or a contact sheet, a transcript or `.srt`, or
existing notes. When a platform blocks download, fall back to screenshots, transcript and page
metadata — and **state the limitation in the output** rather than pretending the frame timing is exact.

```bash
# local facts, no API
ffprobe -v error -show_entries format=duration,size -show_entries stream=width,height,r_frame_rate \
  -of default=nw=1 clip.mp4
ffmpeg -i clip.mp4 -vf "fps=1/2,scale=240:-1,tile=6x4" -frames:v 1 sheet.jpg
```

## 1. Record the source facts

Title, creator or account, platform, URL, duration, visible engagement metrics, publish date, product
or category, and what could not be extracted. These go at the top of every output; a breakdown without
them cannot be reused or trusted later.

## 2. Build the shot table — the main deliverable

One row per shot, no merging:

| # | timecode | duration | visual | shot size | action | dialogue / on-screen text | sound | camera angle | camera move | transition | emotional job | narrative job | generation prompt |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

Rules that make the table usable:

- Timecodes and durations to the tenth of a second. Later agents need executable pacing.
- Empty shots are data: B-roll, pauses, product close-ups and transitions carry rhythm, so they get rows.
- The last column is a **prompt you could actually generate from** — concrete, physical, no adjectives.
- Compress to `# | timecode | visual/action | text summary | emotional job | narrative job | reusable
  prompt` only when the user asked for speed.

## 3. Segment by job, not by vibe

Group shots into sections and name each by what it does: hook, setup, proof, reveal, contrast, routine
block, escalation, payoff, summary, CTA. "Part 1" tells the next production nothing.

## 4. Name the mechanism

Not "it's engaging" — the load-bearing parts:

- **Hook type** — curiosity gap, pattern break, stakes, absurd specificity, direct callout.
- **Retention device** — open loop, escalating proof, countdown, unanswered question.
- **Emotional driver** — status, relief, vindication, aspiration, fear of missing out.
- **Density** — cuts per ten seconds, new information per beat, text-on-screen rate.
- **Trust signal** — demo on camera, numbers, before/after, third-party proof.
- **Conversion move** — where the ask happens and how late it is.

State which of these the video depends on. A breakdown that lists all six with no ranking is a summary,
not an analysis.

## 5. Convert to a reusable template

Produce: the section skeleton with target durations, the variables that change per product or topic,
two or three script options per beat, caption and text-overlay rules, BGM and SFX guidance, and the
platform adaptation (what changes between 9:16, 4:5 and 1:1).

Then a machine-readable brief:

```json
{
  "source": { "platform": "", "duration_s": 0, "limitations": "" },
  "analysis_summary": "",
  "viral_pattern": { "hook_type": "", "retention_device": "", "driver": "", "conversion_move": "" },
  "shots": [ { "n": 1, "start": 0.0, "dur": 2.4, "visual": "", "job": "", "prompt": "" } ],
  "production_template": { "sections": [], "variables": [], "caption_rules": "" },
  "batch_variants": [],
  "originality_guardrails": []
}
```

## 6. Guardrails — non-negotiable

List explicitly what may be reused at the pattern level and what must change:

- Reusable: section order, beat durations, hook mechanism, density, CTA timing.
- Must change: wording, on-screen copy, specific shot compositions, talent, music, brand assets,
  distinctive props, the creator's persona.
- If the user owns the source, say so and relax the wording rule — but never the assets rule for
  third-party music, footage or faces.

## Quality bar

- Concrete over evaluative: "0–3s close-up of a messy desk, abrupt 2x zoom, anxiety hook" beats
  "strong opening".
- Keep human-readable insight separate from the machine-readable brief.
- Mark confidence when evidence is partial. A guess presented as measurement is worse than a gap.
- Never reproduce a full transcript of a third-party video in the deliverable; quote short phrases only
  where the analysis needs them.

## Rules

- Never hand over a "remake this exactly" spec. The point is to reproduce the method.
- Never claim metrics you did not see on the page.
- Never invent frame timings when the source was blocked; say what was sampled and how.
- This skill does not render. It ends with a report, a brief, and a variant list.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `viral-video-decomposer` from
sharon-laicc/viral-video-decomposer. Upstream's HTML report renderer and style contract are external
and not bundled; the teardown schema and the mechanism taxonomy above are the reusable part.

- Source: https://github.com/sharon-laicc/viral-video-decomposer
- License: MIT, sharon-laicc.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
