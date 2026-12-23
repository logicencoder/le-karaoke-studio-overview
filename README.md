# LE Karaoke Studio

![LE Karaoke Studio, Studio tab: a finished job with its six steps, video and hardware details, project log, 13 finished clips, subtitle style settings and the subtitle preview (lab copy, invented data)](assets/le-karaoke-studio-desktop.png)

> **About the screenshots:** they come from a lab copy filled with invented data, because the real data is private. The app itself is fully working and deployed: it runs on my own computer, where I use it for real videos.

LE Karaoke Studio is a video studio that runs in the browser on your own computer and turns a spoken or sung video into an MP4 with burned-in, word-by-word karaoke subtitles. It is made for one person who produces short subtitled clips: news and commentary in many languages as well as songs. Around the subtitle pipeline it has an audio-reactive visualizer lab, a video overlay lab, a small video editor, a downloader, vocal and stem separation, and an automation workflow that turns new videos from chosen channels into posts for X, Telegram and Rumble after review. It has no public page.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI, uvicorn, WebSocket live log |
| Speech to text | faster-whisper (CTranslate2), NVIDIA Parakeet-TDT v3 (onnx-asr), OpenAI Whisper CLI, pyannote.audio for speakers |
| Translation | DeepL, Google Translate through deep-translator |
| Rendering | Remotion 4 (React in headless Chromium), FFmpeg with libass, HyperFrames |
| Dashboard | React 18, TypeScript, Vite, canvas 2D, Web Audio API |
| Stem separation | audio-separator with MDX23C, MDX-NET and Demucs models, PyTorch |
| Downloads and posting | yt-dlp, Telethon, twikit and tweepy, Playwright, OpenRouter or any OpenAI-compatible model endpoint |

## Studio: from a clip to a subtitled video

Upload one file or a batch of files. An audio-only file is turned into a video first, and a region of the clip can be trimmed before processing. Every job runs through six visible steps: Upload, Probe (format check), Whisper transcription, phrase grouping, Render and Done. Progress is weighted by how long each step took on earlier real jobs, and a job can be cancelled, retried or cloned with other settings. The finished MP4 plays in the Output tab and can be downloaded.

The Processing panel picks the language and one of eight Whisper models, from tiny to large-v3, turbo and the English-only distil-large-v3. There are three speech engines: faster-whisper (the default), Parakeet v3 (very fast, 25 European languages, no prompt or translation) and the Whisper CLI as the fallback. The device is Auto, GPU or CPU; Auto uses the graphics card only when it has enough memory for the chosen model, and options the machine cannot run are disabled with the reason shown. Subtitles can be translated with DeepL, or with Google Translate when no DeepL key is set. Speakers can be told apart with pyannote, or by pauses when pyannote is not available. A context profile passes names and topic words to Whisper so they are spelled correctly. Further switches deinterlace the source, write the text in capitals and even out the audio loudness.

Three render engines are offered: Remotion (the default; every subtitle style and effect, but the slowest), FFmpeg with libass (10 to 15 times faster, plain karaoke subtitles without a browser; effect modes fall back to Remotion) and the experimental HyperFrames HTML renderer. In Settings, jobs can be sent to another machine that runs the same app, for example one with a stronger graphics card.

## Subtitle styles

Eleven built-in styles set the look in one click: News cyan, Karaoke gold, Neon pop, Minimal, Outline red, Big impact, TikTok bold, Podcast, Retro VHS, Cinema and Aniverse pop. Every value can then be changed: the colour of the active word (optionally a gradient) and of the other words, words per line and number of lines, the background box style, colour, opacity and width, the glow around the active word, font size, distance from the bottom edge and a timing shift in milliseconds. With beat sync on, the subtitles pulse on the beats detected in the music. Own combinations are saved as named presets.

## Audio Effects Lab

![Audio Effects Lab with a playlist, the live 2D spectrum preview, a grid of moving visualizers and the settings of the chosen effect (lab copy, invented data)](assets/le-karaoke-studio-audio-effects.png)

The lab plays a playlist of audio or video files and draws one of 68 audio-reactive visualizers over it: spectrum bars and mirrors, waveforms, pulse rings, space and 3D scenes, wormholes, psychedelic patterns, a synth horizon and first-person flights through asteroids, meteors and comets. Each effect reacts to the real frequency spectrum, beats and loudness of the track. The tiles in the effect grid are drawn live by the same engine on a demo signal, so the grid shows how each effect moves.

![36 of the audio-reactive visualizers from the effect picker: geodesic spheres, tunnels, pulsars, black holes, planets, spectrum rings, bars and wormholes](assets/le-karaoke-studio-visualizers.png)

Every effect has the same two main sliders, Intensity and Sensitivity, plus bass punch, the bass frequency range and its own look controls. A 20-band graphic equalizer (third-octave bands from 20 Hz to 20 kHz) with eight genre presets and a soft limiter shapes what you hear. The Remotion export draws the effect with the same code as the preview, so the exported video matches what the lab shows.

## Video Effects Lab

![Video Effects Lab with the HUD overlay drawn over a playing clip, the effect picker with its groups and the HUD parameters (lab copy, invented data)](assets/le-karaoke-studio-video-effects.png)

The video lab lays 87 overlay effects over a playing video, in eleven groups: Tactical, Cyber, Science, Drama, Subtle, Broadcast, Aesthetic, Sports, Gaming, Social and Utility. Examples are a targeting HUD, radar, night vision, thermal view, code rain, a breaking-news chyron, lower thirds, a score bug, VHS artefacts, confetti, a countdown and a watermark.

Each effect has its own parameters and an Overall intensity slider. Side tabs add subtitles, a news ticker and a chat with a language model about the effect, and a logo can be placed over the picture. The browser records the result, and the server converts it to MP4 with H.264 or H.265 at fast, medium or high quality.

## Video editor

![Video editor with six media files, the program monitor and a timeline of effect, subtitle, video and audio tracks with markers (lab copy, invented data)](assets/le-karaoke-studio-video-editor.png)

A small multi-track editor with video, audio, subtitle and effect tracks. Media is imported into a bin and dragged onto the timeline. Clips can be split at the playhead, cut with a blade tool, deleted with or without closing the gap (ripple), copied and pasted, and joined with a crossfade. Edges snap to other clips, markers and the playhead; undo and redo cover every change. The project is saved in the browser automatically, and the export renders the timeline in real time to a WebM file.

## Downloader

![Downloader with the link form, cookies per platform, a history of downloaded clips and the built-in player (lab copy, invented data)](assets/le-karaoke-studio-downloader.png)

Paste a link from YouTube, Vimeo or another site supported by yt-dlp, read its title and formats, and download it, a whole playlist included. Downloads can be paused, resumed and cancelled. Cookies can be uploaded per platform (Reddit, X, Facebook, Instagram, YouTube) for videos that need a login. Downloaded files keep a history with thumbnails and play in a built-in player with its own playlist. A button updates yt-dlp itself when a site changes.

## Vocal and stem separation

![UVR tab with the model choice, a drop zone and finished separations, each with its stems and a player per stem (lab copy, invented data)](assets/le-karaoke-studio-stem-separation.png)

The UVR tab splits a track into stems with one of 14 models: vocals and instrumental (MDX23C, MDX-NET, Kim), karaoke models that remove only the lead vocal, models that remove reverb or echo, and Demucs models that give four stems (vocals, drums, bass, other) or six (plus piano and guitar). The stems can be compared A/B at the same playback position and downloaded one by one. A separation that produces no files is reported as an error, not as done.

## Automate

![Automate, Test Lab: a run waiting for approval with its category, model and post text, the new test run form, the run list and the queue of posts (lab copy, invented data)](assets/le-karaoke-studio-automate-test-lab.png)

Automate watches chosen sources on Telegram, VK, RSS, X and YouTube, downloads new videos and runs each one through the pipeline: Whisper transcribes it, a language model on OpenRouter or another OpenAI-compatible endpoint sorts it into a category and writes the post text (optionally a thread), and FFmpeg burns in the subtitles and the overlay. Filters before and after the download skip clips that do not fit.

The Test Lab runs a single clip by hand with extra context for the model. Auto-post is off by default, so a finished run waits in the post queue until it is approved or rejected. Approved posts go to X, Rumble or a Telegram channel through a queue with an hourly limit and an optional posting window. The header shows running, ready and failed runs, the queue with its posts per hour, the time of the last run and how many service keys are set; the scraper is started and stopped from there. Further panels show statistics, the source list, the pipeline settings, a chat with the model, the free OpenRouter models with their abilities and an automatic choice of the best tested one, distribution settings per category and Telegram bot alerts.

![Automate, Stats: total, completed, failed and blocked runs, runs per day for 14 days, runs by category, status and confidence (lab copy, invented data)](assets/le-karaoke-studio-automate-stats.png)

![Automate, Sources: cards of watched Telegram, YouTube, RSS, VK and X channels with switches and test, edit and delete buttons (lab copy, invented data)](assets/le-karaoke-studio-automate-sources.png)

![Automate, Pipeline: transcription, categorization, video filters, credit template, execution limits, filters, storage and moderation settings (lab copy, invented data)](assets/le-karaoke-studio-automate-pipeline.png)

![Automate, Models: the list of free language models with their abilities and test results (lab copy, invented data)](assets/le-karaoke-studio-automate-models.png)

## Prompts, settings and hardware

![Prompts tab with the system role, post instructions, workflow steps, notes per source language and the Whisper context (lab copy, invented data)](assets/le-karaoke-studio-prompts.png)

![HW tab with CPU, memory, GPU, network and disk panels and the memory and CPU used by the app itself (lab copy, invented data)](assets/le-karaoke-studio-hardware.png)

The Prompts tab edits what the language model receives: a system role with presets such as OSINT Analyst, News Reporter or Social Media Editor, the post instructions, the analysis steps and a note per source language that describes the usual sources in that language. It also keeps the Whisper context profiles. Settings holds the defaults for every tab and the service keys. The HW tab shows CPU per thread, memory, GPU temperature and video memory, network and disk traffic, and the memory and CPU used by the app's own processes. Choices made in any tab survive reloads and browser restarts, because the dashboard mirrors them on the server.

---

Private code: [le-karaoke-studio](https://github.com/logicencoder/le-karaoke-studio)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
