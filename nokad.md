# nokad

nokad detects `loading="lazy"` on the main above-the-fold image.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Lazy loading delays the request until layout is known, which slows the largest visible element and hurts the perceived load. The attribute is often added to every image by a helper. Fast connections hide the delay, and field measurements later show a poor result.

## How it decides
It treats the first large image or one marked with high fetch priority as the hero and reports lazy loading on it; images inside picture elements are judged by their img child.

## Example
Input with the mistake:
```
<header>
 <img src="hero.jpg" loading="lazy" alt="Harbour">
</header>
```
The finding that `nokad landing.html` prints:
```
landing.html:2:22  first image on the page is lazy loaded
```

## Fix
Remove loading="lazy" from the hero and consider fetchpriority="high". Lazy loading still suits images far down the page.

## Usage
```sh
nokad landing.html
nokad --first-n 1 pages/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--first-n N` | number of leading images to treat as visible |
| `--strict` | require fetchpriority on the hero |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: nokad
  run: nokad landing.html
```

## Limits
Which image is visible depends on screen size and styles that are not evaluated. Background images are ignored.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
