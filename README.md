# seed-column-allow

People writing seed data for a known table.

Every seed key is a column on the table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/seed-column-allow
```

Manual:

```bash
cp -r skills/seed-column-allow ~/.claude/skills/seed-column-allow
```

## Command

```bash
python skills/seed-column-allow/scripts/check.py check skills/seed-column-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
