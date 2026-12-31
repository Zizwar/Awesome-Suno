# Awesome Suno [![Awesome](https://awesome.re/badge.svg)]([https://awesome.re](https://github.com/Zizwar/Awesome-Suno))

> A curated list of awesome open-source projects, web tools and services related to Suno AI, the innovative music generation platform.

## Contents

- [Introduction](#introduction)
- [List of Projects](#list-of-projects)
  - [Python](#python)
  - [TypeScript/JavaScript](#typescriptjavascript)
  - [Go](#go)
  - [C++](#c)
  - [C#](#c-1)
  - [PHP](#php)
  - [Dart](#dart)
  - [Other](#other)
- [Web Tools, Services and Applications](#web-tools-services-and-applications)
- [Additional Resources](#additional-resources)
- [How to Contribute](#how-to-contribute)

## Introduction

Suno AI is revolutionizing the music industry with its advanced AI-powered music generation capabilities. This list aims to gather the best open-source projects, web tools and services related to Suno AI, providing developers and enthusiasts with valuable resources to explore, contribute, and build upon this exciting technology.

## List of Projects

### Python
- [danny-englander/suno-ai-downloader](https://github.com/danny-englander/suno-ai-downloader) - A robust downloader toolkit featuring parallel processing (threading) for accelerated bulk exports. Uniquely, it preserves song metadata (prompts, model versions) in sidecar text files and handles file organization with structured naming.
- [sergio11/lyric_wave_architecture](https://github.com/sergio11/lyric_wave_architecture) - An experimental AI music composition platform that orchestrates multiple models. It integrates Suno-AI Bark for voice cloning with AudioCraft for melody and Stable Diffusion for cover art, managed via Apache Airflow DAGs. A blueprint for complex generative media workflows.
- [WaveGenAI/phonira](https://github.com/WaveGenAI/phonira) - An open-source audio model implementation based on MusicGen. While not a direct Suno client, it is frequently used in the Suno ecosystem for post-processing and extending AI-generated audio capabilities.
- [SocAIty/SpeechCraft](https://github.com/SocAIty/SpeechCraft) - A library for text-to-speech and voice cloning using the Suno Bark model.
- [Goapiai/Suno-API](https://github.com/Goapiai/Suno-API) - A simple and fast API for integrating with Suno AI in AI applications.
- [SunoAI-API/Suno-API](https://github.com/SunoAI-API/Suno-API) - An unofficial Suno AI API based on Python and FastAPI. It currently supports generating songs, lyrics, etc.
- [yihong0618/SunoSongsCreator](https://github.com/yihong0618/SunoSongsCreator) - High quality songs generation using https://www.suno.ai/. Reverse engineered API.
- [Malith-Rukshan/Suno-API](https://github.com/Malith-Rukshan/Suno-API) - SunoAI Unofficial Python API Library and REST API for Suno.ai --- Create Music with Generative AI!
- [imyizhang/Suno-API](https://github.com/imyizhang/Suno-API) - Unofficial API for Suno AI: make a song with Suno using v3.
- [Malith-Rukshan/Suno-AI-BOT](https://github.com/Malith-Rukshan/Suno-AI-BOT) - Suno API Based AI Music Generator Telegram Bot. Example for SunoAI Python Library.
- [SatyrDiamond/suno-dl](https://github.com/SatyrDiamond/suno-dl) - Suno AI Downloader
- [qu-gg/suno-ai-radio](https://github.com/qu-gg/suno-ai-radio) - Simple POC using Selenium and OBS to host an AI radio station where each song is generated on-the-fly using Suno.
- [Alpaca4610/nonebot-plugin-suno](https://github.com/Alpaca4610/nonebot-plugin-suno) - Self-use Suno AI composition plugin.
- [GentlemanHu/ComfyUI-SunoAI](https://github.com/GentlemanHu/ComfyUI-SunoAI) - ComfyUI Node wrapper of SunoAI API
- [musa-atlihan/sunoai-bark](https://github.com/musa-atlihan/sunoai-bark) - Docker container for suno-ai bark model
- [EA914/Suno-AI-Prompt-Dictation](https://github.com/EA914/Suno-AI-Prompt-Dictation) - Python program that allows you to dictate a prompt and then generates songs from Suno AI based on the transcription of that prompt.
- [TheProof68/music-ai-base](https://github.com/TheProof68/music-ai-base) - Generate music with AI (GPT system), basic version with plans to advance like suno.ai
- [AceDataCloud/SunoMCP](https://github.com/AceDataCloud/SunoMCP) - Python MCP server for generating tracks or lyrics with Suno and retrieving the original task through a metered Ace Data Cloud API.

### TypeScript/JavaScript
- [romanticamaj/suno-toolkits](https://github.com/romanticamaj/suno-toolkits) - Exports your own Suno workspaces as lossless WAV (48 kHz / 16-bit), with each song's style prompt, lyrics and settings saved beside it as JSON and a readable TXT. Ships as a Chrome extension ([WAV Exporter for Suno](https://chromewebstore.google.com/detail/wav-exporter-for-suno/jhaellkdpkjjhehlkbnkngmdkeahpnne)) and as a Claude Code plugin that can also batch-submit prompts. Respects the plan's download allowance. MIT.
- [QosmoInc/Spot-if-AI](https://github.com/QosmoInc/Spot-if-AI) - A browser-based detection tool for analyzing Spotify tracks. It uses the SONICS model via ONNX Runtime to estimate the probability that a song was generated by Suno or Udio.
- [blib-la/bark-web-ui](https://github.com/blib-la/bark-web-ui) - A web interface built with Next.js to experience the Bark model directly from the browser.
- [stefanionescu/suno-music-discord-bot](https://github.com/stefanionescu/suno-music-discord-bot) - A Discord bot that transforms images and videos into songs using Suno AI.
- [gcui-art/suno-api](https://github.com/gcui-art/suno-api) - Use API to call the music generation AI of suno.ai, and easily integrate it into agents like GPTs.
- [tsui66/suno-ai-music](https://github.com/tsui66/suno-ai-music) - Suno Music Downloader & Music MV Generator.
- [MelohubAI/suno-ai-proxy](https://github.com/MelohubAI/suno-ai-proxy) - Unofficial Suno AI nodejs API
- [hissincn/suno-ai](https://github.com/hissincn/suno-ai) - Create high quality songs from suno.ai by Javascript API.
- [Sprheany/ai-song](https://github.com/Sprheany/ai-song) - An AI music website developed based on Next.js and Suno AI.
- [jontonsoup4/suno-clone](https://github.com/jontonsoup4/suno-clone) - A clone of the Suno AI website UI using NextJS and Tailwind
- [Darosss/dc-suno-based-bot](https://github.com/Darosss/dc-suno-based-bot) - Discord bot that can play music from YouTube + Suno AI. (Use at own risk, made for fun)
- [onlinedear/suno-ai](https://github.com/onlinedear/suno-ai) - Suno AI project
- [Zizwar/suno-ma](https://github.com/Zizwar/suno-ma) - Suno AI React Native for Android and iOS
- [Zizwar/sunoma](https://github.com/Zizwar/sunoma) - Livestream trend music from Suno AI to YouTube
- [minsixhao/SunoAi](https://github.com/minsixhao/SunoAi) - SunoAi interface
- [Zizwar/suno-deno](https://github.com/Zizwar/suno-deno) - Suno-Deno is a library for interacting with the Suno AI music generation service, designed for Deno
- [pixelmodrecords-design/suno-collab-catalog](https://github.com/pixelmodrecords-design/suno-collab-catalog) - Tampermonkey userscript and static catalog page to browse, filter and track Suno community collabs by bounty, deadline and favorites, with all data staying in your browser, MIT licensed.
- [pixelmodrecords-design/suno-workspace-manager](https://github.com/pixelmodrecords-design/suno-workspace-manager) - Tampermonkey userscript to list, sort, move, trash and restore songs across Suno workspaces, including the vanished My Workspace, running in your own Suno session with no credentials, MIT licensed.

### Go
- [wengchaoxi/one-suno-api](https://github.com/wengchaoxi/one-suno-api) - A unified, high-performance Suno API gateway built in Go. It aggregates multiple third-party API providers behind a single interface, offers weighted round-robin load balancing, and Docker deployment. Ideal for developers building scalable applications on top of Suno.
- [hellodword/suno-radio](https://github.com/hellodword/suno-radio) - Converts Suno playlists into a continuous, randomized music radio stream. It generates an OGG stream compatible with standard media players and provides a REST API for managing playlist sources. Perfect for creating self-hosted AI radio stations.
- [Calcium-Ion/new-api](https://github.com/Calcium-Ion/new-api) - AI model interface management and distribution system, supporting multiple large models for OpenAI format calls, Midjourney Proxy, Suno, Rerank, compatible with easy payment protocol.
- [Suno-API/Suno-API](https://github.com/Suno-API/Suno-API) - This is an unofficial Suno AI API based on Golang. It currently supports generating songs, lyrics, and OpenAI Chat.

### C++
- [PABannier/bark.cpp](https://github.com/PABannier/bark.cpp) - Suno AI's Bark model in C/C++ for fast text-to-speech

### C#
- [GwyrddGlas/Suno-Downloader](https://github.com/GwyrddGlas/Suno-Downloader) - Download any song from suno.ai

### PHP
- [runapi-ai/suno-php](https://github.com/runapi-ai/suno-php) - A Composer package for running Suno music generation, cover audio, extension, stem separation, and custom voice workflows through RunAPI.
- [YunzhiYike/Suno-SDK](https://github.com/YunzhiYike/Suno-SDK) - This is an unofficial Suno API based on PHP; it provides support for all Suno interfaces.

### Dart
- [AllenTom/SunoGenerator](https://github.com/AllenTom/SunoGenerator) - A client for Suno to use AI music generator

### Other
- [kesperinc/suno-ai_bark](https://github.com/kesperinc/suno-ai_bark) - Jupyter Notebook for Suno AI Bark
- [pawan418/suno-ai](https://github.com/pawan418/suno-ai) - Jupyter Notebook for Suno AI
- [AIDM7350/Group-Project-Suno](https://github.com/AIDM7350/Group-Project-Suno) - From Text to Tune: Unveiling the Power of Suno AI in Song Generation
- [Malintha-Senadheera/suno-bark-ai](https://github.com/Malintha-Senadheera/suno-bark-ai) - Jupyter Notebook for Suno Bark AI

## Web Tools, Services and Applications
- [SunoPrompt.com](https://sunoprompt.com/) - An advanced web-based prompt engineering tool that helps users construct precise style descriptions. It generates structured inputs (genre, mood, instruments) to maximize the quality of Suno's outputs.
- [Suno Meta Tags Creator](https://sunometatagcreator.com/) - A visual drag and drop builder for Suno's metatag system with 1000+ categorized tags and an interactive song structure timeline. Includes AI lyrics in 5 languages, audio mastering and denoising, cover art generation, and music video tools.
- [Suno Manager](https://chromewebstore.google.com/detail/suno-manager/bhfnejgfonhlaalgnhcphpjbbifidpki) - A powerful browser extension for managing large libraries. It allows filtering, organizing, and bulk downloading of songs (MP3/WAV) along with their JSON metadata, operating entirely on the client side.
- [HookGenius](https://hookgenius.app) - An AI prompt engine for Suno music creators. It generates complete song lyrics with structure tags, Suno-optimized style prompts, and titles ready to copy-paste into Suno.
- [AIMusixer (AI music maker)](https://suno-ai.me) - A website for creating music using Suno from text or audio recordings.
- [AI Song Generator (Music Maker)](https://musicmaker.im/ai-song-generator/) - A song generator based on Suno AI v4 to create complete music tracks from text descriptions.
- [Yanyutin753/pictureChange](https://github.com/Yanyutin753/pictureChange) - Plugin for chatgpt-on-wechat project, supporting Baidu AI and Stable Diffusion WebUI for image processing, providing multiple model choices, supporting image-to-image and text-to-image custom templates. Suno music AI can convert images and text to music.
- [Tunova](https://tunova.ai) - A hosted Suno API for developers: generate full songs via REST or MCP, async with HMAC-signed webhooks, billed only on successful renders (failed generations auto-refund). Zero-dependency Python & Node SDKs (`pip install tunova` / `npm i tunova`).
- [MUSAI Song style library](https://musaisong.app/en/styles) - Browsable pages for 564 music styles, each with its BPM and an arrangement formula. The raw data is in suno-style-recipes below (CC0).
- [VELIN Suno API](https://72agi.com/suno-api.html) - Pay-per-use REST API for Suno 5.5 and Suno 5 (about $0.12 per generation, 2 tracks each; simple prompt or custom lyrics/style, instrumental mode). Open-source Python/Node examples and a zero-dependency MCP server in [velin-api/velin-image-api](https://github.com/velin-api/velin-image-api).
- [Is This Song AI](https://isthissongai.app/) - A free checker for whether a song was made with Suno, Udio or a similar generator. Paste a Spotify, Apple Music, YouTube or Deezer link (it scores the official 30-second preview) or upload a file, which is analysed in the browser. It runs the open-source fakeprint model based on Deezer's ISMIR 2025 research and publishes its 65-song accuracy test; the model covers Suno up to v5, so v6 songs may be missed.
- [Suno Checker](https://sunochecker.com/) - A free checker for whether a song was made with Suno, Udio or another AI generator. Upload a file, record your computer's audio or paste a SoundCloud link; the original file never leaves the browser and nothing is stored. It marks which sections of a song read as AI and estimates the Suno version (v2 to v5.5) when it can. No sign-up and no track limit.
- [LyricsMove](https://lyricsmove.com) - Turn a Suno song link or an uploaded MP3 into a lyric video with word-by-word timing. Free in 720p with no watermark and no signup.
- [Songbrain](https://www.songbrain.ai/analyze-suno-songs) - Analyzes a finished Suno export: upload the MP3 or WAV and get a 0-100 score with its breakdown, the strongest seconds with timestamps, BPM, key and loudness (LUFS), plus vertical clips cut around the best part. The first song is free.
- [Cantoro](https://theaisonggenerator.com/) - Makes a gift song around one person's name on Suno's lyrics and music models: give a name and a few memories, or paste your own lyrics, and get two sung versions. The first 60 seconds of each play free; keeping the full song is $4.99, paid once, with no subscription or sign-up.
- [GlintShow](https://www.glintshow.com/lyric-video-maker) - Turn an exported Suno song and its lyrics into a timed lyric video, vertical clips, and a Spotify Canvas. Editing and previews are free. A full release set costs $9 per song.
- [music2prompt](https://music2prompt.app/) - Upload an MP3 or WAV and get a Suno v6 Styles prompt that describes it (genre, BPM, vocals, production, song language) together with a matching Exclude Styles list. The first analysis is free; after that, credit packs start at $4.99 with no subscription. The free Prompt Doctor rewrites an existing prompt for v6.
- [Suno Music Download](https://www.sunomusicdownload.com/) - Paste one or more public Suno share links to download the MP3 audio or MP4 video alongside synced lyrics and original style tags. Free in the browser with batch playlist support and no sign-up.
- [Kelyx AI Lyrics Syllable Counter](https://kelyxai.com/tools/lyrics-syllable-counter) - Paste lyrics with [Verse] and [Chorus] labels and see the syllables and words in every line; lines that run longer or shorter than the same line of the first verse or chorus are flagged, so they sing evenly in Suno. Free, no sign-up, counted in the browser.
- [Emocute Studio](https://emocutelab.com/en/studio) - Chord progression and MIDI tool for Suno users: build a progression by scale degree, edit it in a piano roll, and export MIDI, an accompaniment MP3 for Suno audio input, and a Suno prompt. Mac / Windows. Paid ($69 for Pro).
- [Echoteka](https://echoteka.ai/?ref=gh-awesome-suno) - Online mastering for finished Suno songs and home recordings. Upload an export and get a master at streaming loudness (about -14 LUFS, true peak at or under -1 dBTP) plus a before/after report that measures loudness, true peak, dynamics and stereo. A cleanup step reduces the metallic ringing and watery highs that AI generators leave in the audio. One full master a day is free with no account (MP3 320; WAV after a free sign-up); after that, one-time credits from $3 per track, no subscription.

- [OHMYMV](https://ohmymv.com/suno-to-video) - Directed AI music video studio for turning full-length Suno songs (3–4 min) into coherent 1080p/24fps narrative films with consistent characters, lip-sync, 13 optical styles, and a keyframe review gate before video render. Paid one-time credit packs from $8.90 (no subscription).
- [Music AI Analyzer](https://musicaianalyzer.com/) - Free client-side Web Audio DSP tool to detect BPM, musical key, and waveform structure of reference songs directly in the browser with no sign-up, plus an [ACE Music v1 Flash Prompt Generator](https://musicaianalyzer.com/ace-music-v1-flash-prompt-generator) and Premium Style Breakdown that reverse-engineer structured style tags and section cues for Suno, Udio, and open-source AI music models.
- [Barz Studio](https://barzvideo.com/suno-lyric-video) - Browser-based lyric video maker and audio visualizer for Suno songs: drop in an MP3/WAV export to make a 9:16 lyric video or beat-reactive waveform video, with SRT/LRC import, tap-sync, and optional AI lyric recognition. Manual editing and MP4/WebM export run locally in the browser; free 720p export with a watermark (no account needed up to 3 minutes), then a $4.99 one-time Song Pass or $9.99/month Pro for watermark-free 1080p.

- [Mixmorrow Suno mastering](https://mixmorrow.com/en/suno-mastering/) - An online mastering studio for songs made with Suno: it sets tone, dynamics and streaming loudness, or matches a reference song, and lets you compare the master with the original before downloading a WAV. It can also split a Suno song into stems.

- [SunoPull](https://sunopull.com/?utm_source=github&utm_medium=awesome_suno) - Browser-based post-production suite for turning Suno and AI music tracks into human-AI co-creations: 12-stem splitter, acoustic de-shimmer humanizer, browser vocal overdub, Suno to MIDI converter, free song quality/AI analyzer, and zero-upload Ed25519 + RFC 3161 authorship proof.

- [MartLLM](https://martllm.com/models/suno/suno-v6?ref=agent:awesome-suno) - Pay-per-use API for Suno models: make a song from a prompt with Suno V6, then extend, cover, restyle or remaster it, split it into stems or vocals, export WAV or turn it into a music video. One API key over REST, or as tools in Claude, ChatGPT, Cursor and other MCP clients through its MCP server. Every request can be priced for free before it runs, and a failed request costs nothing. Prepaid credit, no subscription.
- [Desunofier](https://www.instasong.co/tools/desunofier) - Free browser tool that tames the shimmer and harsh sibilance on Suno exports. Pick light, medium or strong and A/B against the original before downloading. Processing runs on your device, so the file is never uploaded. No sign-up.
- [MidiSplit](https://www.midisplit.com/suno-to-midi) - A web tool designed to turn Suno exports into editable MIDI stems, with a free 20-second preview.
- [GenMagic Music Video Maker](https://genmagic.co/ai-music-video-generator/suno?utm_source=awesome-suno&utm_medium=listing&utm_campaign=song-video) - Turns an exported Suno song into a music video for all of it, with every cut on the beat and optional lip-sync. Six pictures of your own video are free and need no account; the whole video is paid once at a price shown before you start, with no subscription.
- [AIMV](https://aimv.gg/tools/suno) - Free, no-signup archive of 159 Suno AI music videos with artist credits, tool/model breakdowns, and production notes backed by an open YAML catalog ([aimvgg/awesome-ai-music-videos](https://github.com/aimvgg/awesome-ai-music-videos)).
- 
## Additional Resources
- [develephant/suno-songtags](https://github.com/develephant/suno-songtags) - Collected song tags for helping steer Suno AI.
- [samuelgrupolimex-prog/suno-style-recipes](https://github.com/samuelgrupolimex-prog/suno-style-recipes) - 564 documented styles with the style prompt, BPM, weirdness and style influence for each, as a markdown table, CSV, JSON and Parquet. CC0.
- [previtlab/suno-lyrics-skill](https://github.com/previtlab/suno-lyrics-skill) - A Claude Agent Skill (SKILL.md) for writing singable Korean lyrics together with the Suno Style, Exclude and Title fields, with genre-adaptive rules from ballad and trot to rap and K-pop. CC BY 4.0.

- [shaomingchan/ohmymv-specs](https://github.com/shaomingchan/ohmymv-specs) - Open 5-dimension Optical Bible JSON schema, musical-structure shot-pacing specification (7–15s phrase-aligned windows), two-pass FFmpeg EBU R128 (`-16 LUFS`) loudness script, and 3 full-length 21:9 showcase demos. MIT.
- [hokchoi/ace-music-v1-flash-prompt-cookbook](https://github.com/hokchoi/ace-music-v1-flash-prompt-cookbook) - Open-source prompt architecture cookbook and ready-to-run templates (synthwave, gothic J-rock, lo-fi Rhodes, and CLI examples) covering Suno, Udio, ACE Music v1 Flash, and other open-source AI music models. MIT.

- [cherryyan1987/sunopull-provenance-benchmark](https://github.com/cherryyan1987/sunopull-provenance-benchmark) - Open 52-track acoustic and provenance benchmark dataset documenting clipping rates, shimmer reduction, and cryptographic authorship manifests ([Zenodo DOI 10.5281/zenodo.25472052](https://zenodo.org/records/25472052)).

## How to Contribute

We welcome contributions from the community! If you would like to add your project to this list, please follow these steps:

1. Fork this repository.
2. Add your project to the appropriate section in the `README.md` file.
3. Submit a Pull Request with a clear description of the changes you have made.
