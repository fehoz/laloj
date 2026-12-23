# zirec

zirec audits click handlers on non-interactive elements such as `div` without a role, tab stop and key handler.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Mouse users can activate the element while keyboard and screen reader users cannot find it at all. The control styled as a button passes visual testing. The missing support shows only when someone puts the mouse away, so a whole feature is closed to some visitors.

## How it decides
It reports onclick on generic elements lacking role, tabindex and a keyboard event attribute; children of real buttons and links are not reported.

## Example
Input with the mistake:
```
<div class="btn" onclick="save()">Save</div>
```
The finding that `zirec app.html` prints:
```
app.html:1:1  clickable div is not reachable by keyboard
```

## Fix
Use a button element, which brings focus and key handling with it. It also announces the correct role without extra attributes.

## Usage
```sh
zirec app.html
zirec --strict views/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report even when role and tabindex are present |
| `--events LIST` | handler attributes treated as activation |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zirec
  run: zirec app.html
```

## Limits
Listeners attached from script files are invisible. Delegated handlers on containers cannot be told apart.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
