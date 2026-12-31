# incident-comms-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check incident-comms-check`. This repository is archived.

Validate incident communication drafts for impact, ETA, and owner clarity.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `unknown-impact` | high | Impact is not clear | State affected users, tenants, or functions |
| `missing-eta` | medium | ETA is missing | Provide next update time or recovery estimate |
| `ownerless-update` | low | Communication owner is missing | Assign a comms owner |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/incident-comms-check.git
cd incident-comms-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
incident update impact unknown eta missing owner none
```

```bash
incident-comms-check examples/sample.txt
```

```text
# incident-comms-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `unknown-impact` in `line:1`: impact is not clear
  - recommendation: state affected users, tenants, or functions
- **medium** `missing-eta` in `line:1`: ETA is missing
  - recommendation: provide next update time or recovery estimate
- **low** `ownerless-update` in `line:1`: communication owner is missing
  - recommendation: assign a comms owner
```

A record that passes every check looks like this:

```text
incident update impact 420 users eta 30m owner support-lead
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/incident_comms_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
