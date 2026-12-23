# zamoc

zamoc finds `<link rel="preload">` entries missing a valid `as` value or `crossorigin` for fonts.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser cannot match the preloaded response with the later request and downloads the file twice. The hint meant to speed up the page slows it. Developer tools show a warning that is easy to overlook, and the wasted transfer is paid by every visitor.

## How it decides
It checks every preload link for an allowed as value and requires crossorigin when the value is font; module scripts need their own preload relation and are noted.

## Example
Input with the mistake:
```
<link rel="preload" href="/f/body.woff2" as="font">
```
The finding that `zamoc head.html` prints:
```
head.html:1:1  font preload without crossorigin is fetched twice
```

## Fix
Add crossorigin, even for fonts on the same origin, and use the correct as value.

## Usage
```sh
zamoc head.html
zamoc --strict templates/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report preloads never referenced in the page |
| `--format json` | emit findings as JSON lines |
| `--ignore HREF` | skip a resource |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: zamoc
  run: zamoc head.html
```

## Limits
References from external stylesheets are not followed. Timing benefit is not measured.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
