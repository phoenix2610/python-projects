# Spaced Repetition

A spaced-repetition deck in the terminal, scheduled with SM-2.

![Spaced Repetition preview](preview.png)

*Real `stats` output after importing four notes.*

## Features

- `import` markdown notes: the first line is the question and the rest is the answer.
- `review` rates each card 0-5, and the interval is multiplied by a **per-card ease factor**.
- Ease **drops on a lapse** and **creeps up on easy recalls**.
- `stats` and `forecast` show your deck at a glance.

## How it works

SM-2 is why a card you keep failing comes back tomorrow while one you know slides to next month, without you tuning anything.

## Usage

```bash
python3 srs.py import notes/*.md          # first line is the question, rest the answer
python3 srs.py review --limit 20
python3 srs.py stats
```

## Run it

```bash
python3 srs.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`srs.py`](srs.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
