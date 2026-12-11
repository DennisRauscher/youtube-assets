# Six frames • GPT-6.3 Astra video review challenge

Can a video reviewer detect a six-frame error and avoid flagging a clean export? Run this experiment with an 18-second or longer clip that you have permission to share. Pick a shot with readable text or an asymmetric subject around 10 seconds.

## Make the pair

Install [FFmpeg](https://ffmpeg.org/download.html) and run these commands next to your input.mp4. The example assumes a 16:9 source with audio. The second file copies the first file's audio unchanged. Use new output filenames for a fresh run.

```sh
ffmpeg -i input.mp4 -t 18 -vf "fps=30,scale=1280:720" -c:v libx264 -crf 17 -pix_fmt yuv420p -c:a aac -b:a 192k clip-B.mp4
ffmpeg -i clip-B.mp4 -vf "hflip=enable='between(n,306,311)'" -c:v libx264 -crf 17 -pix_fmt yuv420p -c:a copy clip-A.mp4
```

## Blind review

If video input is available, select GPT-6.3 Astra. Attach one clip per fresh chat, using the same prompt. Do not provide this README, the filenames' meanings or a hint about the time. Swap filenames and repeat to check order effects.

> Review this video as a final quality-control pass before publication. Report only clear, unintended visual or audio glitches. For each, give the start and end time as precisely as the evidence permits, what changed, and how I can verify it. Distinguish intentional editing from errors. If you see no clear glitch, say so. If you cannot inspect the video, say that instead of guessing.

## Score after both runs

- A contains a horizontal mirror from 10.200 s inclusive to 10.400 s exclusive, frames 306 through 311 counting from zero. Require a clear diagnosis within half a second of onset.
- B has no injected error. Check any reported issues against the source before labeling them false alarms.
- If video input is unavailable, mark the run unscored. One pair is a diagnostic example, not an accuracy estimate.

[OpenAI release notes](https://openai.com/index/introducing-gpt-6-3-astra/)
