# jirem

jirem lints fragment links such as `href="#pricing"` that have no matching `id` in the page.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Clicking does nothing, or jumps to the top, and skip links stop helping keyboard users. The anchor usually broke when a section was renamed. Nobody clicks every link during review, so the broken link can stay for many months.

## How it decides
It collects ids and legacy anchor names and compares them with each fragment only href; the special top fragment is always accepted.

## Example
Input with the mistake:
```
<a href="#pricing">Pricing</a>
<section id="prices"></section>
```
The finding that `jirem index.html` prints:
```
index.html:1:4  no element with id "pricing"
```

## Fix
Update the href or the id so they match exactly, including case. Click each entry once after renaming sections.

## Usage
```sh
jirem index.html
jirem --cross-page site/*.html
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--cross-page` | also resolve fragments on other given pages |
| `--allow LIST` | fragments handled by script routing |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: jirem
  run: jirem index.html
```

## Limits
Ids created by scripts after load are unknown. Text fragment links are not checked.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
