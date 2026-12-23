# pucic

pucic detects forms that lack a `method` while containing a password field, so credentials are sent in the URL.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A form without a method submits with GET, placing every value in the address bar, browser history and server logs. It happens whenever the script meant to intercept submission fails to load. Testing with working JavaScript never shows it, and the leak is found only by someone reading the logs.

## How it decides
It reports forms with a password input whose method is missing or set to get; autocomplete hints for passwords are used to confirm the field type.

## Example
Input with the mistake:
```
<form action="/session">
  <input type="password" name="pw">
</form>
```
The finding that `pucic login.html` prints:
```
login.html:1:1  form with a password field submits by GET
```

## Fix
Set method="post" on the form even when a script normally handles submission. Also serve the page and the endpoint over HTTPS only.

## Usage
```sh
pucic login.html
pucic --strict templates/*.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag fields named token or secret |
| `--fields LIST` | extra sensitive field names |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pucic
  run: pucic login.html
```

## Limits
It cannot see handlers that always prevent submission. Transport security is a separate concern.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
