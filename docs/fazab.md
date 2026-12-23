# fazab

fazab finds `pattern` attributes whose regular expression is invalid under the flags browsers apply.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
An invalid pattern is ignored entirely, so the field accepts anything. Newer engines compile patterns with the v flag, which rejects unescaped characters such as a hyphen or slash in some class positions. The expression may work in a server language, so bad values flow on to the server unchecked.

## How it decides
It compiles each pattern as browsers do and reports syntax errors; both input pattern and type restrictions are considered together.

## Example
Input with the mistake:
```
<input name="user" pattern="[a-z-_]+">
```
The finding that `fazab register.html` prints:
```
register.html:1:29  pattern is invalid with the v flag: unescaped - in class
```

## Fix
Escape the special characters in the class and test the pattern in a current browser.

## Usage
```sh
fazab register.html
fazab --strict forms/*.html
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report redundant anchors |
| `--engine NAME` | choose the flag set to emulate |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: fazab
  run: fazab register.html
```

## Limits
It does not judge whether the pattern matches the intended values. Server side validation is out of scope.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
