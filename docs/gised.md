# gised

gised checks `<template>`-free pages for void elements written with closing tags or non-void elements written self-closing.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
HTML ignores the slash in a self-closed div or span, so the element stays open and swallows its siblings. Layout nests in unexpected ways. Authors used to XML or JSX write it naturally, and the resulting layout bug is hard to trace to one slash.

## How it decides
It reads source tokens and reports self-closing syntax on non-void HTML elements and end tags for void elements, excluding SVG and MathML content; elements inside foreign content follow XML rules and are skipped.

## Example
Input with the mistake:
```
<div class="spacer" />
<p>Footer</p>
```
The finding that `gised partials/` prints:
```
page.html:1:1  div cannot be self closed and remains open
```

## Fix
Write an explicit closing tag for every non-void element. Run the page through a validator to confirm the tree.

## Usage
```sh
gised partials/
gised --strict page.html
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report slashes on void elements |
| `--fix-preview` | show the corrected tags |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: gised
  run: gised partials/
```

## Limits
Component templates compiled by a framework follow their own rules and should be excluded. The resulting tree is not displayed.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
