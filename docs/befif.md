# befif

befif checks `<video>` elements with speech that provide no captions track.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Deaf and hard of hearing visitors get nothing from the audio, and many others watch muted. The video plays perfectly in testing. Captions are often promised for later and then forgotten, so the material is closed to part of the audience.

## How it decides
It requires a track element of kind captions on videos that have controls and are not muted loops; sources loaded by script are judged by the element's attributes.

## Example
Input with the mistake:
```
<video controls>
  <source src="intro.mp4" type="video/mp4">
</video>
```
The finding that `befif media.html` prints:
```
media.html:1:1  video has no captions track
```

## Fix
Add a track with kind="captions" pointing to a WebVTT file. Review the automatic captions before publishing them.

## Usage
```sh
befif media.html
befif --strict lessons/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require a srclang on every track |
| `--ignore-id ID` | skip silent footage |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: befif
  run: befif media.html
```

## Limits
It cannot hear whether the video contains speech. Captions burned into the picture are not detectable.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
