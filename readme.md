# Awesome Video Automation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools for **programmatic, scriptable, and AI-driven video** — generate, edit, caption, and render videos from code instead of a timeline.

Every tool here is something a developer can drive from a script, a CLI, an API, or an agent — no manual dragging-and-dropping required. The focus is **real, working utility**: tools that build automated video pipelines, turn drafts into editable project files, generate clips from text, or batch-process footage at scale.

Star counts are live (via [shields.io](https://shields.io)) so you can gauge traction at a glance. Tools that are archived or unmaintained are clearly labelled — they're kept only where they're still widely referenced.

## Contents

- [CapCut / JianYing automation](#capcut--jianying-automation)
- [Programmatic video frameworks](#programmatic-video-frameworks)
- [AI video generation](#ai-video-generation)
- [FFmpeg wrappers & pipelines](#ffmpeg-wrappers--pipelines)
- [Captioning, subtitles & transcription](#captioning-subtitles--transcription)
- [Open-source NLEs & web editors](#open-source-nles--web-editors)
- [Contributing](#contributing)

## CapCut / JianYing automation

Tools that read and write CapCut / JianYing (剪映) `draft_content.json` / `draft_info.json` directly, so an editor opens the result and a human keeps frame-level control.

- [capcut-cli](https://github.com/renezander030/capcut-cli) ![stars](https://img.shields.io/github/stars/renezander030/capcut-cli?style=flat&label=%E2%98%85&color=2b3137) — The CapCut/JianYing CLI any LLM agent can drive: **zero dependencies, no server**, both namespaces in one binary. JSON in, JSON out — inspect drafts, build from scratch, add media, caption with whisper, translate to N languages, cut long-form to shorts. `TypeScript`
- [VectCutAPI](https://github.com/sun-guannan/VectCutAPI) ![stars](https://img.shields.io/github/stars/sun-guannan/VectCutAPI?style=flat&label=%E2%98%85&color=2b3137) — HTTP API + MCP server that builds CapCut/JianYing draft folders programmatically, with AI-assistant integration (formerly `CapCutAPI`). `Python`
- [pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft) ![stars](https://img.shields.io/github/stars/GuanYixuan/pyJianYingDraft?style=flat&label=%E2%98%85&color=2b3137) — Lightweight Python library to generate and export JianYing (剪映) drafts for automated edit/remix pipelines. `Python`
- [pyCapCut](https://github.com/GuanYixuan/pyCapCut) ![stars](https://img.shields.io/github/stars/GuanYixuan/pyCapCut?style=flat&label=%E2%98%85&color=2b3137) — The CapCut-targeted sibling of pyJianYingDraft; generates and exports CapCut drafts from Python. `Python`
- [capcut-mate](https://github.com/Hommy-master/capcut-mate) ![stars](https://img.shields.io/github/stars/Hommy-master/capcut-mate?style=flat&label=%E2%98%85&color=2b3137) — FastAPI CapCut/JianYing draft automation toolkit; pairs with Coze/n8n and cloud render. `Python`
- [capcut-srt-export](https://github.com/vogelcodes/capcut-srt-export) ![stars](https://img.shields.io/github/stars/vogelcodes/capcut-srt-export?style=flat&label=%E2%98%85&color=2b3137) — Node script that extracts SRT/TXT subtitles from a CapCut project draft. `JavaScript`
- [capcut-ai-editor](https://github.com/mrbuslov/capcut-ai-editor) ![stars](https://img.shields.io/github/stars/mrbuslov/capcut-ai-editor?style=flat&label=%E2%98%85&color=2b3137) — AI MCP server for talking-head video: removes pauses, dedupes takes, captions, and exports to CapCut. `Python`
- [capcut-subtitle-json-to-srt](https://github.com/n8tbyte/capcut-subtitle-json-to-srt) ![stars](https://img.shields.io/github/stars/n8tbyte/capcut-subtitle-json-to-srt?style=flat&label=%E2%98%85&color=2b3137) — CLI that extracts subtitles from a CapCut desktop draft into a standard `.srt`. *(Low recent activity.)* `Go`

## Programmatic video frameworks

Code-first frameworks where the timeline *is* the source code.

- [Remotion](https://github.com/remotion-dev/remotion) ![stars](https://img.shields.io/github/stars/remotion-dev/remotion?style=flat&label=%E2%98%85&color=2b3137) — Make videos programmatically with React; renders to MP4/WebM, server-side rendering + a `<Player>` component. `TypeScript`
- [Revideo](https://github.com/redotvideo/revideo) ![stars](https://img.shields.io/github/stars/redotvideo/revideo?style=flat&label=%E2%98%85&color=2b3137) — A Motion Canvas fork turned into a library: rendering API, templates, and automated pipelines. `TypeScript`
- [Motion Canvas](https://github.com/motion-canvas/motion-canvas) ![stars](https://img.shields.io/github/stars/motion-canvas/motion-canvas?style=flat&label=%E2%98%85&color=2b3137) — Code-driven animation framework (generator functions, tweening) for explanatory videos. `TypeScript`
- [MoviePy](https://github.com/Zulko/moviepy) ![stars](https://img.shields.io/github/stars/Zulko/moviepy?style=flat&label=%E2%98%85&color=2b3137) — Python library for scripted video editing: cut, concatenate, composite, effects, and titles. `Python`
- [Diffusion Studio core](https://github.com/diffusionstudio/core) ![stars](https://img.shields.io/github/stars/diffusionstudio/core?style=flat&label=%E2%98%85&color=2b3137) — Browser video-compositing engine on WebCodecs (no wasm/ffmpeg); edit video with code. *(Active line is the `@diffusionstudio/core-v4` npm package.)* `TypeScript`
- [editly](https://github.com/mifi/editly) ![stars](https://img.shields.io/github/stars/mifi/editly?style=flat&label=%E2%98%85&color=2b3137) — Declarative CLI + JS API for spec-driven clips and transitions. *(Low recent activity.)* `JavaScript`
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) ![stars](https://img.shields.io/github/stars/Orkas-AI/Orkas-VideoStudio?style=flat&label=%E2%98%85&color=2b3137) — Agent-driven CLI and MCP toolkit for editable JSON timelines and automatic video assembly. `TypeScript`
- [HyperFrames](https://github.com/heygen-com/hyperframes) ![stars](https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat&label=%E2%98%85&color=2b3137) — HeyGen's open-source AI video editor: HTML, CSS and seekable animations (GSAP, Lottie, Three.js) rendered to deterministic MP4 with headless Chrome and FFmpeg; driven from a CLI or by coding agents through skills.
- [Cavalry](https://cavalry.scenegroup.co) — Scriptable 2D motion-graphics app with a JS API + headless render for data-driven batch assets. *(Proprietary, closed-source.)*

## AI video generation

Generate footage or whole videos from prompts, scripts, or long-form source.

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) ![stars](https://img.shields.io/github/stars/comfyanonymous/ComfyUI?style=flat&label=%E2%98%85&color=2b3137) — Node/graph diffusion backend + API; runs most open video-generation models (Wan, SVD, …). `Python`
- [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) ![stars](https://img.shields.io/github/stars/harry0703/MoneyPrinterTurbo?style=flat&label=%E2%98%85&color=2b3137) — One-click AI short-video generation: LLM script → stock clips → TTS voiceover → captions → render. `Python`
- [MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2) ![stars](https://img.shields.io/github/stars/FujiwaraChoki/MoneyPrinterV2?style=flat&label=%E2%98%85&color=2b3137) — CLI content-automation suite including video plus social posting (local TTS/Ollama). `Python`
- [ShortGPT](https://github.com/RayVentura/ShortGPT) ![stars](https://img.shields.io/github/stars/RayVentura/ShortGPT?style=flat&label=%E2%98%85&color=2b3137) — Framework automating Shorts/TikTok: scripting, footage sourcing, voiceover, and editing. *(No commits since early 2025.)* `Python`
- [AI-Youtube-Shorts-Generator](https://github.com/SamurAIGPT/AI-Youtube-Shorts-Generator) ![stars](https://img.shields.io/github/stars/SamurAIGPT/AI-Youtube-Shorts-Generator?style=flat&label=%E2%98%85&color=2b3137) — Open alternative to Opus Clip: turns long-form into highlight Shorts. `Python`
- [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) ![stars](https://img.shields.io/github/stars/Kosinkadink/ComfyUI-VideoHelperSuite?style=flat&label=%E2%98%85&color=2b3137) — ComfyUI nodes for video I/O (load/combine frames, batched video workflows). `Python`
- [YumCut](https://github.com/IgorShadurin/app.yumcut.com) ![stars](https://img.shields.io/github/stars/IgorShadurin/app.yumcut.com?style=flat&label=%E2%98%85&color=2b3137) — Self-hosted pipeline and API for scripts, voiceovers, visuals, captions, and vertical videos. `TypeScript`

## FFmpeg wrappers & pipelines

Drive FFmpeg from a higher-level API, or automate cut/transcode pipelines.

- [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) ![stars](https://img.shields.io/github/stars/ffmpegwasm/ffmpeg.wasm?style=flat&label=%E2%98%85&color=2b3137) — FFmpeg compiled to WebAssembly — transcode, convert, and edit video in the browser. `C / JavaScript`
- [ffmpeg-python](https://github.com/kkroening/ffmpeg-python) ![stars](https://img.shields.io/github/stars/kkroening/ffmpeg-python?style=flat&label=%E2%98%85&color=2b3137) — Python bindings for FFmpeg with complex-filter graph support. *(Battle-tested but quiet.)* `Python`
- [auto-editor](https://github.com/WyattBlue/auto-editor) ![stars](https://img.shields.io/github/stars/WyattBlue/auto-editor?style=flat&label=%E2%98%85&color=2b3137) — Auto-edits video by cutting silence/inactivity; scriptable CLI. `Python`
- [ffmpeg-concat](https://github.com/transitive-bullshit/ffmpeg-concat) ![stars](https://img.shields.io/github/stars/transitive-bullshit/ffmpeg-concat?style=flat&label=%E2%98%85&color=2b3137) — Concatenate videos with GL transitions via FFmpeg; CLI + Node API. `JavaScript`
- [node-fluent-ffmpeg](https://github.com/fluent-ffmpeg/node-fluent-ffmpeg) ![stars](https://img.shields.io/github/stars/fluent-ffmpeg/node-fluent-ffmpeg?style=flat&label=%E2%98%85&color=2b3137) — Fluent Node.js API to FFmpeg. *(Archived May 2025 — listed because many guides still link it; prefer alternatives for new work.)* `JavaScript`

## Captioning, subtitles & transcription

Word-level timing, alignment, diarization, and burned-in subtitles.

- [whisper](https://github.com/openai/whisper) ![stars](https://img.shields.io/github/stars/openai/whisper?style=flat&label=%E2%98%85&color=2b3137) — The reference ASR model for transcription/translation — the base most caption tools build on. `Python`
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) ![stars](https://img.shields.io/github/stars/ggerganov/whisper.cpp?style=flat&label=%E2%98%85&color=2b3137) — Fast C/C++ Whisper port; CPU/GPU, SRT/VTT output, ideal for local caption pipelines. `C++`
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) ![stars](https://img.shields.io/github/stars/SYSTRAN/faster-whisper?style=flat&label=%E2%98%85&color=2b3137) — CTranslate2 Whisper reimplementation, ~4× faster, with word-level timestamps. `Python`
- [WhisperX](https://github.com/m-bain/whisperX) ![stars](https://img.shields.io/github/stars/m-bain/whisperX?style=flat&label=%E2%98%85&color=2b3137) — Whisper + word-level timestamps + speaker diarization for precise subtitle alignment. `Python`
- [subsai](https://github.com/absadiki/subsai) ![stars](https://img.shields.io/github/stars/absadiki/subsai?style=flat&label=%E2%98%85&color=2b3137) — Subtitle-generation tool (Web UI + CLI + Python) over Whisper and variants. `Python`
- [auto-subtitle](https://github.com/m1guelpf/auto-subtitle) ![stars](https://img.shields.io/github/stars/m1guelpf/auto-subtitle?style=flat&label=%E2%98%85&color=2b3137) — Whisper-based: generate and burn-in subtitles on any video via FFmpeg. *(Unmaintained since 2024; the faster-auto-subtitle fork below is the active line.)* `Python`
- [faster-auto-subtitle](https://github.com/Sirozha1337/faster-auto-subtitle) ![stars](https://img.shields.io/github/stars/Sirozha1337/faster-auto-subtitle?style=flat&label=%E2%98%85&color=2b3137) — A faster-whisper fork of auto-subtitle: generate/translate/overlay subtitles. `Python`

## Open-source NLEs & web editors

Full editors that are open source and scriptable (project files you can generate or post-process).

- [OpenCut](https://github.com/OpenCut-app/OpenCut) ![stars](https://img.shields.io/github/stars/OpenCut-app/OpenCut?style=flat&label=%E2%98%85&color=2b3137) — MIT browser/desktop video editor — an open CapCut alternative with local processing. `TypeScript`
- [Shotcut](https://github.com/mltframework/shotcut) ![stars](https://img.shields.io/github/stars/mltframework/shotcut?style=flat&label=%E2%98%85&color=2b3137) — Cross-platform Qt NLE on the MLT framework; MLT XML projects are scriptable. `C++`
- [OpenShot](https://github.com/OpenShot/openshot-qt) ![stars](https://img.shields.io/github/stars/OpenShot/openshot-qt?style=flat&label=%E2%98%85&color=2b3137) — Cross-platform editor with a Python library (`libopenshot`) for scripted editing. `Python`

> **Note:** [Kdenlive](https://invent.kde.org/multimedia/kdenlive)'s canonical repository lives on KDE's GitLab, not GitHub.

## Contributing

Contributions are very welcome! Please read the [contribution guidelines](contributing.md) first. In short: one tool per pull request, it must be genuinely usable from code/CLI/API, keep the description factual and under ~120 characters, and put it in the right category (sections are in curated order, not alphabetical). Self-submissions are fine if you disclose them; bulk cross-list campaign PRs are closed on sight.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
