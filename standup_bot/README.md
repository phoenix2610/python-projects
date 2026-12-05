# Standup Bot

Collect async standup updates on a schedule and post one formatted digest.

![Standup Bot preview](preview.png)

*Real output of `python3 standup_bot.py --demo`.*

## Features

- Collects the updates people already posted within `--hours`.
- **Flags who hasn't posted yet.**
- **Surfaces blockers** separately, so "I'm blocked on X" isn't buried in message 6 of 9.

## How it works

Updates are grouped by person and scanned for blocker phrasing. The digest leads with the lines that need someone's attention today.

## Usage

```bash
python3 standup_bot.py collect --hours 24
python3 standup_bot.py --demo
```

## Run it

```bash
python3 standup_bot.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`standup_bot.py`](standup_bot.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
