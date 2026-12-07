# Subtitle Shift

Fix subtitle timing: shift it, stretch it, or resync it from two known anchor points.

![Subtitle Shift preview](preview.png)

*Real output resyncing a sample `.srt` from two anchors.*

## Features

- `--shift` moves every cue by N seconds.
- **Two anchors solve a linear fit** (`t' = a*t + b`) for subtitles that **drift**.
- `--fps 23.976:25` handles frame-rate conversions such as PAL speed-up.
- `--trim-negative` drops cues that end before zero.

## How it works

Subtitles drift, rather than staying uniformly late, when the file was authored at a different frame rate. Two known points fix both the scale and the offset.

## Usage

```bash
python3 subshift.py movie.srt --shift -2.5              # everything 2.5s earlier
python3 subshift.py movie.srt --anchor 00:00:12,000=00:00:14,500 \
                      --anchor 01:42:03,000=01:42:11,200
python3 subshift.py movie.srt --fps 23.976:25           # PAL speed-up conversion
```

## Run it

```bash
python3 subshift.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`subshift.py`](subshift.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
