# Stream Hash

Hash big files and whole trees: chunked, resumable, parallel, with a manifest.

![Stream Hash preview](preview.png)

*Real output hashing a sample media folder with 4 workers: `python3 streamhash.py media --workers 4 --out manifest.json`.*

## Features

- A **tree hash**: each 8 MB block is hashed independently, then the block digests are hashed together.
- **Resumable**: progress is checkpointed at block boundaries, so Ctrl-C isn't fatal.
- **Parallel** across blocks with `--workers`.
- Writes a JSON **manifest**, and `--verify` reports what changed.

## How it works

A plain hash object can't be pickled. Hashing blocks independently makes progress something you can save, and makes the work parallel.

## Usage

```bash
python3 streamhash.py ~/Videos --algo blake2b --workers 8 --out manifest.json
python3 streamhash.py bigfile.iso --resume            # survives a Ctrl-C
python3 streamhash.py verify manifest.json            # what changed since last time
```

## Run it

```bash
python3 streamhash.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`streamhash.py`](streamhash.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
