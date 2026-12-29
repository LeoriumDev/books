# About this book

**Software Engineering: A Hands-On Guide**, first complete version, December 2026, with 38 chapters.

## Who made it

Leorium started this book. Most of the text, the programs, and the figures were written with Claude, an AI model by Anthropic. You should know this, because such a model can write a wrong sentence that sounds right. So the book is built to be checked.

## How it is checked

- **Programs and numbers.** For each chapter, a script runs its programs again, compares the outputs with the page, and recalculates many of the numbers in the text. Some things it only compares with saved results: measured times, the history of curl, and outputs of Linux.
- **Labs.** A script runs each lab in an empty folder. The starter must fail, the solution must pass, and several wrong solutions must fail for the right reason.
- **Claims from others.** The references name the source. If only a summary was read, and not the source itself, the reference says so.
- **Review.** For each chapter, an AI reviewer that did not write it tries to prove its statements wrong. We check each finding.

There are limits. Prices, products, and numbers about AI tools age quickly, so they carry a date. The people and the community center in the examples are invented. No independent human expert has reviewed the book so far.

## The programs

Each lab has an archive of its own, at the end of its chapter. Everything else is in [programs.zip](https://leorium.com/software-engineering/downloads/programs.zip): the programs and outputs that the chapters show, and all 35 steps of `slot`. `python3 project/build.py slot` makes a Git repository out of the steps, with the same commits as in the text. (Run it in the unpacked folder.)

## Report a mistake

Have you found a wrong number, a sentence that is hard to follow, or a lab that rejects a right solution? Please [open an issue on GitHub](https://github.com/LeoriumDev/books/issues/new?template=mistake.yml). Helpful are the section, the exact words, and why you think they are wrong. For a lab, add your system, your compiler with its version, and what the test printed. Issues are public, so leave out anything private.

## Licenses

| What | License | In short |
|---|---|---|
| Text and figures | [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | Share and change it, but name the author and the license, say what you changed, do not sell it, and give your version the same license. |
| Programs on the pages and in the archives | [MIT](https://opensource.org/license/mit) | Use them for anything, as long as the notice stays with them. |

The book is independent. No company or organization that it names has sponsored or approved it. Names of products belong to their owners.

The pages are built with [MkDocs](https://www.mkdocs.org) (BSD license) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) (MIT, copyright Martin Donath). The formulas are drawn by [KaTeX](https://katex.org) (MIT, copyright Khan Academy and other contributors). The search uses [Lunr](https://lunrjs.com) (MIT, copyright Oliver Nightingale).
