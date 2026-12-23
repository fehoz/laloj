# mikav

mikav checks `srcset` attributes that use width descriptors without a matching `sizes` attribute.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The browser then assumes the image fills the whole viewport and picks a far larger file than needed. Phones waste data while the page looks sharp. Nothing appears wrong in testing on a desktop, and the waste grows with every image in a gallery.

## How it decides
It reports img and source elements whose srcset uses w descriptors and lacks sizes, and mixed w and x descriptors; a sizes value of auto with lazy loading is accepted.

## Example
Input with the mistake:
```
<img alt="" src="a.jpg"
  srcset="a-400.jpg 400w, a-800.jpg 800w">
```
The finding that `mikav gallery.html` prints:
```
gallery.html:2:3  width descriptors need a sizes attribute
```

## Fix
Add sizes describing the rendered width at each breakpoint. Check which file the browser picked in developer tools.

## Usage
```sh
mikav gallery.html
mikav --strict pages/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | warn when sizes is just 100vw |
| `--format json` | emit findings as JSON lines |
| `--ignore-class NAME` | skip full bleed images |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: mikav
  run: mikav gallery.html
```

## Limits
It cannot compare sizes with the real layout. Image files are not opened to verify their widths.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
