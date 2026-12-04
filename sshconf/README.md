# SSH Config Manager

Read, edit and test `~/.ssh/config` without hand-editing it and hoping.

![SSH Config Manager preview](preview.png)

*Real `ls` output after adding a `prod` host behind a bastion.*

## Features

- `ls`, `add`, `rm` and `test` subcommands.
- `add` takes host, user, key and **jump host** flags.
- **Atomic rewrites** with a **timestamped backup** on every edit.
- `test` does a TCP connect and tries auth if `ssh` is installed.

## How it works

The config is parsed into host blocks, edited in memory, written to a temp file and renamed into place. A mangled ssh config is the mistake you discover when you most need to log in.

## Usage

```bash
python3 sshconf.py ls
python3 sshconf.py add prod --host 10.0.4.7 --user deploy --key ~/.ssh/deploy --jump bastion
python3 sshconf.py test prod
python3 sshconf.py rm old-box
```

## Run it

```bash
python3 sshconf.py --help
```

Needs Python 3.10+ and nothing else: standard library only.

## Files

| File | Purpose |
| --- | --- |
| [`sshconf.py`](sshconf.py) | The complete program |
| [`preview.png`](preview.png) | Captured output of a real run |
