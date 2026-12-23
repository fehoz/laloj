# gijef

gijef finds pages with a late or missing `<meta charset>` declaration within the first 1024 bytes.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser guesses the encoding, and a declaration that comes after the prescan window may force a reparse or be missed. Accented letters and symbols turn into garbled pairs. Local files often display correctly by luck, which leads to intermittent reports from some visitors.

## How it decides
It measures the byte offset of the charset declaration and checks that it names utf-8; byte order marks are recognised as declaring the encoding.

## Example
Input with the mistake:
```
<head>
<title>Menu</title>
</head>
```
The finding that `gijef page.html` prints:
```
page.html:1:1  no charset declaration in the first 1024 bytes
```

## Fix
Put <meta charset="utf-8"> as the first element inside head. Keep comments and scripts after this element.

## Usage
```sh
gijef page.html
gijef --strict dist/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require it to be the first child of head |
| `--allow-header` | accept that the server sends the charset |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: gijef
  run: gijef page.html
```

## Limits
HTTP headers that override the meta tag are not visible. File bytes are not checked for matching encoding.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
