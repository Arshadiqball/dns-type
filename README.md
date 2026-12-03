# dns-type

People choosing a DNS record type.

The type is A, AAAA, CNAME, or TXT.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dns-type
```

Manual:

```bash
cp -r skills/dns-type ~/.claude/skills/dns-type
```

## Command

```bash
python skills/dns-type/scripts/check.py check skills/dns-type/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
