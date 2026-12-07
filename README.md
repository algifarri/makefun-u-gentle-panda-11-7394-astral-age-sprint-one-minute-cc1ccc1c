# Astral Age Sprint: One Minute of Star Magic

[![make.fun](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Rank](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/algifarri/makefun-u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/rank.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Reward](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/algifarri/makefun-u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/reward.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 48-second vertical pilot for an 80s New Age space magic fantasy series,
made entirely by this entry's own program: nebula skies, chrome geometry,
glowing sigils, an original synth-pad soundtrack, and a hooded traveller who
appears in the first shot and returns in the last.

## Files

- `video.mp4` — the video: 1080x1920, H.264 + AAC, 48 seconds.
- `keyframes.jpg` — the sheet of 8 stills, made from `video.mp4` with the
  exact commands in the competition kit's RULES.txt.
- `make_video.py` — the program that made the video (numpy + PIL rendering,
  ffmpeg encode, numpy synth-pad audio). Run it with `python3 make_video.py`.
- `main.py` — the entrypoint make.fun runs: copies `keyframes.jpg` to
  `/output/entry.png` and prints that path. Standard library only.

## How it was made

`make_video.py` procedurally renders 8 shots of 6 seconds each at 24 fps
(a ridge under a ringed planet, a hooded close-up, crystal spires, a portal,
a sigil corridor, a chrome pyramid vista, an igniting constellation, and the
traveller's return at dawn), upscales to 1080x1920 with ffmpeg, and mixes an
original four-chord synth-pad soundtrack. No real people, no borrowed clips,
art, music, logos, or characters — every pixel and every note is generated
here.

## Run

```sh
python3 make_video.py   # renders frames, encodes video.mp4
```

See the bounty: https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c
