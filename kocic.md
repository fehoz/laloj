# kocic

kocic checks data tables whose header cells are written as `td` instead of `th`.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Screen readers cannot announce which column or row a value belongs to, so figures become a stream of numbers. Bold styling makes the first row look like a header. Sighted review is satisfied, and the report fails anyone who cannot see the layout.

## How it decides
It treats tables with several rows and columns as data tables unless marked presentational and requires at least one th; cells using the grid or table header role also count.

## Example
Input with the mistake:
```
<table>
 <tr><td><b>Plan</b></td><td><b>Price</b></td></tr>
 <tr><td>Basic</td><td>5</td></tr>
</table>
```
The finding that `kocic report.html` prints:
```
report.html:1:1  data table has no header cells
```

## Fix
Mark header cells with th and add scope for row and column headers. Add a caption so the table has a name as well.

## Usage
```sh
kocic report.html
kocic --min-rows 2 docs/*.html
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--min-rows N` | smallest table treated as data |
| `--strict` | require scope on every th |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: kocic
  run: kocic report.html
```

## Limits
Layout tables without the presentation role may be reported. Complex headers needing headers attributes are not verified.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
