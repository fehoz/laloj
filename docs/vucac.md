# vucac

vucac finds `<iframe>` sandbox settings that combine `allow-scripts` with `allow-same-origin` for same-origin content.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A framed page with both rights can reach its parent and remove the sandbox attribute, so the restriction protects nothing. The markup appears cautious because a sandbox is present. The escape needs hostile content, which normal testing lacks, leaving a false impression that the content is contained.

## How it decides
It reports sandbox values holding both tokens where the source is relative, same host or srcdoc; token order and letter case do not change the result.

## Example
Input with the mistake:
```
<iframe src="/user-content/1"
  sandbox="allow-scripts allow-same-origin"></iframe>
```
The finding that `vucac widget.html` prints:
```
widget.html:2:3  sandbox can be removed by the framed page
```

## Fix
Serve untrusted content from a separate origin or drop one of the two tokens. Review what the framed page really needs.

## Usage
```sh
vucac widget.html
vucac --strict app/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report the pair regardless of origin |
| `--host NAME` | host treated as same origin |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: vucac
  run: vucac widget.html
```

## Limits
Origin is judged from the URL text only. Redirects may move the frame elsewhere.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
