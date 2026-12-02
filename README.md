# listing-rule-copy

Guests copying house rules from the listing.

Every rule is a line from the listing. No extra rule.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/listing-rule-copy
```

Manual:

```bash
cp -r skills/listing-rule-copy ~/.claude/skills/listing-rule-copy
```

## Command

```bash
python skills/listing-rule-copy/scripts/check.py check skills/listing-rule-copy/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
