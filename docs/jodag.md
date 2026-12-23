# jodag

jodag detects documents that start without `<!DOCTYPE html>` and fall into quirks mode.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Quirks mode changes box sizing, table inheritance and line heights to imitate old browsers. Layout differs subtly from pages that declare standards mode. A stray comment or template output before the doctype can cause the same effect in some setups, so developers chase small spacing bugs for hours.

## How it decides
It reports a missing, legacy or misplaced doctype at the start of the file; comments are allowed before the doctype without a finding.

## Example
Input with the mistake:
```
<html>
<head><title>Shop</title></head>
```
The finding that `jodag index.html` prints:
```
index.html:1:1  missing doctype, page renders in quirks mode
```

## Fix
Add <!DOCTYPE html> as the very first line of the document. Then review the layout, since some boxes may change size.

## Usage
```sh
jodag index.html
jodag --ignore-partials templates/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--ignore-partials` | skip files without an html element |
| `--strict` | reject legacy doctype strings |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: jodag
  run: jodag index.html
```

## Limits
Template output added at runtime before the file is not seen. It does not list the resulting layout differences.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
