# Disk Treemap

A squarified treemap of disk usage, drawn in the terminal with block characters.

![Disk Treemap preview](preview.png)

*Real output on a sample folder of videos, ISOs, photos, music and docs: `python3 treemap.py . --depth 1 --width 90 --height 18`.*

## Features

- The **squarified layout** from Bruls et al. keeps cells close to square and readable.
- Coloured cells with labels, plus a ranked bar chart below.
- `--depth`, `--width`, `--height`, and `--min-share` to fold tiny entries into "other".

## How it works

Children are laid along the short side of the remaining rectangle while the worst aspect ratio keeps improving, and then a new row starts. That stops one file from becoming a sliver one cell tall.

## Usage

```bash
python3 treemap.py ~/Downloads
python3 treemap.py / --depth 2 --width 100 --min-share 0.01
```

## Run it

```bash
python3 treemap.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`treemap.py`](treemap.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
