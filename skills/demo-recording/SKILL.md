---
name: demo-recording
description: >-
  Record a real browser session into a clean demo or tutorial video: script the flow with Playwright,
  inject a visible cursor with click ripples, capture at a steady frame rate, and assemble an MP4 with
  ffmpeg. Use when the user says "record a demo", "make a tutorial video", "record this flow",
  "screen record the site", "show the new feature", or wants a walkthrough of a UI change for a PR,
  changelog or docs page. Three capture modes are covered — scripted browser with a synthetic cursor,
  full-screen capture, and single-window capture — with the trade-offs stated up front.
---

# Demo recording

A demo video answers one question per beat: *what did the viewer just watch change?* Recording the
screen is the easy half. The hard half is the cursor — an invisible click teaches nothing, and a
reviewer who cannot see where the click landed assumes the edit cut it out.

## Pick the mode first

| | A full screen | B single window | **C scripted browser + synthetic cursor** |
|---|---|---|---|
| Real mouse cursor | yes | no | no (visual indicator) |
| Records while the window is covered | no | yes | yes — it does not use your screen at all |
| Clean frame, no desktop clutter | no | yes | yes |
| Viewer can see where the click landed | yes | no | yes, with a ripple |
| You can keep working while recording | no | yes | yes |
| Platform | macOS / Windows capture tooling | macOS | any OS |

**Default to C.** A tutorial wants a clean frame *and* a visible click, and C gives both while leaving
the user's desktop free. Use A only when the real cursor path itself is the subject, or when the thing
being demonstrated is not a browser.

Cursor physics worth knowing before promising the impossible: a single-window capture reads that
window's own backing store, and the cursor is a system layer drawn **above** all windows. Mode B
therefore cannot include a cursor — that is structural, not a missing feature.

## Mode C — scripted browser with synthetic cursor

### Preflight

```bash
node -e "require('playwright')" || npm i playwright   # in the skill's own folder, not the user's project
npx playwright install chromium
ffmpeg -version
```

Install into the skill folder so nothing pollutes the project being demonstrated. The upstream recorder
lives at `scripts/record.mjs`; copy its example scenario as the starting point, or write the two files
below yourself.

### Write the scenario

```js
export const pace = { cursorMove: 900, afterClick: 1400, readPause: 2200 };

export default async ({ goto, clickAt, scrollBy, type, pause }) => {
  await goto('https://example.com');
  await scrollBy(500);
  await clickAt('a[href="/docs/"]');
  await type('input[name=q]', 'search term');
  await pause();
};
```

- Borrow selectors from the repo's e2e tests — they are already stable.
- The pace numbers above are tuned for a tutorial: slow enough to follow, fast enough not to bore.
  `readPause` is what lets a viewer read the result before the next action.
- Log in first if the flow needs it; the page object is a real Playwright page, so cookies and auth
  works normally.
- Keep the demo to 5–8 beats and 30–60 seconds. One beat per behaviour, no repeats, no dead time.

### Record

```bash
node scripts/record.mjs ./my-demo.mjs --out ./demo.mp4 --verify --width 1280 --height 800
```

`--verify` writes a screenshot at the instant of every click. `--headless` works but renders type
worse — do not use it for a tutorial.

### Verify by eye, not by exit code

The synthetic cursor is an injected DOM node. Framework hydration can wipe it during navigation, and a
run that prints `OK duration=...` proves only that a file exists. **Open one of the click screenshots
and confirm the red dot sits on the target element.**

Sampling frames from the finished MP4 is the wrong check: a random timestamp often lands between two
cursor positions, so absence proves nothing. The click moment is the only frame that answers the
question.

If the cursor is missing in the screenshot, the recording is a false pass — fix the injection (init
script plus a post-navigation delay, re-injected before each action) and re-record. Do not ship it.

## Mode A — full-screen capture

Use when the real pointer trail matters or the app is not a browser.

```bash
# macOS, fixed duration
screencapture -v -V 10 ./out.mov
```

The window must stay in front, and the terminal needs Screen Recording permission — without it the
file is black. On Windows, capture with the OS game bar or ffmpeg `gdigrab`; on Linux, `ffmpeg -f
x11grab`. Record at 1280–1440 wide; a 4K screen downscaled to a phone feed makes every UI label
unreadable.

## Mode B — single window capture

```bash
screencapture -v -l $(osascript -e 'tell app "System Events" to id of window 1 of process "Google Chrome"') ./out.mov
```

Reads the window's backing store, so it records correctly while covered by other windows. Limits that
matter: no cursor; a window minimised to the dock stops updating; the window id changes every time the
window is recreated, so never hard-code it; switching to another window mid-recording is not captured.

## Assemble and deliver

The recorder already writes H.264. If you need to trim, retime or caption the result:

```bash
ffmpeg -i demo.mp4 -vf "trim=start=2:end=48,setpts=PTS-STARTPTS" -c:v libx264 -crf 18 \
  -c:a aac -movflags +faststart demo-trimmed.mp4
```

Then state what the viewer should see: resolution, duration, number of beats, and whether the click
screenshots were checked. Attach the file to the PR or docs page only on request — writing to a
repository is a separate decision from recording it.

## Gotchas

- `waitUntil: 'networkidle'` times out on most real sites because of long-lived connections. Use
  `domcontentloaded`, then wait for `load`.
- Inject the cursor into `document.body`, not `documentElement` — framework re-renders clear the latter
  more readily.
- Start the cursor in frame. If the scenario's first action is a scroll, an off-screen cursor makes the
  opening look broken.
- Flush the video by closing the browser **context**; closing the browser first loses the file.
- `ffmpeg -list_devices` exits non-zero by design (it treats the empty string as an input). Under
  `set -euo pipefail` that silently kills a wrapper script — isolate it with `|| true`.
- Recording a flow that spends money, sends email or mutates production data is not a demo. Point it at
  a staging account, or mock the endpoint.

## Inspiration & credit

This skill is an original, rewritten adaptation **inspired by** `browser-record` from
yanchen184/browser-record (MIT) and the Playwright-then-ffmpeg demo pattern in `demo-video` by
david-crespo. Upstream recorder scripts and shell wrappers are external and not bundled.

- Sources:
  - https://github.com/yanchen184/browser-record
  - https://github.com/david-crespo/dotfiles (skill `demo-video`)
- License: MIT.
- No upstream source files are copied verbatim.

---

## About this collection

This skill is part of [Agent Video Skills](https://github.com/Felo-Inc/agent-video-skills), an open collection from the team behind [Meltica](https://meltica.ai) — an AI promo-video platform for products, apps and local businesses. If you would rather use a finished workflow than assemble skills yourself, see [meltica.ai](https://meltica.ai) · [blog](https://meltica.ai/blog).
