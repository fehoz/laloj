# fenez

fenez audits radio buttons that share a label group but use different `name` values.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Radios are exclusive only within one name, so visitors can select several answers that should be alternatives. The server receives contradictory data. Each input looks correct on its own, and the grouping is visual only, and the fault is found when results fail to add up.

## How it decides
It groups radios by fieldset or containing group role and reports groups with more than one name; disabled controls are excluded because they submit nothing.

## Example
Input with the mistake:
```
<fieldset>
 <input type="radio" name="size-s">
 <input type="radio" name="size-m">
</fieldset>
```
The finding that `fenez survey.html` prints:
```
survey.html:3:2  radios in one fieldset use different names
```

## Fix
Give every option in the set the same name and distinct values. Check that only one option can stay selected at once.

## Usage
```sh
fenez survey.html
fenez --strict quiz/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report a name shared across two fieldsets |
| `--format json` | emit findings as JSON lines |
| `--ignore-id ID` | skip a group |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: fenez
  run: fenez survey.html
```

## Limits
Fieldsets that hold two separate questions are reported and need splitting. Radios without any grouping element are not judged.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
