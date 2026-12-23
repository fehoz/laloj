# ratik

ratik checks `<script>` tags in `<head>` that block rendering because they lack `defer`, `async` or `type="module"`.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser stops building the page while it downloads and runs the script, so visitors stare at a blank screen on slow networks. Local servers respond so fast that nobody notices. Each new tag adds delay, and the delay is worst for visitors on old phones.

## How it decides
It reports external classic scripts in head without a loading attribute; inline scripts without a source are not reported here.

## Example
Input with the mistake:
```
<head>
<script src="app.js"></script>
</head>
```
The finding that `ratik index.html` prints:
```
index.html:2:1  app.js blocks rendering
```

## Fix
Add defer to keep execution order, or async for independent scripts. Measure first render before and after the change.

## Usage
```sh
ratik index.html
ratik --allow polyfill.js public/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--allow NAME` | scripts that must run before rendering |
| `--strict` | include scripts at the top of body |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: ratik
  run: ratik index.html
```

## Limits
It does not measure load time. Scripts that call document.write cannot simply be deferred.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
