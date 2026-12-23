# tekev

tekev detects `aria-labelledby`, `aria-describedby` and `aria-controls` references to ids that do not exist.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A dangling reference gives no name or description, and the control may be announced as unlabelled. It happens when components are copied and the id suffix changes. Nothing visible differs on screen, so only assistive technology users experience the loss.

## How it decides
It splits each reference attribute into tokens and looks up every id in the same document; each missing token is reported separately with its attribute.

## Example
Input with the mistake:
```
<div role="dialog" aria-labelledby="dlg-title">
  <h2 id="dialog-title">Delete</h2>
</div>
```
The finding that `tekev components/*.html` prints:
```
app.html:1:20  aria-labelledby refers to missing id dlg-title
```

## Fix
Correct the reference or give the target element that id. Component templates should derive both ids from one source.

## Usage
```sh
tekev components/*.html
tekev --strict app.html
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report empty target elements |
| `--attrs LIST` | extra reference attributes to check |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: tekev
  run: tekev components/*.html
```

## Limits
Elements inserted later by script are not known. References into shadow trees cannot be followed.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
