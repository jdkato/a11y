# A11y

[Vale](https://vale.sh) styles for accessible writing: the parts of
[WCAG 2.2](https://www.w3.org/TR/WCAG22/) that live in the text and markup of
a page rather than in its presentation. Alt text, link text, heading
structure, table headers, instructions that rely on color or position, and
reading level, with an inclusive-language word list beside them.

Works on [Markdown](https://docs.vale.sh/formats/markdown),
[HTML](https://docs.vale.sh/formats/html),
[AsciiDoc](https://docs.vale.sh/formats/asciidoc),
[reStructuredText](https://docs.vale.sh/formats/restructuredtext), and
[Org](https://docs.vale.sh/formats/org). The alt and image rules read what
each format writes into the image, so they reach Markdown and HTML.

## Install

Requires Vale 3.23.0 or later.

```ini
StylesPath = styles
Packages = A11y

[*.{md,html}]
BasedOnStyles = A11y, Inclusive, Plain
```

```console
$ vale sync
```

`A11y` is in the [package library](https://vale.sh/explorer), so the name is
enough. To pin a version, give its release URL instead:
`https://github.com/jdkato/a11y/releases/download/<version>/A11y.zip`.

`A11y` is the core style and is always on. `Inclusive` and `Plain` are
opinions you can take or leave.

| Style | What it checks |
| ----- | -------------- |
| `A11y` | Alt text, link text, heading structure, table headers, sensory instructions, and all-caps runs. See below. |
| `Inclusive` | Words with a plainer replacement: ableist figures of speech, gendered role names, and technical terms with a history. Every rule is a suggestion with a fix. |
| `Plain` | WCAG 3.1.5: a reading grade per paragraph, and sentences over 25 words. |

### Core rules

| Group | Rules | Examples flagged |
| ----- | ----- | ---------------- |
| Alt text | `AltEmpty`, `AltMissing`, `AltRedundant`, `AltFileName`, `AltPlaceholder`, `AltLength` | `![](a.png)`, `<img src="a.png">`, `Image of a chart`, `IMG_2031.jpg`, `image`, alt over 125 characters |
| Links | `LinkGeneric`, `LinkURL` | `click here`, `read more`, `[https://example.com](https://example.com)` |
| Headings | `HeadingSkip`, `HeadingMultiple`, `HeadingLength` | an h4 directly under an h2, two h1s, a 13-word heading |
| Tables | `TableHeader` | an HTML table with no `th` cells |
| Instructions | `Sensory` | `the red button`, `in the top-right corner`, `on the left side` |
| Emphasis | `Shouting` | `READ THIS BEFORE INSTALLING` |

Every rule file starts with a comment explaining what it checks and links to
the guideline it comes from. The alerts land where the problem is: on the alt
text, on the link, on the heading that skipped a level, on the paragraph that
reads hard.

## Configuration

Limits are parameters, so you can change them without editing the rule:

```ini
[*.md]
BasedOnStyles = A11y, Plain
Plain.Grade[condition] = "> 12"
Plain.Sentence[max] = 30
A11y.HeadingLength[max] = 8
A11y.Sensory = NO
```

A decorative image is one with an explicit empty alt, `<img alt="">`.
Markdown can't say that, so `![](a.png)` is reported as an image nobody
described; write the decorative ones as HTML.

## What it doesn't check

Contrast, focus order, keyboard use, captions on video, and text inside
images are not in the prose, and a linter can't see them. Nor can it tell
that two links with the same text go to different places, or that one
target has two names: a rule reads the link's text, not its target.

## Development

`./test.sh` runs each rule's own cases with `vale test --coverage`, then
checks `fixtures/page.md` and `fixtures/page.html` against the golden files
in `testdata/` and requires their rewrites in `fixtures/clean/` to pass
clean. `./test.sh -u` rewrites the golden files.
