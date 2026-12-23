# zejam

zejam lints inline event handler attributes and `javascript:` URLs that a strict content security policy would block.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Adding a policy later breaks every such button and link at once, and until then they widen the room for injection. Handlers scattered through templates are hard to inventory. They work perfectly today, and the cost of the change grows with every template.

## How it decides
It lists on-prefixed attributes and href or action values beginning with the javascript scheme; style attributes are left to a separate concern.

## Example
Input with the mistake:
```
<a href="javascript:void(0)" onclick="go()">Next</a>
```
The finding that `zejam templates/` prints:
```
index.html:1:4  javascript: URL would be blocked by a strict policy
```

## Fix
Move handlers into script files and use buttons for actions that do not navigate. Migrate one template at a time and test each.

## Usage
```sh
zejam templates/
zejam --strict index.html
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report inline script elements without a nonce |
| `--summary` | count findings per page |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zejam
  run: zejam templates/
```

## Limits
It does not read the site's actual policy. Handlers added with addEventListener are fine and ignored.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
