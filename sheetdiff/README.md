# Sheet Diff

Diff two spreadsheets cell by cell and print what actually changed.

![Sheet Diff preview](preview.png)

*Real output comparing two order sheets keyed by `Order ID`.*

## Features

- Reads **.xlsx** with only `zipfile` and ElementTree, including the shared-strings table. Also reads CSV.
- `--key` **matches rows by a column**, so a row inserted at the top is one added row instead of a shift of every row.
- Reports added rows, removed rows, and changed cells with old and new values.

## How it works

A workbook is a zip of XML files. Cells reference a shared string table by index. Rows are matched by key, and each column is then compared.

## Usage

```bash
python3 sheetdiff.py q1-old.xlsx q1-new.xlsx --key "Order ID"
python3 sheetdiff.py before.csv after.csv --sheet Sheet1
```

## Run it

```bash
python3 sheetdiff.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`sheetdiff.py`](sheetdiff.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
