# hejah

hejah finds `noindex` robots meta tags left in pages meant for production.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A tag copied from staging removes the page from search results. Traffic drops weeks later, after the crawler has revisited. The line is invisible to visitors and easy to leave in a shared head partial, and recovery can take weeks after the tag is removed.

## How it decides
It reports robots and googlebot meta tags containing noindex or none, except on paths listed as private; comma separated values are split before matching.

## Example
Input with the mistake:
```
<meta name="robots" content="noindex, nofollow">
```
The finding that `hejah dist/` prints:
```
index.html:1:1  production page asks search engines not to index it
```

## Fix
Remove the tag from public pages or emit it only for staging builds. Add a deployment test that fetches the public page.

## Usage
```sh
hejah dist/
hejah --allow /account,/preview public/*.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--allow LIST` | path prefixes where noindex is intended |
| `--strict` | also report nofollow |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: hejah
  run: hejah dist/
```

## Limits
The X-Robots-Tag response header is not visible from files. It cannot know which environment a file targets.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
