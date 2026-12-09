# Threads Comment Reader — vertical video generator

A small pipeline that turns a Threads-style post and its replies into a 1080×1920 video for TikTok, Reels and Shorts: one comment card at a time, a neural voice reading each card, and a background that changes every 3 seconds.

Built with [Remotion](https://www.remotion.dev/) (React), Python and FFmpeg.

## What it does

- **Voice and timing.** `gen_threads_light_voices.py` reads each card with Microsoft Edge neural TTS, alternating a male and a female Vietnamese voice, speeds the audio up slightly and writes a frame-accurate timeline (`src/threads_light_timeline.json`).
- **Background montage.** `download_space_asmr.py` fetches four public-domain / Creative Commons clips from Wikimedia Commons (add your own licensed clips for the other shots listed in `build_asmr_montage.py`); `build_asmr_montage.py` cuts them into a 3-second-per-shot 1080p montage with FFmpeg.
- **Render.** `src/ThreadsCommentReader.tsx` draws a light Threads-style UI (frosted header, avatar, like / reply counts) and animates each card in with a spring as its line starts.

## Run it

```bash
npm install
pip install edge-tts

python gen_threads_light_voices.py     # voice + timeline
python download_space_asmr.py          # background clips
python build_asmr_montage.py           # 3 s montage
npx remotion studio                    # preview
npx remotion render ThreadsCommentReader out/threads_comment_reader.mp4
```

FFmpeg must be on your `PATH`. Generated audio and video go to `public/` and are not committed.

## Structure

```
src/ThreadsCommentReader.tsx      Remotion composition (1080×1920, 30 fps)
src/threads_light_timeline.json   card text and frame timings (generated)
gen_threads_light_voices.py       TTS + timeline
download_space_asmr.py            background clip download
build_asmr_montage.py             montage builder
```

The post and comments in the sample script are fictional.

## License

MIT
