# budef

budef checks file upload inputs in forms that lack `enctype="multipart/form-data"`.

It is one of the checks for HTML pages specified in the laloj collection.

## Why
With the default encoding only the file name is sent, so the upload arrives empty. The server may accept the request and store nothing. The file picker works normally, which makes the form appear correct, and users only learn of it when support asks again.

## How it decides
It finds input elements of type file and inspects the encoding and method of the owning form, including those linked by the form attribute; submit buttons that override the encoding are taken into account.

## Example
Input with the mistake:
```
<form method="post" action="/avatar">
  <input type="file" name="photo">
</form>
```
The finding that `budef upload.html` prints:
```
upload.html:2:3  file input in a form without multipart encoding
```

## Fix
Add enctype="multipart/form-data" and use method post. Confirm on the server that the received file has content.

## Usage
```sh
budef upload.html
budef --strict admin/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require an accept attribute |
| `--format json` | emit findings as JSON lines |
| `--ignore-id ID` | skip script handled inputs |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: budef
  run: budef upload.html
```

## Limits
Uploads sent by fetch with FormData do not need the attribute. Server side size limits are not checked.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
