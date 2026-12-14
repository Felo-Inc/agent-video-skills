---
name: video-seo
description: >-
  Turn a recording into metadata that ranks: two character-counted YouTube titles, a description built
  around a Key Moments chapter list phrased as searchable sub-steps, launch copy for X and LinkedIn,
  and a VideoObject JSON-LD embed on the matching blog post. Use when the user uploads or links a
  video, asks for YouTube titles, descriptions, chapters or timestamps, wants a video to rank in Google
  or appear in AI Overviews, or wants the video embedded on a page for SEO. Chapters without real
  timestamps are a failed run; advice without written metadata is a failed run.
---

# Video SEO

A video is a search surface, not just a post. On how-to, integration and workflow queries, Google
regularly fills three to eight result slots with videos and often deep-links a chapter. It picks them
by matching **the spoken transcript and the chapter labels** to the query — not by the uploader's
domain authority. A two-day-old video with precise chapter labels beats an incumbent blog post.

That makes the lever narrow and mechanical: chapter labels and transcript phrases that mirror the
sub-questions a buyer types. `03:12 Add the DKIM TXT record` can win `add dkim record`. `03:12 Part 2`
wins nothing.

## Inputs

```
VIDEO        YouTube URL, local file, or .srt / .vtt transcript
PRODUCT      name + landing page URL for this video's topic
TARGET QUERY the main search phrase (check autocomplete for wording; ask if unclear)
BLOG POST    matching post path, if the repo has one
```

## 1. Get a transcript with timestamps

| You have | Do this |
|---|---|
| Local `.srt` / `.vtt` | Read it directly — every cue already has a start time |
| A URL, no captions | Download captions, or transcribe locally (Whisper-class ASR), or ask for the `.srt` from the platform's studio |
| A screen recording | Transcribe the audio **and** note on-screen text — UI labels, error messages and setting names are exactly what people search |
| Nothing with timestamps | Stop. Chapters invented without timestamps send viewers to the wrong second |

Any paid transcription API or MCP is optional and must be quoted before use. Local ASR is the default.

## 2. Mine the beats

List every concrete beat with its start time, then sort:

```
KEEP                                          CUT
a number ("cut the bill from $480 to $90")    "hey guys, welcome back"
a step actually performed on screen           "smash that like"
a before/after result                         recaps of what was just said
an error message and how it was solved        tangents off the target query
a named setting, command or UI path           sponsor reads
```

Mark the single strongest beat. It becomes the hook of title option A and line 1 of the description.

## 3. Two titles, with counts

- **A — outcome hook** (Browse and Suggested): built on the strongest beat, a number or a surprise.
  Max 70 characters so mobile does not truncate it.
- **B — search title**: target phrase first, then product or outcome. Max 60 characters so Google shows
  it in full.

Print both with their character counts, then recommend: B for tutorials and integrations
(search-driven), A for audits, teardowns and opinion (browse-driven).

```
A (62)  I Cut Our Email Bounce Rate From 9% to 0.4% With 3 DNS Records
B (48)  How to Set Up DMARC, SPF, and DKIM in Cloudflare
```

## 4. Description

Structure, top to bottom — the platform does not render markdown, so line 1 earns its weight from
position and wording alone:

```
Line 1     the problem and the fix in one line, under 120 characters, target phrase verbatim
Line 2     blank
Lines 3-5  three concrete results or steps: numbers, named tools, no adjectives
Line 6     primary link with a 2-5 word label
Line 7     blank
TIMESTAMPS
Optional   one or two related links, then nothing
```

### Chapter rules (strict)

1. First chapter is `00:00`. Otherwise the whole list is ignored.
2. Timestamps ascend; every chapter lasts at least 10 seconds. One short chapter breaks Key Moments for
   the entire list.
3. Count by length: under 3 min → 3–5 (the platform needs at least 3); 3–8 min → 6–10; over 8 min →
   10–18.
4. Each label is 3–8 words shaped as the sub-step: verb + object + context.
   `Add the SPF record in Cloudflare DNS`, `Fix "too many DNS lookups" error`.
5. `00:00` names the hook, never `Intro`. `00:00 Why your emails land in spam` is matchable; `Intro`
   gives the crawler nothing.
6. Use the timestamp where the step **begins on screen**, not where the speaker starts talking about it.
   A viewer arriving from search must see the step immediately or they bounce.
7. `mm:ss` under an hour, `h:mm:ss` above it. One chapter per line.

Before handoff, validate and say it in chat: `Chapters: 10, all >= 10s, first 00:00`.

## 5. Launch copy and page embed

One plain-text block per platform: hook line with the strongest number (< 100 chars), one line of
context, the same chapter lines copied over, then a CTA. On X put the video link in the first reply;
on LinkedIn inline. The chapter lines repeat the searchable phrasing on a second indexed surface.

Embed the video on the blog post that targets the same query, directly under the first `<h2>` the
video answers — page and video then rank together, and the page text gives AI answers a second source.
Match the repo's existing pattern if it has one; otherwise:

```tsx
// components/youtube-video.tsx
export function YouTubeVideo({ id, title }: { id: string; title: string }) {
  return (
    <div className="aspect-video my-6">
      <iframe
        src={`https://www.youtube-nocookie.com/embed/${id}`}
        title={title}
        loading="lazy"
        allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
        allowFullScreen
        className="h-full w-full rounded-lg"
      />
    </div>
  )
}
```

With `VideoObject` JSON-LD whose `hasPart` mirrors the chapters exactly:

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How to Set Up DMARC, SPF, and DKIM in Cloudflare",
  "description": "Set up DMARC, SPF and DKIM in Cloudflare in 8 minutes and fix deliverability.",
  "thumbnailUrl": "https://i.ytimg.com/vi/VIDEO_ID/maxresdefault.jpg",
  "uploadDate": "2026-11-12T09:00:00Z",
  "duration": "PT8M14S",
  "embedUrl": "https://www.youtube.com/embed/VIDEO_ID",
  "hasPart": [
    { "@type": "Clip", "name": "Add the SPF record in Cloudflare", "startOffset": 88, "endOffset": 155, "url": "https://www.youtube.com/watch?v=VIDEO_ID&t=88" }
  ]
}
```

In MDX/Next.js emit it as a raw script, never as a child element — a child escapes the quotes and
breaks the schema. Every chapter belongs in `hasPart`, offsets in seconds. Add the blog URL to the
description as a secondary link so both surfaces point at each other.

## Output

`content/youtube/<video-slug>.md` (or the repo's equivalent) containing titles A and B with counts and
the recommendation, the full description with validated chapters, and the X and LinkedIn blocks. Plus
the in-place embed edit when a matching post exists.

## Rules

- Never write chapters without timestamps from a real transcript.
- Never label a chapter `Intro`, `Part 1` or `Outro`.
- Never exceed 60 characters on title B.
- Never move the landing-page link below the timestamps.
- Never upload, publish or post on the user's behalf — this ends with files for the user to paste.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `youtube-seo` from Illyism/seo-skills.
Vendor placements, paid tooling links and third-party MCP integrations from upstream are removed.

- Source: https://github.com/Illyism/seo-skills (path `content/youtube-seo/SKILL.md`)
- License: MIT, illyism.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
