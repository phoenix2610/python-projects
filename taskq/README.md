# Task Queue

An asyncio task queue with retries, backoff, dead letters and a live status view.

![Task Queue preview](preview.png)

*Real output of `python3 taskq.py --demo`.*

## Features

- A job is **acknowledged only after success**, so a worker crash never loses it.
- **Exponential backoff with jitter** on retries.
- **Poison jobs** go to a dead-letter queue instead of looping forever.
- **Graceful shutdown** drains in-flight work rather than cancelling it.

## How it works

Workers pull from an `asyncio.Queue`. A failure re-enqueues the job after a jittered delay until its attempts run out, and then it is dead-lettered with the last error.

## Usage

```bash
python3 taskq.py --demo
python3 taskq.py --workers 8 --jobs 200 --failure-rate 0.25
```

## Run it

```bash
python3 taskq.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`taskq.py`](taskq.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
