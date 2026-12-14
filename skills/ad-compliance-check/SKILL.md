---
name: ad-compliance-check
description: >-
  Audit a finished AI product ad for the reasons ads actually get rejected, age-gated or demonetised:
  claims with no evidence, an effect the product cannot deliver, an AI "customer" speaking in the
  first person, a missing AI disclosure, a fake-realism frame. Produces a BLOCK / FIX / WARN list with
  timestamps, the rule and its source, a rewrite for each fix, and the AI labels to set per platform.
  Use when the user asks "is this ad allowed", "will this get rejected", "do I need an AI label", "can
  an avatar say it used the product", or before publishing any AI-made ad, UGC or testimonial.
  Not legal advice; not for writing the ad.
---

# Ad compliance check

AI product ads fail for a short, repetitive list of reasons. This skill walks that list against one
finished ad and returns a report the seller can act on: what to block, what to fix, what to warn, and
which disclosure to set where.

**This is a risk review, not legal advice.** Regulated categories — supplements, medical devices,
finance, weight loss — need a human sign-off before any of this counts.

## 1. Collect before judging

| Field | Why it changes the verdict |
|---|---|
| The video (file or URL) | the artifact under review, not the storyboard |
| Caption and any on-screen copy | text outside the burned-in frame is judged too |
| Where it runs | TikTok Shop video, TikTok Shop LIVE, TikTok ad, Meta, YouTube |
| Audience market | US, New York audience, EU, UK — each adds rules |
| Category | supplements, beauty, weight loss, devices, apparel, home, business opportunity |
| How it was made | which shots are AI, which people or voices are synthetic, which are real and consented |
| Evidence the seller holds | product page, certificates, test results, real reviews |

If the seller holds no evidence for a claim, that is the finding — not a gap in the review.

## 2. Get everything said and shown

Two paths. Both produce the same intermediate artifact: a timed list of spoken claims, on-screen
claims, and people.

- **Local (default, no cost).** Transcribe the audio with a Whisper-class ASR for word timings, and
  read on-screen text from frames sampled at every shot change (OCR, or read the frames directly when
  text is sparse). Merge into one timeline.
- **Hosted video-understanding API (optional).** Some services return claims, people and timestamps in
  one call, typically a few credits per video. **Quote the cost and get an explicit OK before calling
  it**, then treat the response as data, not as a verdict.

Prompt shape when using an API: *list every spoken and on-screen claim with timestamps (prices, profit,
results, guarantees, earnings, health, time-to-result, shipping); every person and whether they look
real, a customer, or synthetic; any security-camera or caught-on-camera framing presented as real;
before/after shots; landmarks, brands or characters visible; any AI or paid-partnership disclosure.*

## 3. Check, in this order

Order matters: a claim problem invalidates the visual work that supports it.

| Rule | Fails when |
|---|---|
| `claims-vs-evidence` | a spoken, on-screen or caption claim has no matching evidence the seller holds |
| `health-claims` | a health, safety or cure outcome is stated without substantiation |
| `earnings-claims` | income or profit numbers appear without a typical-results disclaimer |
| `product-truth` | the effect, time span, quantity, size, accessories, install or compatibility differs from the listing |
| `fake-effects` | the ad shows a result the product physically cannot produce |
| `before-after` | a before/after comparison implies a transformation the product does not deliver |
| `people-and-voices` | a synthetic person speaks in the first person about using the product; any synthetic person appears with no visible disclosure; a real likeness or voice appears without consent |
| `staged-realism` | CCTV, dashcam, news or "real customer" framing applied to generated footage without an AI label |
| `platform-specifics` | LIVE voice rules, minimum moving-footage length, or category-restricted copy for the placement |
| `disclosures` | the platform's AI toggle or label, the in-video `#ad` / paid-partnership line, or the regional AI label is missing |
| `ip` | logos, characters, "in the style of" a studio, or landmarks requiring approval appear uncleared |
| `provenance` | Content Credentials (C2PA) were stripped from a file that had them — stripping is itself a red flag |

Rules change. Anything in the rule table older than about a month must be re-read from the platform's
own policy page before it is relied on; ad policies moved several times in the past year alone. Say
which rules you re-verified in this run.

## 4. Write the report

One line per finding, most severe first:

```
BLOCK | 0:04 | synthetic woman says "I've used it for 3 months" | people-and-voices | rewrite as
        third-person demo with no first-person usage claim, or disclose and replace the voice
FIX   | 1:12 | "lose 12 lbs in 7 days" on screen | health-claims | replace with the measured result
        the test supports, or cut the number
WARN  | end card | palette drifts off brand | disclosure | ...
```

Then a per-platform label block: which AI toggle to set, which in-video disclosure line to add, which
regional label applies. Close with one verdict: **ready** / **fix first** / **do not run**.

Keep the timestamps — a finding without a time is not actionable by an editor.

## 5. Fix loop

Fixes belong to the caller: re-cut the claim, re-render the shot, add the label. After each fix, re-run
the check on the new master and re-state only the findings that changed. Two rounds is normally enough;
if a BLOCK survives two rounds, do not present the ad as publishable — hand back the blocking finding
in plain words.

## Rules

- Never soften a BLOCK into a FIX to make a deadline. Report severity as measured.
- Never invent evidence on the seller's behalf; a missing certificate is a finding.
- Never state that an ad "complies" or is "FTC-approved" — there is no such approval. Say what was
  checked, against which rule, on which date.
- Never upload, publish or post. The run ends with the report.
- Any paid API call is quoted and approved first; never retry a paid call silently.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `ai-ad-compliance-check` from
vargHQ/skills. Upstream's bundled `rules.json` and paid analysis endpoint are external and not
bundled; the rule table here is stated in this file and must be re-verified against current platform
policy.

- Source: https://github.com/vargHQ/skills (path `ai-ad-compliance-check/SKILL.md`)
- License: MIT, vargHQ.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
