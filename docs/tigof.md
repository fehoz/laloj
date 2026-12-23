# tigof

tigof lints form controls without a `name` attribute inside forms that submit natively.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser omits unnamed controls from the submitted data, so the server never receives what the visitor typed. There is no error on either side. An id is present for the label, which makes the input look fully wired, and the bug is often blamed on the backend service.

## How it decides
It reports input, select and textarea elements within a form that have no name, excluding buttons; controls associated through the form attribute are included.

## Example
Input with the mistake:
```
<form method="post">
  <input id="email" type="email">
  <button>Send</button>
</form>
```
The finding that `tigof contact.html` prints:
```
contact.html:2:3  email input has no name and will not be submitted
```

## Fix
Add a name attribute matching the field the server expects. Submit the form once and inspect the request body.

## Usage
```sh
tigof contact.html
tigof --strict forms/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also check forms with inline submit handlers |
| `--ignore-id ID` | skip a helper control |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: tigof
  run: tigof contact.html
```

## Limits
Forms read entirely by script may not need names. It does not know the server's expected field list.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
