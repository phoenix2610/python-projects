# RSS Digest

Aggregate RSS and Atom feeds, deduplicate stories, and produce one readable digest.

![RSS Digest preview](preview.png)

*Real output of `python3 rss_digest.py --demo`.*

## Features

- Parses **RSS 2.0 and Atom** with stdlib ElementTree, no feedparser, in one function.
- **Dedups by a normalised-title fingerprint**: lowercased, punctuation stripped, suffixes like " - Reuters" removed.
- Keeps the **earliest-published** copy of each story.
- `--hours` sets the window.

## How it works

The same wire story often runs on three feeds with slightly different titles, so stories are grouped by fingerprint rather than exact title.

## Usage

```bash
python3 rss_digest.py https://example.com/feed.xml https://other.com/rss --hours 24
python3 rss_digest.py --demo
```

## Run it

```bash
python3 rss_digest.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`rss_digest.py`](rss_digest.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
