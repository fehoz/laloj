# kuded

kuded finds block elements placed inside `<p>`, which makes the parser close the paragraph early.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser ends the paragraph when it meets a div, list or table, leaving an empty paragraph and unstyled text after it. Margins and selectors behave strangely. The source indentation still shows the block as a child, and styling meant for the paragraph skips the trailing text.

## How it decides
It reads the source tokens and reports block level start tags that appear while a paragraph is open Lists, headings, tables and forms are all on the list.

## Example
Input with the mistake:
```
<p>Options:
  <ul><li>One</li></ul>
</p>
```
The finding that `kuded pages/` prints:
```
about.html:2:3  ul implicitly closes the paragraph opened on line 1
```

## Fix
Close the paragraph before the block element or use a div as the container. Validate the fragment again to confirm no stray tags remain.

## Usage
```sh
kuded pages/
kuded --strict about.html
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report the stray closing p tag |
| `--format json` | emit findings as JSON lines |
| `--ignore-templates` | skip content inside template elements |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: kuded
  run: kuded pages/
```

## Limits
Fragments that are inserted by script are not parsed in context. It does not repair the markup.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
