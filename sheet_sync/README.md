# Sheet Sync

Pull a spreadsheet on a timer, validate the rows, and upsert them into a database idempotently.

![Sheet Sync preview](preview.png)

*Real output of `python3 sheet_sync.py --demo`.*

## Features

- **Validates every row** against a schema before touching the database.
- Bad rows are reported and skipped. **One bad row doesn't sink the sync.**
- **Upserts by a business key** with SQLite `ON CONFLICT`.
- Running the same sync twice is a **no-op**.

## How it works

Hand-edited sheets bring blank required fields, dates typed as text, and duplicate rows. Validation runs first, then a single upsert per valid row keyed on `--key`.

## Usage

```bash
python3 sheet_sync.py data.csv --db metrics.sqlite --table campaigns --key campaign_id
python3 sheet_sync.py --demo
```

## Run it

```bash
python3 sheet_sync.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`sheet_sync.py`](sheet_sync.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
