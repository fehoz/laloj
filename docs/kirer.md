# kirer

kirer lints `<meta name="description">` tags that are duplicated within one page or shared by many pages.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Search engines may ignore repeated or conflicting descriptions and write their own snippet. A layout template often supplies one default that every page inherits. Nothing on screen shows which text is used, and the team learns of it from search result previews.

## How it decides
It collects descriptions per page and across pages and reports multiples and reused strings; property based social descriptions are not mixed into this count.

## Example
Input with the mistake:
```
<meta name="description" content="Welcome">
<meta name="description" content="Our pricing">
```
The finding that `kirer blog/` prints:
```
pricing.html:2:1  second description meta on the same page
```

## Fix
Keep one description per page and write it for that page's content. Generate the tag from page data rather than the layout.

## Usage
```sh
kirer blog/
kirer --max-shared 3 site/*.html
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--max-shared N` | pages allowed to share a description |
| `--min-length N` | warn about very short text |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: kirer
  run: kirer blog/
```

## Limits
Search engines choose snippets on their own, so a good tag is not guaranteed to appear. Content relevance is not assessed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
