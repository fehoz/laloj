# hohib

hohib audits links whose text is generic, such as "click here" or "read more", with no other accessible context.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Screen reader users often list links on their own, where ten entries saying read more are useless. Search engines learn little from them too. In the visual layout the nearby heading gives the meaning, but none of that helps someone reading a list of links.

## How it decides
It compares each link's accessible name with a phrase list and accepts names extended by aria-label or aria-describedby; matching ignores letter case and trailing arrows.

## Example
Input with the mistake:
```
<p>Our report is out. <a href="/r">Click here</a></p>
```
The finding that `hohib blog.html` prints:
```
blog.html:1:23  link text "Click here" does not describe its target
```

## Fix
Write link text that names the destination or action. Reading the link alone should still make sense.

## Usage
```sh
hohib blog.html
hohib --phrases "read more,here,more" content/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--phrases LIST` | generic phrases to report |
| `--strict` | also report identical text with different targets |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: hohib
  run: hohib blog.html
```

## Limits
The phrase list is language specific. It cannot judge whether other text describes the target well.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
