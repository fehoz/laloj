# sarag

sarag checks ARIA attributes that are not allowed on the element's role, such as `aria-checked` on a plain link.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
Assistive technology ignores or misreports unsupported states, so the intended information is lost. The attribute often survives a role change during refactoring. It looks like careful accessibility work in review, and users of assistive technology receive a false picture.

## How it decides
It determines each element's implicit or explicit role and compares its ARIA attributes with the supported set for that role; global states allowed on every element are always accepted.

## Example
Input with the mistake:
```
<a href="#" aria-checked="true">Dark mode</a>
```
The finding that `sarag widgets.html` prints:
```
widgets.html:1:13  aria-checked is not supported on role link
```

## Fix
Use a role that supports the state, such as switch on a button, or remove the attribute.

## Usage
```sh
sarag widgets.html
sarag --strict ui/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report redundant roles |
| `--format json` | emit findings as JSON lines |
| `--ignore-attr NAME` | skip an attribute |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: sarag
  run: sarag widgets.html
```

## Limits
Behaviour differs between screen readers and newer roles may be missing from the table. Keyboard support is not verified.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
