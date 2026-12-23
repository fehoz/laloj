# gital

gital lints numeric identifiers entered through `type="number"`, such as card numbers, postcodes or verification codes.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Number inputs strip leading zeros in scripts, allow scientific notation and change value when the mouse wheel scrolls. A postcode or code gets corrupted without notice. The digit keyboard on phones makes the choice look right, so orders fail for some customers and not others.

## How it decides
It reports number inputs whose name or autocomplete suggests an identifier rather than a quantity; controls with a step or unit are treated as real quantities.

## Example
Input with the mistake:
```
<input type="number" name="zip">
```
The finding that `gital pay.html` prints:
```
pay.html:1:1  zip is an identifier but uses type number
```

## Fix
Use type="text" with inputmode="numeric" and a pattern when needed. Validate the value again on the server side.

## Usage
```sh
gital pay.html
gital --names zip,cvc,otp forms/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--names LIST` | name fragments treated as identifiers |
| `--strict` | also report telephone numbers |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: gital
  run: gital pay.html
```

## Limits
Quantities with unusual names are not confused, but identifiers with unusual names are missed. Validation logic is not inspected.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
