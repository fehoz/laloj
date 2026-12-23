# lekec

lekec audits external `<script>` and stylesheet tags from third party hosts that have no `integrity` hash.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
If the host is compromised or the file changes, the altered code runs with full access to the page. Nothing warns the site owner. A versioned URL gives a false sense that the content is fixed, and every visitor is exposed for as long as it lasts.

## How it decides
It reports cross origin script and stylesheet links without integrity, and integrity without a crossorigin attribute; preload and module preload links are included as well.

## Example
Input with the mistake:
```
<script src="https://cdn.example.net/lib-2.1.js"></script>
```
The finding that `lekec index.html` prints:
```
index.html:1:1  third party script has no integrity attribute
```

## Fix
Add the hash of the exact file with crossorigin="anonymous", or host the file yourself. Update the hash whenever you upgrade the file.

## Usage
```sh
lekec index.html
lekec --allow-host static.example.com pages/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--allow-host HOST` | hosts treated as your own |
| `--strict` | require integrity on first party files too |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: lekec
  run: lekec index.html
```

## Limits
Hashes are not fetched and compared. Services that change their scripts by design cannot be pinned.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
