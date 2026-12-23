# ricas

ricas lints `autoplay` on media that is not muted or offers no way to pause.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Browsers usually block unmuted autoplay, and where it plays it talks over screen readers and startles visitors. Looping motion with no controls cannot be stopped. A developer with autoplay already permitted hears it work, and many people leave the page at once to make it stop.

## How it decides
It reports autoplay elements lacking muted, and looping autoplay elements lacking controls; both audio and video elements are examined.

## Example
Input with the mistake:
```
<video autoplay loop src="promo.mp4"></video>
```
The finding that `ricas home.html` prints:
```
home.html:1:8  autoplay video is not muted and cannot be paused
```

## Fix
Add muted and playsinline, and provide controls or a visible pause button. Respect reduced motion preferences for decorative loops too.

## Usage
```sh
ricas home.html
ricas --strict site/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | forbid autoplay entirely |
| `--format json` | emit findings as JSON lines |
| `--allow-short N` | accept declared loops under N seconds |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: ricas
  run: ricas home.html
```

## Limits
Custom pause buttons wired by script are not recognised. Actual media duration is not read.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
