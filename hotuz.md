# hotuz

hotuz detects `<meta http-equiv="refresh">` with a delay that redirects or reloads the page unexpectedly.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A timed refresh can move visitors away while they are still reading, breaks the back button and resets screen reader position. WCAG treats such timing as a barrier. Developers who read quickly do not notice, while they cannot pause or extend the time given.

## How it decides
It parses the content value and reports nonzero delays and reloads of the same page; a url part that equals the page itself counts as a reload.

## Example
Input with the mistake:
```
<meta http-equiv="refresh" content="5; url=/home">
```
The finding that `hotuz status.html` prints:
```
status.html:1:1  page redirects after 5 seconds
```

## Fix
Use a server redirect, or let the visitor choose with a normal link. Offer a control to refresh data instead.

## Usage
```sh
hotuz status.html
hotuz --allow-zero public/*.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--allow-zero` | accept immediate redirects |
| `--strict` | report every refresh |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: hotuz
  run: hotuz status.html
```

## Limits
Redirects performed by scripts or response headers are not examined. Dashboards may want reloads and need suppression.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
