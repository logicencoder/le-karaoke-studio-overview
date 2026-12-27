# LE Karaoke Studio

![Audio Effects Lab playing a song from a playlist: the Circular mirror visualizer moves with the music above the waveform and the 20-band equalizer, beside the grid of effects and the settings of the chosen one](assets/le-karaoke-studio-audio-effects.png)

I was curious how the apps that add subtitles to a video are made, so I started taking the idea apart. It was reverse engineering, and step by step I kept adding more multimedia features. The audio effects lab is something I had wanted to build for years: my own effects for music.

Today it is a whole studio that runs in the browser on your own computer. You give it a clip where somebody talks or sings, and you get back a video with karaoke subtitles, where each word lights up at the moment it is said. And because I kept adding to it, you can do much more with it now: make a video for a song, put effects over a clip, cut it, download one from the internet, or take the singer out of a song and sing it yourself. It runs on your own computer and has no public page.

> **About the screenshots:** some of them come from a lab copy with invented data. The app itself is fully working and in use on my own computer.

## Tech stack

| Layer | Technologies |
|---|---|
| Server | Python, FastAPI, uvicorn, WebSocket live log |
| Speech to text | faster-whisper (CTranslate2), NVIDIA Parakeet-TDT v3 (onnx-asr), OpenAI Whisper CLI, pyannote.audio for speakers |
| Translation | DeepL, Google Translate through deep-translator |
| Rendering | Remotion 4 (React in headless Chromium), FFmpeg with libass, HyperFrames |
| Dashboard | React 18, TypeScript, Vite, canvas 2D, Web Audio API |
| Stem separation | audio-separator with MDX23C, MDX-NET and Demucs models, PyTorch |
| Downloads | yt-dlp |

## Studio

![Studio at work: a clip in the Render step, with the video, job and hardware details, the project log, the live console, the subtitle style settings and the clip in the player](assets/le-karaoke-studio-desktop.png)

Say you have a video where you talk, a song you want to sing along to, or an interview in a language your friends do not understand. You drop it in and the studio listens to it, writes down the words and puts them into the picture. You do not have to type anything or sit there with a stopwatch.

You can use it for a short clip for social networks, for a karaoke evening, or for a video that people will watch with the sound off. You can take only the part you need. If all you have is a recording without a picture, it makes a video out of it. If you have ten clips, give it all ten and go and do something else. You can see how far it is the whole time, and when it is done, you play the video right there and download it.

Do you want people from another country to understand it? Let it translate the subtitles, with DeepL or Google Translate. Are more people talking? It can tell them apart. Does it keep getting a name wrong? Write the name down for it beforehand, and it will know how to spell it. If the old video has those ugly stripes from television, or one part is quiet and another loud, it can fix that too.

You also decide whether you are in a hurry. For a quick try you take a small, fast model; for a video you care about, you take a bigger one that listens more carefully. There are eight of them and three speech engines, and the studio tells you which ones your computer cannot manage and why. It is the same with drawing the video: Remotion can do all the styles and effects and takes its time, FFmpeg is 10 to 15 times faster when you only need plain karaoke subtitles, and HyperFrames is an experiment you can play with. And if a stronger computer at your place runs the same app, you can let that one do the hard work.

## Subtitle styles

Subtitles for a joke should not look like subtitles for the news. So you have eleven looks to start from: News cyan, Karaoke gold, Neon pop, Minimal, Outline red, Big impact, TikTok bold, Podcast, Retro VHS, Cinema and Aniverse pop. You click one and see whether it suits your video.

And when you want it to be yours, you change it. You can give the word that is being said its own colour, make the letters bigger so they can be read on a phone, move them higher so they do not cover a face, or let them pulse to the music. If the words come a moment too early or too late, you shift them. Once you like it, you save it under your own name, and all your videos can look the same.

## Audio Effects Lab

This is the part I wanted for years. You put on a song and watch it. You can use it just for yourself, on a big screen while the music plays, or you can make a video for a song that has none.

There are 68 effects to choose from. You can have bars and waves, fly through a wormhole or an asteroid field as if you sat in a cockpit, or let psychedelic patterns run at a party. All of them really listen to the song: when the bass hits, you see it. The little pictures in the menu move as well, so you know what you are choosing.

![36 of the audio-reactive visualizers from the effect picker: geodesic spheres, tunnels, pulsars, black holes, planets, spectrum rings, bars and wormholes](assets/le-karaoke-studio-visualizers.png)

If the effect is too calm for your song, add intensity. If it should jump only on the drums, tell it which tones count as bass. You can play with the sound too: there is an equalizer with 20 bands and eight ready settings for different genres, and it takes care that the sound does not start to crackle when you add too much. When you have it the way you want, you export it as a video, and you get exactly what you saw on the screen.

## Video Effects Lab

![Video Effects Lab with the HUD overlay drawn over a playing clip, the effect picker with its groups and the HUD parameters (lab copy, invented data)](assets/le-karaoke-studio-video-effects.png)

Here you take an ordinary video and turn it into something else. A walk with a drone can look like the view from a fighter jet. A clip of your dog can become breaking news. You can make a video look like an old VHS tape, watch it through night vision or a thermal camera, let green code rain over it, throw confetti on it for a birthday, or count down to the start of something. For a match with friends you can put a score board there.

There are 87 of these effects, and you can set how strong each one is, from a light touch to completely over the top. You can add subtitles, a line of news running along the bottom, or your own logo, so that people know whose video it is. And if you do not know how to set an effect, you can talk about it with a language model right there. At the end you get a normal MP4 that you can send to anybody.

## Video editor

![Video editor with six media files, the program monitor and a timeline of effect, subtitle, video and audio tracks with markers (lab copy, invented data)](assets/le-karaoke-studio-video-editor.png)

Sometimes you only need to cut out the boring part, join two clips and put music under them, and you do not want to open a big editing program for that. You can do it here. You drag your clips onto the timeline, cut them, move them around, let one blend into the next, and add subtitles and effects on top.

You do not have to be afraid of spoiling something, because every step can be taken back. You also do not have to think about saving, the project stays in your browser. When you are happy with it, let it play through once, and you have the finished video as a WebM file.

## Downloader

You saw a video you want to keep, or you need it for your own clip. Paste the link and download it, from YouTube, Vimeo and many other sites, or take a whole playlist at once. If it is big, you can pause it and go on later.

Some videos can be seen only when you are logged in, for example on Reddit, X, Facebook or Instagram. For those you can give the studio your cookies for that site. Everything you downloaded stays in a list with pictures, and you can play it right there. And when a site changes something and downloading stops working, you press one button to update it, and usually you can go on.

## Vocal and stem separation

You want to sing a song yourself, but the singer is in the way. Here you can take the voice out and keep the music. Or do it the other way round and keep only the voice. You can leave the backing singers in and take away only the main one, so you do not have to sing alone.

If you play an instrument, you can use it for practising: take the drums, the bass, the piano or the guitar out of a song and play that part yourself. If a recording has too much echo, you can try to clean it. There are 14 models for all this. You switch between the parts while the song plays, hear at once how well it worked, and download the ones you want.

## Prompts, settings and hardware

When the video is done, you still have to write something under it. The studio can help you with that too. You tell the language model who it should be, a news reporter or somebody who writes for social networks, and how you like your posts written, and it keeps to that. You can also leave yourself notes about sources in different languages and keep the names it should know in one place.

You set things once and they stay that way, even when you close the browser. And when you wonder why it is taking so long, or whether your graphics card is getting hot, look at the HW tab. You will see what your computer is doing and how much of it is the studio.

---

Private code: [le-karaoke-studio](https://github.com/logicencoder/le-karaoke-studio)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
