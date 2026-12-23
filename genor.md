# genor

genor checks `viewport` meta tags that disable or limit pinch zoom.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Settings such as user-scalable=no or a maximum-scale of 1 stop people enlarging small text. Some browsers override them and others obey. The page looks tidy in a mobile preview, so the restriction goes unnoticed, and users with low vision cannot read the content comfortably.

## How it decides
It parses the viewport content list and reports zoom disabling values and maximum scales below the threshold; repeated viewport tags are all inspected in order.

## Example
Input with the mistake:
```
<meta name="viewport"
  content="width=device-width, user-scalable=no">
```
The finding that `genor index.html` prints:
```
index.html:2:3  viewport disables zooming
```

## Fix
Remove user-scalable and maximum-scale and keep width=device-width, initial-scale=1. Then pinch to zoom on a phone to confirm.

## Usage
```sh
genor index.html
genor --min-scale 2 public/*.html
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--min-scale N` | lowest acceptable maximum-scale |
| `--strict` | report any maximum-scale |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: genor
  run: genor index.html
```

## Limits
Zoom blocked by scripts or touch-action styles is not seen. It does not test reflow at large sizes.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
