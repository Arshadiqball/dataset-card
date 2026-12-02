# dataset-card

People publishing a dataset.

License is one of the allowed values. Unknown requires the words license unclear. Known limits are written.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dataset-card
```

Manual:

```bash
cp -r skills/dataset-card ~/.claude/skills/dataset-card
```

## Command

```bash
python skills/dataset-card/scripts/check.py check skills/dataset-card/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
