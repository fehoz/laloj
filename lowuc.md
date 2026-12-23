# lowuc

lowuc checks pages for a missing, empty or duplicated `<title>` element across a site.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The title names the tab, the bookmark and the search result, and it is the first thing a screen reader announces. Identical titles make tabs and results indistinguishable. Each page reviewed alone looks fine, so visitors with several tabs cannot find the right one.

## How it decides
It reads the title of every given page and reports absent, empty or repeated values; titles that are only whitespace count as empty.

## Example
Input with the mistake:
```
<head>
<title></title>
</head>
```
The finding that `lowuc site/*.html` prints:
```
about.html:2:1  title is empty
```

## Fix
Give each page a short unique title that states its subject first. Put the site name after the page subject.

## Usage
```sh
lowuc site/*.html
lowuc --max-length 60 public/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--max-length N` | warn about longer titles |
| `--strict` | treat near duplicates differing only in case as equal |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: lowuc
  run: lowuc site/*.html
```

## Limits
Titles set by client side routing are not seen. Quality of wording is not judged.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
