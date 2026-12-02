---
name: trip-cost-split
description: "Checks a group-trip split against the receipts. Use when telling friends what each part cost."
license: MIT
---

# Trip cost split

The parts add up to the trip total.

This is for Friends dividing a trip total. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste each line amount, then the total you want to state.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "name": "hotel",
      "amount": 300
    },
    {
      "name": "train",
      "amount": 120
    }
  ],
  "total": 420
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the lines and the total. Do not send it until the total matches.

Ask: Ship it, or change it?
