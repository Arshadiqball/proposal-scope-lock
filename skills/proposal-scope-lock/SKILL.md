---
name: proposal-scope-lock
description: "Keeps in-scope lines copied from the agreed scope and rejects new scope. Use when writing a proposal, a statement of work, or a scope section."
license: MIT
---

# Proposal scope lock

Every in-scope line is copied from the agreed scope.

This is for People writing a proposal. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the agreed scope. Copy only the lines that are in it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "scope": "Design the invoice form. Ship the total check.",
  "lines": [
    "Design the invoice form",
    "Ship the total check"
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

Show the in-scope lines.

Ask: Ship it, or change it?
