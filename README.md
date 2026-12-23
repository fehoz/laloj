# laloj

laloj is a collection of linter check specifications for HTML pages: invalid nesting, form submission faults, assistive technology barriers, misleading metadata and slow loading resources.

## About
The collection is meant for anyone who writes or generates markup, including template authors, content teams and front end developers. Browsers repair broken HTML quietly, so a page can look fine while its structure, forms or metadata behave quite differently from the source. Each check targets one concrete fault. Topics range over element nesting, form controls, keyboard and screen reader access, tables, media, resource hints, security attributes and the information that search engines and social previews read from the document head.

## Conventions
Every result is reported as file, line, column and a plain sentence. A run finishes with status 0 for no findings, 1 when findings exist and 2 when input cannot be decoded as text. Accessibility barriers and data loss risks are errors, while optimisation advice is a warning. Lines refer to the source template as given, and results are grouped per page in document order. An HTML comment directly before an element can suppress one concern for that element, and suppressions are listed in verbose mode.

A finding is one line, for example from `befif`:
```
media.html:1:1  video has no captions track
```

## How to read a check page
Read the fault statement first, then the reasons, which describe what a visitor actually experiences. The detection paragraph says which elements and attributes are read. Use the snippet to confirm that your case matches before applying the fix, and check the limits for dynamic content.

The example on the `befif` page starts from this input:
```
<video controls>
  <source src="intro.mp4" type="video/mp4">
</video>
```
and every check is specified with the same command form and exit codes:
```sh
befif media.html
echo $?   # 0 clean, 1 findings, 2 unreadable input
```

## Selected checks
- [befif](https://raw.githubusercontent.com/fehoz/laloj/main/docs/befif.md)
- [budef](https://raw.githubusercontent.com/fehoz/laloj/main/docs/budef.md)
- [gijef](https://raw.githubusercontent.com/fehoz/laloj/main/gijef.md)
- [hejah](https://raw.githubusercontent.com/fehoz/laloj/main/docs/hejah.md)
- [jodag](https://raw.githubusercontent.com/fehoz/laloj/main/docs/jodag.md)
- [kirer](https://raw.githubusercontent.com/fehoz/laloj/main/docs/kirer.md)
- [lekec](https://raw.githubusercontent.com/fehoz/laloj/main/lekec.md)
- [lujac](https://raw.githubusercontent.com/fehoz/laloj/main/lujac.md)
- [nokad](https://raw.githubusercontent.com/fehoz/laloj/main/nokad.md)
- [piwoz](https://raw.githubusercontent.com/fehoz/laloj/main/docs/piwoz.md)
- [radum](https://raw.githubusercontent.com/fehoz/laloj/main/radum.md)
- [vucac](https://raw.githubusercontent.com/fehoz/laloj/main/docs/vucac.md)
- [zirec](https://raw.githubusercontent.com/fehoz/laloj/main/zirec.md)

## Scope
The checks examine static markup and do not run scripts, apply stylesheets or submit forms. Pages assembled entirely in the browser need to be captured as rendered HTML first. Passing the set does not amount to a full accessibility or search audit.

## FAQ
**Do the checks work on server templates?**
Mostly yes, with template tags treated as opaque text. A finding that depends on a value filled at runtime is skipped.

**Is valid HTML required for a clean run?**
No. These are targeted checks, and a page can pass all of them while still failing a full conformance validator.

**Can a whole directory be scanned?**
Yes, directory arguments are searched for .html and .htm files, and each page is judged on its own.

## Status
The pages in this repository are specifications. They state what each check reports and why; no packaged release exists.

## License
MIT. See `LICENSE`.
