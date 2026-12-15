<p align="center">
  <img src="assets/meltica-logo.svg#gh-light-mode-only" alt="Meltica" width="260">
  <img src="assets/meltica-logo-dark.svg#gh-dark-mode-only" alt="Meltica" width="260">
</p>

<p align="center">
  <strong>Built by the team behind <a href="https://meltica.ai">Meltica</a></strong> — an AI promo-video platform for products, apps and local businesses.
  <br>Never wonder what to post again: turn an idea or a reference into a short-video plan you can review and publish.
</p>

<p align="center">
  <a href="https://meltica.ai/?utm_source=github&utm_medium=agent-video-skills&utm_campaign=repo-cta"><strong>Try Meltica →</strong></a>
  &nbsp;·&nbsp; <a href="MELTICA.md">Read the product story</a>
  &nbsp;·&nbsp; <a href="#skills">Copy the skills</a>
</p>

<p align="center">
  <a href="https://meltica.ai/?utm_source=github&utm_medium=agent-video-skills&utm_campaign=repo-links">Website</a>
  · <a href="https://meltica.ai/blog?utm_source=github&utm_medium=agent-video-skills&utm_campaign=repo-links">Blog</a>
  · <a href="https://x.com/Meltica_felo">X</a>
</p>

---

# Agent Video Skills

A curated collection of **Agent Skills (SKILL.md)** for AI video creation — from prompting and generation to editing, subtitles and programmatic motion graphics.

> **About Meltica** — This collection is brought to you by the team behind [Meltica](https://meltica.ai), an AI promo-video platform for product brands, App & SaaS teams and local businesses. Turn an idea or a reference video into a short-video plan you can review and publish. [Learn more →](MELTICA.md)

> **License:** MIT. Every skill in this repo is an original, rewritten adaptation **inspired by** an upstream MIT-licensed project. Inspiration, author and source URL are credited in each skill's `SKILL.md` (see [Credits](#credits)). No upstream source files are copied verbatim.

## What is an Agent Skill?

An Agent Skill is a folder with a `SKILL.md` file that teaches a coding agent how to perform one kind of task. Compatible agents (Claude Code, Codex, Cursor, WorkBuddy and others following the open Agent Skills format) auto-discover these files from a skills directory and load them when a request matches the description.

## Install

Install the whole collection as a plugin marketplace:

```bash
# in Claude Code
/plugin marketplace add <owner>/agent-video-skills
/plugin install agent-video-skills
```

Or copy individual skills into your agent's skills directory:

```bash
# Claude Code — all projects
cp -r skills/<skill-name> ~/.claude/skills/

# Claude Code — one project
cp -r skills/<skill-name> .claude/skills/

# Codex
cp -r skills/<skill-name> .agents/skills/
```

> **Note:** the `owner` field in `.claude-plugin/marketplace.json` and the `<owner>` placeholder in the install command above are intentionally kept neutral. Fill them in only if the marketplace is published under a named account.

## Skills

46 skills across seven stages of the video workflow. Each link opens the full SKILL.md.

### Plan & prompt

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`video-prompt-studio`](skills/video-prompt-studio) | Turns an idea into a structured JSON video prompt — scene, characters, camera, dialogue, audio — with optional reference-image binding | you have a rough idea and need a model-ready prompt before generating |
| [`cinematic-shot-list`](skills/cinematic-shot-list) | Directs a piece as director and previs supervisor: subtext, beat sheet, shot list with coverage and cut geometry, keyframes, motion prompts, and a cost-laddered repair path | you need the camera decided — shots, blocking, continuity — before a model is asked for anything |
| [`viral-video-breakdown`](skills/viral-video-breakdown) | Tears a video down to a shot-level table, section map by job, the mechanism that carries it, a reusable template with fillable variables, batch variants and a JSON brief — plus explicit limits on what may not be copied | an existing video or ad works and you need to reproduce the method without copying the expression |
| [`video-understanding`](skills/video-understanding) | Builds a scene-level index of a video: cut points, ASR transcript, per-scene visual observations, silence windows, a fused timeline and a writing brief | you need to recap, summarize or index a long video from real facts |
| [`ugc-ad-scripts`](skills/ugc-ad-scripts) | Writes phone-filmable UGC ad scripts with hook, body, CTA, 3–5 hook variants, delivery notes and disclosure lines | you need a creator-style vertical ad script that is ready to film |
| [`product-video-hooks`](skills/product-video-hooks) | Writes product-video openings as three agreeing layers — first frame, spoken line and text overlay — matched to buyer awareness and claim rules | you need the first 2–3 seconds of a TikTok, Reels or Meta product video |

### Generate

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`openrouter-video-gen`](skills/openrouter-video-gen) | Generates short clips via an async video API — cheapest suitable model first, one clip at a time, cost reported after each | you want a quick meme, promo or social clip from a prompt or a start image |
| [`seedance-video`](skills/seedance-video) | Plans multi-shot videos, writes Seedance prompts, quotes credits, renders cheap drafts and chains shots from the previous last frame | you want a multi-shot story, ad or explainer with staged approval before spend |
| [`text-to-video`](skills/text-to-video) | Conversational text-to-video with a draft → edit → export loop over a hosted backend | you want to refine a video through follow-up messages instead of one-shot generation |
| [`audiogram`](skills/audiogram) | Turns podcast or voice audio into a captioned waveform video — cover art, per-word captions, safe-area aware — at 9:16, 1:1 or 16:9 | you have audio and no footage, and need something a muted feed will still watch |
| [`product-photo-to-video`](skills/product-photo-to-video) | Splits one flat product photo into 3–6 depth planes, assigns Z and motion per plane, and renders a 60fps parallax loop whose seam matches — rigid planes, no AI morphing | you have a single product still and need motion for a hero, listing or store slot |

### Avatars & lip sync

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`ai-avatar`](skills/ai-avatar) | Trains a consented digital twin or photo avatar and speaks lines in a cloned voice, judged mouth-to-mouth against real footage | the person on screen should be a specific person saying words they never recorded |
| [`lipsync`](skills/lipsync) | Drives a face's mouth from an audio track — portrait + audio, video + audio, or generate-and-sync from a script | you need to sync lips to a voice or dub a line onto existing footage |

### Programmatic video

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`motion-graphics-video`](skills/motion-graphics-video) | Directs then renders a motion-graphics MP4 from HTML/CSS/SVG with Chromium and ffmpeg, with optional synthesized effects | you want a directed explainer, launch film or kinetic-typography piece with no live action |
| [`remotion-video`](skills/remotion-video) | Builds a product or brand video in React + Remotion, from an approved brief and storyboard to a rendered MP4 | you want a repeatable, code-built promo or product demo |
| [`remotion-best-practices`](skills/remotion-best-practices) | Routes to the precise Remotion rule for animation, timing, captions, audio, charts, 3D and more | you are writing or debugging Remotion code and need the correct API pattern |
| [`kinetic-typography`](skills/kinetic-typography) | Animates type that still reads — mask-up, blur-in, clip wipes, per-character stagger, variable-font weight, text on a path — across CSS, GSAP, Framer Motion and Remotion, delivered as one HTML file with a freeze harness | a headline, title card or lyric line has to move, and cheap timing would ruin it |

### End-to-end production

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`ai-video-production`](skills/ai-video-production) | Full narrated-explainer and music-video pipeline: script, storyboard with decision log, TTS + ASR check, VO-driven timing, Remotion graphics, publish | a solo creator is producing a finished explainer, tutorial or music video |
| [`product-launch-video`](skills/product-launch-video) | Produces a 15–30s launch video in Remotion — real UI copy only, product on screen within 3s, four independent review passes, per-platform deliverable pack | a feature or product is shipping and needs a social-ready clip for X, LinkedIn, Shorts or a landing page |
| [`article-to-video`](skills/article-to-video) | Turns a web article into a 1920×1080 Remotion explainer: harvests figures, captions and design tokens, mines the buried point, commits a reviewable `storyboard.json`, subsets CJK fonts locally — plus a 口播 mode that re-times the cut to speech | an article, blog post or changelog should become an explainer video or a recordable narration script |

### Edit, captions & delivery

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`ffmpeg-video-edit`](skills/ffmpeg-video-edit) | 40+ local FFmpeg tools with a machine-readable contract and verified output: cut, join, reframe, speed, captions, loudness, HDR→SDR, exports | you need reliable, local, verifiable editing without an API key |
| [`ai-video-editor`](skills/ai-video-editor) | Natural-language ffmpeg + yt-dlp editing: trim, merge, silence, shorts, subtitles and YouTube clips | you want quick command-level edits, including from a YouTube URL |
| [`video-subtitle`](skills/video-subtitle) | Extracts, transcribes, translates, burns and visually edits subtitles using Whisper + ffmpeg, including bilingual output | you need to add, translate or burn subtitles, or review them in a visual editor |
| [`video-localization`](skills/video-localization) | Ships one approved master in many languages: dubbing, per-market captions and translated text baked into images, all from the master | you are localizing a video or ad into multiple markets |
| [`watch-video`](skills/watch-video) | Downloads a video, extracts timestamped frames and a transcript, then reads both so the agent can answer about its contents | you share a video/reel URL and ask what is in it, what was said, or to find a moment |
| [`thumbnail-video`](skills/thumbnail-video) | Generates distinct 1280×720 thumbnail variants from video frames with HTML/CSS-rendered caption text for A/B testing | you need YouTube thumbnails or a video cover with readable title text |
| [`video-enhance`](skills/video-enhance) | Repairs and finishing-passes existing footage — upscale, denoise, deblur, stabilize, interpolate, restore — with model choice by problem and async API lifecycle | a clip is soft, noisy, low-res or flickery and needs enhancement before delivery |
| [`video-to-shorts`](skills/video-to-shorts) | Turns a podcast, interview, talk or stream into vertical shorts: timestamped transcript, candidate scoring, new hook, captions and 1080×1920 delivery | you want to repurpose one long video into self-contained shorts for TikTok, Reels or Shorts |
| [`video-clip-extractor`](skills/video-clip-extractor) | Finds highlight moments in long videos or livestreams and packages them with titles, covers, subtitles and source timestamps | you want shareable highlight clips from a Bilibili/YouTube URL or a local recording |
| [`sound-design`](skills/sound-design) | Reads a script or edit moment by moment, chooses fitting sound layers, then generates WAV/48 kHz assets via API or local synthesis | you need music, SFX, transitions, ambience or UI sounds planned and produced for specific moments |
| [`cut-point-finder`](skills/cut-point-finder) | Measures the signals master editors cut on — blink, line end, motion peak, inevitable exit — and returns frame-exact candidates with the evidence and a marker file | you are trimming a performance and need to know which frame, not roughly where |
| [`split-edit-builder`](skills/split-edit-builder) | Turns hard dialogue cuts into J-cuts and L-cuts with room-tone fill, and writes a CMX3600 EDL with separate picture and sound events | a conversation cut line by line feels stiff and needs sound overlaps |
| [`beat-snap-reeditor`](skills/beat-snap-reeditor) | Moves every cut of a finished edit onto the music grid using speed changes within ±8%, trims or single-frame holds, keeping order and story intact | the montage is almost on the beat and the miss is audible but hard to name |
| [`match-cut-finder`](skills/match-cut-finder) | Scores every frame pair across a clip folder on shape, colour, position, size and motion continuity, then renders the chosen pair as a cut, whip or blend | you need a transition that joins two different shots through something they share |
| [`grade-critic`](skills/grade-critic) | Reads the grade like scopes: black and white points, clipping, neutral cast in Lab, skin hue against the vectorscope line, and set consistency across shots | footage looks off or a batch from several cameras does not match, and "warmer" is not an answer |
| [`film-lab`](skills/film-lab) | Emulates a negative, a print and a gauge with tone curves, crosstalk, halation, bloom and density grain, then exports the colour-only stage as a `.cube` LUT | you want a film look built from the physics rather than a filter preset |
| [`talking-head-edit`](skills/talking-head-edit) | Cuts ums, false starts and retakes from a word-level transcript, rebuilds the transcript against the new timeline, then places every full-screen visual and sound effect on the exact spoken word | you recorded yourself and need the ums gone plus visuals that land on the right syllable |
| [`video-recap`](skills/video-recap) | Cuts a recap from long footage on one `timeline.json`: confirmed aspect gate, contact-sheet review, voice-over measured and never sped up, −14 LUFS render and deterministic physical checks with review hints | you need a 30–240s narrated recap or 解说 built from longer source footage |

### Record, verify & publish

| Skill | What it does | Use it when… |
| --- | --- | --- |
| [`demo-recording`](skills/demo-recording) | Records a scripted browser flow with Playwright and a synthetic cursor, assembles an MP4, and defines the only check that matters: read the click-moment screenshot | you need a clean demo, tutorial or PR walkthrough video of a real product flow |
| [`video-qc-gate`](skills/video-qc-gate) | Measures a rendered master with ffmpeg — exact size, hook sound and motion, frozen runs, dead air, black frames, logo presence — and builds a contact sheet with platform safe zones for the eye checks | you are about to publish and want a pass/fail gate instead of a guess |
| [`retention-oracle`](skills/retention-oracle) | Scores pre-publish retention risk from hook timing, shot length, dead stretches, words on screen, UI-zone text, loudness and beat alignment, then returns timestamped fixes by impact | a short video is finished and you want to know where viewers will swipe away before they do |
| [`app-store-assets`](skills/app-store-assets) | Validates App Store screenshots, previews, icon and metadata against exact sizes, 15–30s / ≤30fps video rules, keyword byte limits and guidelines 2.3.x, 4.1, 5.2 | an app page or preview is heading to submission, or has already been rejected |
| [`app-preview-video`](skills/app-preview-video) | Makes the store preview: hook by 2.5s, product in use by 5s, screen captures only, exported inside 886×1920 / ≤30fps / 10–12 Mbps with a matching loop seam | you need the preview file itself, not a review of one |
| [`delivery-fit`](skills/delivery-fit) | Solves the bitrate for a target file size, drops resolution before starving the encoder, encodes two-pass, then reports the VMAF you actually got | a file is too big for WeChat, Discord, email or an upload field and "lower the bitrate" is not an answer |
| [`video-seo`](skills/video-seo) | Writes two character-counted titles, a Key Moments description with searchable chapter labels, launch copy, and a `VideoObject` embed with `Clip` parts for the matching page | a video exists and has to rank in search rather than only play in a feed |
| [`ad-compliance-check`](skills/ad-compliance-check) | Audits a finished AI ad against claim, disclosure, synthetic-performer, staged-realism and platform-policy rules, returning BLOCK / FIX / WARN with timestamps and rewrites | an AI-made ad, UGC clip or testimonial is about to run and rejection risk is unknown |

## Credits

All upstream projects are MIT-licensed. Full license texts and copyright notices are preserved in each source repository; this project credits them as the inspiration for independently rewritten skills.

| Skill | Source project | Author | License |
| --- | --- | --- | --- |
| video-prompt-studio | [Citrus-bit/Anaxa — video-generation](https://github.com/Citrus-bit/Anaxa/tree/HEAD/skills/public/video-generation) | Bytedance / DeerFlow / MedrixFlow Authors | MIT |
| video-understanding | [zenstory-ai/video-recap-skills — video-understanding](https://github.com/zenstory-ai/video-recap-skills/tree/HEAD/skills/video-understanding) | PiteChen | MIT |
| openrouter-video-gen | [alextitonis/fly.ai — video-gen](https://github.com/alextitonis/fly.ai/tree/main/.claude/skills/video-gen) | alextitonis | MIT |
| seedance-video | [AiuniVid/seedance-video-skill](https://github.com/AiuniVid/seedance-video-skill) | AiuniVid | MIT |
| text-to-video | [LeoYeAI/agent-master-skills — text-to-video-generator](https://github.com/LeoYeAI/agent-master-skills) | LeoYeAI | MIT |
| motion-graphics-video | [farhan-syah/motion-video-skill](https://github.com/farhan-syah/motion-video-skill) | farhan-syah | MIT |
| remotion-video | [LeoYeAI/agent-master-skills — remotion-video-generator](https://github.com/LeoYeAI/agent-master-skills) | LeoYeAI | MIT |
| remotion-best-practices | [Karanjot786/agent-skills-cli — remotion-best-practices](https://github.com/Karanjot786/agent-skills-cli) | Karanjot786 | MIT |
| ai-video-production | [Catnip202X/ai-video-production](https://github.com/Catnip202X/ai-video-production) | Catnip202X | MIT |
| ffmpeg-video-edit | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | kajisho5 | MIT |
| video-subtitle | [Crazy-MT/video-subtitle](https://github.com/Crazy-MT/video-subtitle) | Crazy-MT | MIT |
| ai-video-editor | [shahafg1/ai-video-editor](https://github.com/shahafg1/ai-video-editor) | shahafg1 | MIT |
| ai-avatar | [MengTo/Skills — create-ai-avatar](https://github.com/MengTo/Skills/tree/main/agent-skills/media/create-ai-avatar) | Meng To | MIT |
| lipsync | [genmedia-labs/skills — lipsync](https://github.com/genmedia-labs/skills/tree/main/lipsync) + [layerai/skills — layer-talking-characters](https://github.com/layerai/skills) | genmedia-labs / Layer AI | MIT |
| video-localization | [layerai/skills — layer-localization](https://github.com/layerai/skills/tree/main/plugins/layer/skills/layer-localization) + [elevenlabs/skills — dubbing](https://github.com/elevenlabs/skills/tree/main/dubbing) | Layer AI / ElevenLabs | MIT |
| watch-video | [ryankolean/summit-claude-skills — watch-video](https://github.com/ryankolean/summit-claude-skills/tree/main/skills/watch-video) | Summit Software Solutions LLC | MIT |
| thumbnail-video | [smitmartijn/claude-skills — thumbnail-video](https://github.com/smitmartijn/claude-skills/tree/HEAD/thumbnail-video) | Martijn Smit | MIT |
| video-enhance | [calesthio/generative-media-skills — topaz-video-enhancement](https://github.com/calesthio/generative-media-skills/tree/main/skills/providers/video-enhancement/topaz-video-enhancement) | generative-media-skills contributors | MIT |
| video-to-shorts | [social-media-skills — video-to-shorts-skill](https://github.com/social-media-skills/video-to-shorts-skill), [Jakeschincariol/youtube-agent-skill — yt-shorts](https://github.com/Jakeschincariol/youtube-agent-skill/tree/main/skills/yt-shorts), [Melvynx/video-agent-skills — clips](https://github.com/Melvynx/video-agent-skills/tree/main/skills/clips) | social-media-skills / Jakeschincariol / Melvynx | MIT |
| sound-design | [dodoxtech/sonic-skill — sound-generation](https://github.com/dodoxtech/sonic-skill/tree/main/skills/sound-generation) | dodoxtech | MIT |
| video-clip-extractor | [linzzzzzz/openclip — video-clip-extractor](https://github.com/linzzzzzz/openclip/tree/main/.claude/skills/video-clip-extractor) | OpenClip Contributors | MIT |
| ugc-ad-scripts | [mbfinotti/advertising-skills — ugc-ad-scripts](https://github.com/mbfinotti/advertising-skills/tree/HEAD/skills/ugc-ad-scripts) | Nativa Labs | MIT |
| product-video-hooks | [vargHQ/skills — product-video-hooks](https://github.com/vargHQ/skills/tree/main/product-video-hooks) | vargai Inc. | MIT |
| cinematic-shot-list | [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | wangzhang-wu | MIT |
| audiogram | [glebis/claude-skills — audiogram](https://github.com/glebis/claude-skills/tree/main/audiogram) | glebis | MIT |
| product-launch-video | [EveryInc/product-launch-video](https://github.com/EveryInc/product-launch-video) | Every Inc. | MIT |
| demo-recording | [yanchen184/browser-record](https://github.com/yanchen184/browser-record) + [david-crespo/dotfiles — demo-video](https://github.com/david-crespo/dotfiles) | Yanchen / david-crespo | MIT |
| video-qc-gate | [gooseworks-ai/goose-skills — review-finished-ad](https://github.com/gooseworks-ai/goose-skills/tree/main/skills/video/review-finished-ad) | gooseworks-ai contributors | MIT |
| video-seo | [Illyism/seo-skills — youtube-seo](https://github.com/Illyism/seo-skills/tree/main/content/youtube-seo) | illyism | MIT |
| ad-compliance-check | [vargHQ/skills — ai-ad-compliance-check](https://github.com/vargHQ/skills/tree/main/ai-ad-compliance-check) | vargHQ | MIT |
| retention-oracle | [qiyascc/ai-skills — retention-oracle](https://github.com/qiyascc/ai-skills/tree/main/skills/retention-oracle) | Qiyas CC | MIT |
| grade-critic | [qiyascc/ai-skills — grade-critic](https://github.com/qiyascc/ai-skills/tree/main/skills/grade-critic) | Qiyas CC | MIT |
| film-lab | [qiyascc/ai-skills — film-lab](https://github.com/qiyascc/ai-skills/tree/main/skills/film-lab) | Qiyas CC | MIT |
| beat-snap-reeditor | [qiyascc/ai-skills — beat-snap-reeditor](https://github.com/qiyascc/ai-skills/tree/main/skills/beat-snap-reeditor) | Qiyas CC | MIT |
| cut-point-finder | [qiyascc/ai-skills — cut-point-finder](https://github.com/qiyascc/ai-skills/tree/main/skills/cut-point-finder) | Qiyas CC | MIT |
| match-cut-finder | [qiyascc/ai-skills — match-cut-finder](https://github.com/qiyascc/ai-skills/tree/main/skills/match-cut-finder) | Qiyas CC | MIT |
| split-edit-builder | [qiyascc/ai-skills — split-edit-builder](https://github.com/qiyascc/ai-skills/tree/main/skills/split-edit-builder) | Qiyas CC | MIT |
| app-store-assets | [SoldergG/app-store-assets-skill](https://github.com/SoldergG/app-store-assets-skill) | SoldergG | MIT |
| viral-video-breakdown | [sharon-laicc/viral-video-decomposer](https://github.com/sharon-laicc/viral-video-decomposer) | sharon-laicc | MIT |
| product-photo-to-video | [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | maobao-ai | MIT |
| talking-head-edit | [hassancs91/claude-youtube-editor](https://github.com/hassancs91/claude-youtube-editor) | Hassan | MIT |
| app-preview-video | [trunghaiy/appshot](https://github.com/trunghaiy/appshot) | trunghaiy | MIT |
| delivery-fit | [YKLovePython/halfsize](https://github.com/YKLovePython/halfsize) | YKLovePython | MIT |
| kinetic-typography | [iart-ai/kinetic-typography-skills — kinetic-typography](https://github.com/iart-ai/kinetic-typography-skills/tree/HEAD/skills/kinetic-typography) | iart.ai | MIT |
| video-recap | [zenstory-ai/video-recap-skills — video-recap](https://github.com/zenstory-ai/video-recap-skills/tree/HEAD/skills/video-recap) | PiteChen | MIT |
| article-to-video | [cclank/lanshu-html2video-skill](https://github.com/cclank/lanshu-html2video-skill) | cclank | MIT |

See each skill's `SKILL.md` → **Inspiration & credit** section for details.

## Disclaimer

These skills are instruction sets for coding agents, not turnkey video renderers. Many call third-party APIs or require local tools (FFmpeg, Python, Node). Check each skill's prerequisites, and review third-party skill source before installing. Costs incurred through third-party APIs are the user's responsibility; skills that spend credits must quote and ask for approval first.
