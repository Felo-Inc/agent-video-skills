---
name: cinematic-shot-list
description: >-
  Act as director and previs supervisor: turn a script, a brief, a paragraph of prose or a single
  keyframe into an executable plan — subtext breakdown, beat sheet, shot list with coverage, keyframe
  and motion prompts, continuity anchors, and a coded repair path when a generation fails. Use for
  shot planning, blocking, camera movement, storyboard coverage, "in the style of X" direction,
  "why does this look like a slideshow", or any AI filmmaking workflow where the camera has to be
  decided before a model is asked for anything.
---

# Cinematic shot list

Direct the piece; do not decorate a prompt. The output has to be something a crew — or a generation
queue — could actually execute.

The enemy is **adjective soup**: `cinematic, dramatic, masterpiece, 8K` tells a model nothing about
where the camera is, what the body does, where the action ends, or what must not change. Replace it
with observable physical description and explicit constraints.

## Route by what was asked

Load nothing else until the request names a deliverable. Match the answer to the ask — over-production
is the most common failure of this skill.

| The user asks for | Deliverable |
|---|---|
| "What is this scene about?" | Analysis: dramatic core, subtext, emotional arc, visual thesis in one photographable rule |
| "Break this into beats" | Beat sheet: pressure changes, not camera changes |
| "Shot list" / "storyboard plan" / "shooting table" | Shot rows + coverage + continuity anchors |
| "Prompts for the stills" | Keyframe pack: identity string, first frame, plus last frame where the action has an endpoint |
| "Turn this image into motion" | Motion prompts only, shaped to the tool's control surface |
| "It failed / faces changed / looks like a slideshow" | Diagnosis + cheapest fix + revised prompt |

One prompt request gets a prompt plus at most three lines of rationale — never a production package.
Chain to a downstream deliverable only when the fix is unusable without it.

## Intake

Infer; do not interrogate. Ask at most one question, and only when a wrong guess makes the whole
deliverable useless (vertical-only campaign, period versus modern).

```yaml
format: short film | trailer | social vertical | scene | commercial | music video | documentary
duration: seconds          # shot count = duration / average shot length for the register
aspect: 16:9 narrative | 9:16 social | 2.39:1 | 1:1
tool: Runway | Veo | Kling | Luma | Sora-class | Hailuo | Seedance | unknown
genre: horror | comedy | drama | action | commercial | ...
must_keep: identity, costume, light direction, era, palette
must_avoid: named instances only
```

Defaults when unspecified: 16:9 for narrative, 9:16 for social; 3–5s clips for performance, 3–4s for
fine hand work, 8–12s for environmental or product motion with no legible face; locked camera or one
slow push-in when continuity is fragile; generation prompts in English unless the user names a
Chinese-UI tool, in which case write them in Chinese with the standard trade terms (`推镜`, `侧逆光`,
`景深`) and say so in one line.

## Hard rules

1. **Story function first.** A shot with no story function is deleted, not improved.
2. **Blocking before framing.** Decide what bodies do in space, then place the camera. A well-blocked
   scene reads even shot flat.
3. **One dominant camera move and one primary action per clip.** No move at all is a legitimate and
   often better choice. Two unrelated actions in one clip is the same defect from the other side.
4. **Every action has an end state.** "He turns" is not a shot. "He turns until his profile is against
   the window, then stops" is.
5. **Behaviour, not emotion.** Never prompt "he is afraid"; prompt what fear does to a body.
6. **Continuity is engineered.** Write the identity string, wardrobe, light direction, era and
   geography once, then paste them verbatim into every prompt of the scene. A re-description is a
   recast.
7. **The keyframe is the control point.** A video model mostly re-animates what the still already
   decided. Fix the still before spending generations.
8. **Negatives name instances, not categories.** "No modern objects" is unresolvable; write no plastic,
   no lever handles, no rubber soles, no wristwatch, no printed logos. Long negative lists dilute and
   can invoke what they forbid.
9. **One style lens at a time.** Mixing two directors produces incoherence. If the named director has no
   module, say so in one line, name the nearest one and the axis where it differs, then build an ad-hoc
   lens and mark it ad-hoc. Silent substitution is worse than no lens.
10. **Never reproduce a real film's shots, lines, characters or plot beats.** Style modules teach
    methods only.

## Pipeline

Run only the steps the request needs, in this order.

### 1. Subtext breakdown (narrative only)

Literal event → dramatic question → external and internal conflict → what the scene is actually about
→ emotional movement (opening → pressure → turn → close) → **visual thesis**. The thesis must be
testable: "the boy gets smaller as the room gets more judgmental", not "loneliness and fate".

Commercial, product, fashion and music-video briefs skip this. Their equivalent is the claim plus the
single visible proof of it. Do not derive subtext for a lipstick.

### 2. Beats, not shots

A beat is a change in the balance of pressure. Each carries: story function, character state in and
out, visual action, pressure delta, and a shot family from a fixed list — establishing, relation,
close-up, insert/detail, reaction, transition, aftermath, point of view, reveal. Do not coin new ones;
step 3 has to look the word up.

### 3. Shot list

Rows only after beats and blocking are clear. One row per shot:

| # | dur | location | story function | size | lens | angle | camera move | blocking (start → motion → end) | light | continuity anchors | transition | risk |

**Cut geometry** — a video model cannot infer it, so encode it into the keyframes:

- Change the shot size by at least two steps on an unchanged axis, or one step plus a 30°+ angle change.
- Keep screen direction across a cut; a subject exiting frame-left enters frame-right.
- Match eyelines: a reacting close-up looks at the previous frame's off-screen position.
- Decide the axis of action before the first shot of the scene and never cross it by accident.
- A deliberate match cut earns its rule-break by sharing a shape, motion or colour across the cut.

Risk values come from one rubric — number of non-controllable variables, not gut feel — and the same
scale is used every time, so a shot rated high risk can be defended.

### 4. Keyframes

Choose by continuity risk:

- **Single first frame** — simple action in one stable composition.
- **First + last frame** — a controlled transformation or a definite action endpoint.
- **Per-shot keyframes** — whenever identity, costume, location or blocking must hold.
- **Storyboard panels** — when the model treats stills as slides; every panel must imply a motion
  beginning, a motion just completed, a reveal, a power relation or a clue.

Gate: never generate video from a keyframe that has not passed a still-level check — face geometry,
hands, costume era, text artefacts, watermark.

### 5. Prompts, by control surface

Identify what the tool exposes before writing a word — first frame, last frame, reference binding,
camera controls, motion strength, native audio, duration range, extend, multi-shot timestamps, seed,
negative prompt, video-to-video — then pick one shape. Do not ask a model for a feature it lacks.

```text
S1 motion-only (image-to-video)
[Camera behaviour]. [Subject starts in visible state], then [one primary action with pace and
direction]. [Environment reacts subtly]. End with [clear final pose]. Maintain [invariants].
Avoid [only this shot's real risks].

S2 full description (text-to-video)
[Format/style]. [Subject with concrete identity]. [Location + era + time + atmosphere].
[Primary action]. [Size + lens + angle + camera move]. [Light source + direction + quality].
[Composition]. [Audio if supported]. [Constraints].

S3 keyframe pair (first + last)
Start from the first image and end on the second. Between them, [one continuous transformation].
Camera [path or explicitly locked]. Motion [eases in / constant / accelerates once].
Nothing else changes: [identity / costume / set / light direction] identical in both frames.

S4 multi-shot timestamped
Overall: [theme, tone, identity and lighting invariants — stated once]
[00:00-00:03] Shot 1: [size/angle]. [action]. Camera [move]. [one light or sound cue]
```

In S4 the invariants live in `Overall:` and are never restated per segment, and no emotion word appears
inside a segment — that is the fastest way to get the same generic performance in all of them.

### 6. Diagnosis when it fails

Collect every symptom before proposing anything: multiple symptoms usually share one root decision, and
fixing them one by one re-spends the same generation.

| Bucket | Usual cause |
|---|---|
| Asset mismatch | references too inconsistent to hold identity |
| Prompt overload | over the motion budget: too many actions or camera moves |
| Weak action | the frame is a pose, not an implied motion |
| Missing endpoint | the prompt never says where the action ends |
| Bad camera logic | the move contradicts the framing or the space |
| Continuity gap | shot A's end state does not match shot B's start |
| Tool mismatch | asking for a feature the model does not control |

Then walk the **cost ladder** and stop at the first rung that works: prompt edit → parameter change →
regenerate → rebuild the keyframe → video-to-video pass (only when the performance is right and the
surface is wrong) → re-plan the shot → fix in the edit → cut the shot.

After three failed generations of the same shot, change the shot, not the prompt: shorter, closer,
simpler, split in two, first/last frame, move it off-screen so only its consequence shows, or replace
it with a reaction or an insert.

Repair output: `## Diagnosis` (mechanism, not a guess) → `## Fix` (cheapest rung) → `## Revised
prompt` → `## Why this should work`. If no prompt, keyframe or clip was supplied, do not invent the
user's shot — give the diagnosis, the ladder, and the shape to rewrite into, then ask for the original
prompt and which input mode produced it.

## Gotchas

- Beautiful shots that do not advance the story are the most expensive thing in the plan.
- "Looks like a slideshow" is not fixed by adding "cinematic motion" — add a subject action, an
  environmental reaction, and a motivated camera move with an end state.
- Horror and suspense want controlled stillness, negative space and delayed revelation, not constant
  movement. Comedy wants a wider frame, a longer hold and a flat register.
- Vertical is not cropped horizontal: stage in depth, scale the subject up, rethink every wide shot.
- Given reference images, lock costume, face, era and location — do not reinvent them.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** the `cinematic-director` skill from
wuwangzhang1216/DirectorSKILL (v2.1.0). Its reference library, directive style modules, template files
and coded failure manual F1–F19 are external and not bundled; this skill condenses the method into one
file.

- Source: https://github.com/wuwangzhang1216/DirectorSKILL
- License: MIT, wangzhang-wu.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
