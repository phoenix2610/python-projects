# Ticket Triage

Route new tickets by keyword rules, set labels, and nudge whatever has gone stale.

![Ticket Triage preview](preview.png)

*Real output of `python3 ticket_triage.py --demo`.*

## Features

- Rules match **title + body**, and the **first match wins within each category**, so a team label and a priority label don't conflict.
- **Severity keywords** ("prod is down", "data loss", "security") raise the priority regardless of the team.
- **Staleness is separate**: a correctly triaged ticket that nobody has touched gets a nudge, not a re-triage.

## How it works

Rule groups are evaluated independently, and their labels are merged. Severity overrides are applied last.

## Usage

```bash
python3 ticket_triage.py tickets.json --rules rules.json
python3 ticket_triage.py --demo
```

## Run it

```bash
python3 ticket_triage.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`ticket_triage.py`](ticket_triage.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
