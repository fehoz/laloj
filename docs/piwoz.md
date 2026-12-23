# piwoz

piwoz lints `aria-hidden="true"` applied to elements that are focusable or contain focusable children.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Keyboard focus can land on content that the screen reader is told does not exist, so the user hears silence or confusion. This often follows hiding an off-screen menu. It cannot be noticed with a mouse, so the confusion is noticed only by keyboard users who listen.

## How it decides
It finds hidden subtrees and reports links, buttons, inputs or positive tabindex elements within them without inert or negative tabindex; ancestors are walked so that nested content is covered.

## Example
Input with the mistake:
```
<div aria-hidden="true">
  <a href="/admin">Admin</a>
</div>
```
The finding that `piwoz nav.html` prints:
```
nav.html:2:3  focusable link inside an aria-hidden subtree
```

## Fix
Use the inert or hidden attribute, or remove the content from the tab order. Tab through the closed menu to confirm nothing receives focus.

## Usage
```sh
piwoz nav.html
piwoz --strict site/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include elements disabled by script hints |
| `--format json` | emit findings as JSON lines |
| `--ignore-id ID` | skip a subtree |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: piwoz
  run: piwoz nav.html
```

## Limits
Visibility set by CSS is unknown, and display none content is safe in practice. State toggled by script is not evaluated.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
