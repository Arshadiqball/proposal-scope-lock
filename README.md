# proposal-scope-lock

People writing a proposal.

Every in-scope line is copied from the agreed scope.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/proposal-scope-lock
```

Manual:

```bash
cp -r skills/proposal-scope-lock ~/.claude/skills/proposal-scope-lock
```

## Command

```bash
python skills/proposal-scope-lock/scripts/check.py check skills/proposal-scope-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
