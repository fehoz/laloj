# lujac

lujac finds positive `tabindex` values that override the natural focus order.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Elements with positive values are visited before everything else, in numeric order, so focus jumps around the page. Adding one field later breaks the sequence. The numbers seem like a tidy way to set order, and keyboard users have to fight the page to move around.

## How it decides
It reports any tabindex greater than zero; elements inside dialogs are judged by the same rule.

## Example
Input with the mistake:
```
<input tabindex="2" name="last">
<input tabindex="1" name="first">
```
The finding that `lujac page.html` prints:
```
page.html:1:8  positive tabindex 2 overrides document order
```

## Fix
Arrange elements in the desired order in the markup and use only 0 or -1.

## Usage
```sh
lujac page.html
lujac --strict templates/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag tabindex 0 on non-interactive elements |
| `--fix-preview` | show the elements in current tab order |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: lujac
  run: lujac page.html
```

## Limits
Visual order changed by CSS is not compared with source order. Script managed focus is outside its scope.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
