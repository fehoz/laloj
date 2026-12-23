# cejin

cejin checks HTML for interactive elements nested inside other interactive elements, such as a button inside a link.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The content model forbids this nesting, and browsers and screen readers resolve the clash in different ways. A click may trigger both actions or neither, and keyboard users meet two tab stops for one control. The page looks normal, so the structure is rarely questioned.

## How it decides
It walks the element tree and reports buttons, links, inputs or labels with controls that appear as descendants of a link or button; elements with an interactive role attribute are included as well.

## Example
Input with the mistake:
```
<a href="/buy">
  <button>Buy now</button>
</a>
```
The finding that `cejin site/*.html` prints:
```
index.html:2:3  button is nested inside a link
```

## Fix
Choose one element for the action and style it to look as intended. A styled link is usually right for navigation between pages.

## Usage
```sh
cejin site/*.html
cejin --strict index.html
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report elements with tabindex inside links |
| `--format json` | emit findings as JSON lines |
| `--ignore TAG` | skip a custom element |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: cejin
  run: cejin site/*.html
```

## Limits
Custom elements that render controls inside their shadow tree are not seen. Nesting produced by script is outside its view.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
