# Screenshot Regression

Compare page screenshots against baselines and flag pixel diffs above a threshold.

![Screenshot Regression preview](preview.png)

*Real output of `python3 screenshot_regression.py --demo`.*

## Features

- Compares raw pixel buffers with **no imaging library**.
- Reports **where** pixels changed: a **bounding box** around the changed region.
- Gives a **diff percentage per region**.
- A threshold decides pass or fail per page.

## How it works

"A 40x400 strip down the left sidebar changed" reads very differently from "40,000 pixels changed across the whole page", even when the counts are similar.

## Usage

```bash
python3 screenshot_regression.py check --baseline baselines/ --current current/
python3 screenshot_regression.py --demo
```

## Run it

```bash
python3 screenshot_regression.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`screenshot_regression.py`](screenshot_regression.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
