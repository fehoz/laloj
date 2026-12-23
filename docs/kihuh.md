# kihuh

kihuh checks groups of radio buttons or checkboxes that have no `fieldset` and `legend` or named group role.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Screen reader users hear the option labels without the question they answer, such as yes and no with nothing before them. The visible heading above helps only sighted visitors. Visual review finds the layout complete, so the form is impossible to complete with confidence.

## How it decides
It finds sets of controls sharing a name and requires a fieldset with legend or a group or radiogroup role with an accessible name; buttons that share a name across containers are treated as one set.

## Example
Input with the mistake:
```
<p>Newsletter?</p>
<input type="radio" name="n" id="y"><label for="y">Yes</label>
<input type="radio" name="n" id="x"><label for="x">No</label>
```
The finding that `kihuh forms/*.html` prints:
```
signup.html:2:1  radio group n has no group label
```

## Fix
Wrap the options in a fieldset and put the question in its legend. Listen with a screen reader to confirm the question is announced.

## Usage
```sh
kihuh forms/*.html
kihuh --min-size 2 signup.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--min-size N` | smallest group that needs a label |
| `--strict` | require fieldset rather than ARIA roles |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: kihuh
  run: kihuh forms/*.html
```

## Limits
A single checkbox with a full sentence label is fine and skipped. It cannot judge whether the legend text is meaningful.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
