# password-policy

People checking a minimum password length.

The minimum length is an integer from 12 to 128.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/password-policy
```

Manual:

```bash
cp -r skills/password-policy ~/.claude/skills/password-policy
```

## Command

```bash
python skills/password-policy/scripts/check.py check skills/password-policy/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
