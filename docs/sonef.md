# sonef

sonef detects inputs collecting personal data that lack a suitable `autocomplete` token.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Browsers and password managers cannot fill the field reliably, and people with motor or memory difficulties must retype details. WCAG asks for the purpose to be identifiable for common personal fields. The form works for the author, who types quickly, and the friction is felt most by returning customers.

## How it decides
It infers purpose from type, name and id and compares it with the autocomplete value, including invalid tokens; section and address type prefixes are accepted before the token.

## Example
Input with the mistake:
```
<input type="email" name="email">
<input type="password" name="new_password">
```
The finding that `sonef account.html` prints:
```
account.html:2:1  new password field should use autocomplete="new-password"
```

## Fix
Add the matching token, such as email, name, new-password or one-time-code. Try filling the form with a password manager to verify.

## Usage
```sh
sonef account.html
sonef --strict templates/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report autocomplete="off" on any field |
| `--map FILE` | custom name to token mapping |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: sonef
  run: sonef account.html
```

## Limits
Purpose is guessed from naming, so unusual names are missed. Fields about other people should not use these tokens.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
