# diwap

diwap checks structured data in `<script type="application/ld+json">` blocks for JSON that does not parse or lacks `@context`.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
A single trailing comma or unescaped quote makes search engines discard the whole block, and rich results disappear. The page renders normally. Template variables containing quotes are a frequent source, and the loss is noticed only when traffic from results drops.

## How it decides
It parses each block as strict JSON and requires a context and type on top level objects; arrays and graph containers are handled as top level values.

## Example
Input with the mistake:
```
<script type="application/ld+json">
{"@type": "Product", "name": "Lamp",}
</script>
```
The finding that `diwap product.html` prints:
```
product.html:2:36  invalid JSON-LD: trailing comma
```

## Fix
Generate the block with a JSON serialiser and include @context and @type. Check the output with a validator before release.

## Usage
```sh
diwap product.html
diwap --strict shop/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report unknown type names |
| `--format json` | emit findings as JSON lines |
| `--ignore-templates` | skip blocks with template tags |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: diwap
  run: diwap product.html
```

## Limits
It does not validate properties against any vocabulary rules for rich results. Data injected by script is missed.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
