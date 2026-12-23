# risuh

risuh finds `<button>` elements inside forms that omit `type` and therefore submit the form.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
The default button type is submit, so a toggle or close button sends the form when clicked or when Enter is pressed. Data is posted half filled. The author only intended to attach a click handler, losing whatever the visitor had typed into the page.

## How it decides
It reports buttons with no type attribute that have a form owner, when the form contains more than one button; buttons linked to a form by attribute are also considered.

## Example
Input with the mistake:
```
<form method="post">
  <button>Show password</button>
  <button type="submit">Pay</button>
</form>
```
The finding that `risuh checkout.html` prints:
```
checkout.html:2:3  button without type defaults to submit
```

## Fix
Write type="button" on buttons that do not submit. Press Enter inside a field to confirm the right action.

## Usage
```sh
risuh checkout.html
risuh --strict views/*.html
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report single buttons without type as well |
| `--fix-preview` | show the added attribute |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: risuh
  run: risuh checkout.html
```

## Limits
Handlers that call preventDefault hide the effect and are not analysed. Buttons added by script are unseen.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
