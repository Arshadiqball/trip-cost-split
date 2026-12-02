# trip-cost-split

Friends dividing a trip total.

The parts add up to the trip total.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/trip-cost-split
```

Manual:

```bash
cp -r skills/trip-cost-split ~/.claude/skills/trip-cost-split
```

## Command

```bash
python skills/trip-cost-split/scripts/check.py check skills/trip-cost-split/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
