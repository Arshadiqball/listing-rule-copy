---
name: listing-rule-copy
description: "Checks a house-rules note against the listing text. Use when writing Airbnb or rental house rules into a trip note."
license: MIT
---

# Listing rules

Every rule is a line from the listing. No extra rule.

This is for Guests copying house rules from the listing. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "quiet hours",
    "no parties",
    "no smoking",
    "shoes off"
  ],
  "picked": [
    "quiet hours",
    "no parties",
    "no smoking"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
