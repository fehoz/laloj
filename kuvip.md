# kuvip

kuvip detects `hreflang` alternate links that lack a self reference or use invalid codes such as `en-UK`.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Search engines ignore the whole set when entries are inconsistent, so the wrong language or region is shown to visitors. UK is not the region code for the United Kingdom, GB is. The markup looks plausible to everyone on the team, so the effort spent on translation is partly wasted.

## How it decides
It reads alternate links, validates language and region codes and checks that the page lists itself; script subtags such as Hans are accepted when well formed.

## Example
Input with the mistake:
```
<link rel="alternate" hreflang="en-UK"
  href="https://example.com/uk/">
```
The finding that `kuvip locales/*.html` prints:
```
index.html:1:23  en-UK is not a valid language and region code
```

## Fix
Use ISO codes such as en-GB and include a link for the current page. Keep the set identical across all translated pages.

## Usage
```sh
kuvip locales/*.html
kuvip --strict index.html
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require an x-default entry |
| `--base URL` | canonical base used to find the self reference |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: kuvip
  run: kuvip locales/*.html
```

## Limits
Return links on the other pages are checked only when those files are passed in. URLs are not fetched.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
