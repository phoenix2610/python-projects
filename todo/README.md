# Fuzzy Todo

A todo list you drive by typing fragments instead of ids.

![Fuzzy Todo preview](preview.png)

*Real `find` output ranking four tasks against "dom".*

## Features

- `done rnw dmn` completes "renew the domain": a **subsequence match**, and the best score wins.
- Scoring in the **style of fzf**: consecutive runs and word-boundary hits score higher, and a shorter text breaks ties.
- Tags and natural due dates (`friday`, `3d`, `tomorrow`).
- `find` shows ranked matches with their scores.

## How it works

Tasks live in `~/.todo.json`. Every command that takes a query ranks all tasks and acts on the top match.

## Usage

```bash
python3 todo.py add "renew the domain" --tag admin --due friday
python3 todo.py done rnw dmn        # subsequence match, best score wins
python3 todo.py ls --tag admin
python3 todo.py find dom            # ranked matches with scores
```

## Run it

```bash
python3 todo.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`todo.py`](todo.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
