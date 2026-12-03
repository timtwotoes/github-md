# Github-flavored Markdown

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


Cheat sheet for github markdown


## Table of Contents

- [Footnotes](#footnotes)
- [Badges](#badges)
- [Horizontal rule](#horizontal-rule)
- [Block Quotes](#block-quotes)
- [Alerts and Callouts](#alerts-and-callouts)
- [Text formatting](#text-formatting)
- [Line breaks](#line-breaks)
- [Code block](#code-blocks)
- [Lists](#lists)
- [Tables](#tables)
- [Collapsible sections](#collapsible-sections)
- [Centering image](#centering-image)

## Footnotes

This is a footnote [^1]. The reference could be text instead of a number.

## Badges

Badges communicate project health at a glance. They go between the description
and the first heading.

[Shields.io](https://shields.io) has generators for hundreds of badge types.
MIT license above is an example of a badge.

## Horizontal rule

Three or more...

---

Hyphens

***

Asterisks

___

Underscores

## Block quotes

> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

## Alerts and Callouts
> [!NOTE]
> Highlights information that users should take into account, even when skiming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]
> Crucial information necessary for users to succeed.

> [!WARNING]
> Critical content demanding immediate user attention due to potnetial risks.

> [!CAUTION]
> Negative potential consequences of an action.

## Text formatting
*italics*\
**bold**\
***bold italics***\
superscript^2^\
subscript~2~\
~~strikethrough~~\
`verbatim code`

## Line breaks

Use backslash to force a line break in a paragraph.

Roses are red,\
Violets are blue.

## Code blocks

```c
#define <stdio.h>
```

## Lists
* Unordered list
  + sub-item 1
    - sub-item 2

1. ordred list

   Hello world

   A. sub-item
2. item 2

- [ ] This is a task
- [x] Illustrate tasks

## Tables

| Default | Left | Right | Center |
|---------|:-----|------:|:------:|
| x       | x    | x     | x      |

## Collapsible sections

<details>
<summary>Detailed text</summary>

Put your expanded content here. Note the blank line after `<summary>` -
it's required for Markdown to render inside the block.

</details>

## Center images

<p align="center">
    <img src="https://picsum.photos/200" width="200" alt="Image from Lorem Picsum">
</p>

[^1]: This is a reference.
