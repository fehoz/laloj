# radum

radum finds `<iframe>` elements without a `title` that describes the embedded content.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A screen reader announces only frame or a URL, so users cannot decide whether to enter it. Embedded maps, videos and payment fields are affected. The frame's visible content hides the omission, leaving users to tab into unknown content to find out.

## How it decides
It reports iframes with no title or an empty one, unless removed from the accessibility tree; a label supplied through ARIA attributes is accepted too.

## Example
Input with the mistake:
```
<iframe src="https://maps.example.com/embed"></iframe>
```
The finding that `radum embed.html` prints:
```
embed.html:1:1  iframe has no title
```

## Fix
Add a short title such as "Map of our office". Describe the purpose rather than the service that supplies it.

## Usage
```sh
radum embed.html
radum --strict pages/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also reject generic titles like "iframe" |
| `--words LIST` | generic titles to reject |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: radum
  run: radum embed.html
```

## Limits
The content inside the frame is not audited. Frames created by third party scripts are unseen.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
