# Terraform Drift

Run a scheduled `terraform plan` and report resources that changed outside of code.

![Terraform Drift preview](preview.png)

*Real output of `python3 tf_drift.py --demo`.*

## Features

- Runs `terraform plan -detailed-exitcode` and then `terraform show -json` for a **structured diff**.
- Treats exit code 2 as "changes exist".
- Separates ordinary **updates** from **drift**: things deleted outside Terraform, or sensitive attributes changed by hand (tags, security group rules).

## How it works

It works from the plan JSON, not the coloured CLI output. Each resource change is classified, and drift is reported loudly.

## Usage

```bash
python3 tf_drift.py --dir ./infra
python3 tf_drift.py --demo
```

## Run it

```bash
python3 tf_drift.py --demo
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`tf_drift.py`](tf_drift.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
