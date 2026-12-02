---
name: dataset-card
description: "Requires source, license, size, and known limits. An unknown license must say the license is unclear. Use when writing a dataset card or a data sheet."
license: MIT
---

# Dataset card

License is one of the allowed values. Unknown requires the words license unclear. Known limits are written.

This is for People publishing a dataset. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the source you actually used and the license you can defend.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "source": "Our own labeled invoices from 2025.",
  "license": "CC-BY-4.0",
  "size": "400 rows",
  "known_limits": "English invoices only, no medical bills."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the card.

Ask: Ship it, or change it?
