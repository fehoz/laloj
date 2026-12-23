# meruc

meruc checks `input` elements whose `list` attribute names no `datalist` element anywhere in the same HTML document.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser silently offers no suggestions when the reference is broken, so the field behaves like a plain text box. Visitors type values by hand and introduce spelling variants that pollute the data. The attribute is visible in the source, which leads a reviewer to assume that the suggestions work.

## How it decides
It reads every list attribute and looks for a datalist element carrying that id. A match on any other kind of element is reported as well, because only a datalist can supply suggestions.

## Example
Input with the mistake:
```
<input list="cities">
<datalist id="city-list"></datalist>
```
The finding that `meruc search.html` prints:
```
search.html:1:8  no datalist has the id "cities"
```

## Fix
Make the list value and the datalist id identical. Check in the browser that typing now shows the expected suggestions.

## Usage
```sh
meruc search.html
meruc --strict templates/*.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report datalists with no options |
| `--ignore-id ID` | skip lists that are filled by script |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: meruc
  run: meruc search.html
```

## Limits
Datalists inserted by script after loading are not visible to the check. It also cannot judge whether the offered options are complete or correct for the field.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
