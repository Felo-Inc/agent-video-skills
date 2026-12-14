---
name: cut-point-finder
description: >-
  Answer "where exactly do I cut?" with measured candidates instead of scrubbing: two frames before a
  blink, at the end of a spoken line, on the motion peak, at the frame where an exit becomes
  inevitable. Returns frame-exact timecodes with the evidence for each, plus a marker file for the
  timeline. Use when trimming a performance, choosing an out-point between takes, building a dialogue
  edit, or when asked "is this cut early or late". Local only: ffmpeg, OpenCV, numpy, Pillow.
---

# Cut point finder

"Where exactly do I cut" is the oldest question in the cutting room. Masters answer it from a handful
of repeatable signals. This skill measures those signals and proposes frames **with the reason
attached**, so the editor decides faster and can see why.

## The craft behind the signals

- **The blink** (Walter Murch). A blink is the mind's own cut: the moment one thought ends. In
  character, the right cut usually falls one or two frames *before* the blink — occasionally just
  after, for drama.
- **End of the line.** A pause after a sentence is a finished thought. Cutting into the pause reads
  natural; cutting inside a word reads wrong.
- **The inevitable exit** (Murch). Do not wait until the door has closed or the body has left frame.
  Cut at the frame where the exit becomes certain.
- **Cut in movement** (Edward Dmytryk). Motion hides the join and carries the eye across it.
- **Cut long when unsure** (Dmytryk). Pick the later frame; you can always trim in.
- **Dynamic trim.** Play the shot at speed and hit the cut on the fly; the frame you hit twice is
  usually the right one. Tool candidates are the starting points for that test, not the answer.

## Measure

```bash
# line ends and pauses
ffmpeg -i clip.mp4 -af silencedetect=noise=-32dB:d=0.18 -f null - 2>&1 | grep silence_

# motion energy per frame (peaks are your movement cuts)
ffmpeg -i clip.mp4 -vf "tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG" \
  -f null - 2>&1 | grep YAVG | head -40
```

```python
import cv2
eyes = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_eye.xml")
face = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
cap = cv2.VideoCapture("clip.mp4"); prev_n = 1; 
while True:
    ok, f = cap.read()
    if not ok: break
    g = cv2.cvtColor(f, cv2.COLOR_BGR2GRAY)
    has_face = len(face.detectMultiScale(g, 1.1, 5)) > 0
    n = len(eyes.detectMultiScale(g, 1.1, 5))
    if has_face and n == 0 and prev_n > 0:
        print("blink candidate at frame", int(cap.get(cv2.CAP_PROP_POS_FRAMES)))
    prev_n = n
```

Eye cascades are a proxy, not a measurement of performance: they fire on glasses, on looking down, and
on motion blur. That is exactly why the report hands the candidate to an editor rather than declaring
a cut.

## Report

Ask one question first: is this an **out-point** leaving clip A, or an **in-point** entering clip B?
Default to out-points — that is what people mean.

Per clip, give the best two or three candidates in timecode with the evidence, and say when several
signals agree:

```
A001 out-points
78  (00:00:03:06)  2 frames before the blink, 3 frames after the line ends   <- strongest
84  (00:00:03:12)  motion peak, hand leaves frame - use if you want the exit
91  (00:00:03:19)  end of line only, no blink detected (face turned away)
```

Also hand over the candidates as data:

```csv
clip,frame,timecode,type,reason
A001,78,00:00:03:06,blink,2 frames before blink + line end
A001,84,00:00:03:12,action,motion peak
```

and, when the timeline needs markers, a marker list in the import format your NLE accepts (Resolve
reads marker entries from an EDL; Premiere reads a CSV cue sheet). State which importer you targeted —
versions differ, so verify once rather than promising a menu path.

## Rules

- **The tool proposes, the editor decides.** A perfect blink cut in the wrong emotional moment is still wrong.
- Never claim the tool knows the right frame. Name the evidence and let the user overrule the reasoning.
- Say when blink detection had nothing to work with: no frontal face means the report falls back to
  sound and motion, and should admit it.
- Never propose a cut inside a word, and never past the clip's real end.
- One frame of doubt: propose the later frame.
- Nothing here renders or uploads; this skill produces candidates and marker files.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `cut-point-finder` from
qiyascc/ai-skills. Upstream's `scripts/cutpoint.py` and its Resolve marker writer are external and not
bundled; the craft notes and the measurement sketches above stand on their own.

- Source: https://github.com/qiyascc/ai-skills (path `skills/cut-point-finder`)
- License: MIT, Qiyas CC.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
