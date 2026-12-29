# About this book

**Computer Architecture: Principles and Experiments**, version 1.0, December 2026.

## Who made it

Leorium started this book, chose what it covers and how it explains, and asked for many changes on the way. Most of the text, the programs, and the figures were written with Claude, an AI model by Anthropic. You should know this, because such a model can write a wrong sentence that sounds right. So the book was built to be checked.

## How it was checked

- **Numbers that we calculated or measured.** Programs repeat them: bit patterns, traces, counts of cycles, and the tables of the simulated machines. For each chapter, they also run the listings and compare the output with the page.
- **Numbers and claims from others.** The references at the end of each chapter name the source, and where possible the pages. Most papers and standards were read for the statement in question, and some others only in summaries.
- **The labs.** Every archive was unpacked into an empty folder. There, the starter had to build, and the solution had to pass all tests.
- **The finished files.** Two AI reviewers that had not worked on the book, one by Anthropic and one by OpenAI, searched it for mistakes. We checked each finding and corrected what was wrong.
- **Appendix A** was compared with the text of IEEE 754-2019. **Appendix B** was compared with the assembler and with simulators, bit by bit. Its rules about several harts, caches, hints, and traps were compared with the manuals only by reading.

There are limits. Most times come from one computer, a laptop with an Apple M3 Max, and yours will give others. Prices, products, and market numbers age quickly. They are from December 2026 or earlier. And so far, no independent expert has reviewed the book.

## Report a mistake

Have you found a wrong number, a sentence that is hard to follow, or a lab test that rejects a right solution? Please [report it on GitHub](https://github.com/LeoriumDev/books/issues/new?template=mistake.yml). You need a free account there. The text of every chapter is there too, so you can point to the exact line: the link "Text of this page" at the end of each page leads to it. Helpful are the section, the exact words, and why you think they are wrong. For a lab, add your system, your compiler with its version, and what the test printed. The issues are public, so leave out anything private.

## Licenses

| What | License | In short |
|---|---|---|
| Text and figures | [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | Share and change it, but name the author and the license, say what you changed, do not sell it, and give your version the same license. |
| Programs on the pages and in the lab archives | [MIT](https://opensource.org/license/mit) | Use them for anything, as long as the notice stays with them. |

To cite the book: Leorium, *Computer Architecture: Principles and Experiments*, version 1.0, December 2026.

The book is independent. No company or organization that it names has sponsored or approved it. Names of products belong to their owners.

## Work of others

- The text of RISC-V's definitions follows the [RISC-V Instruction Set Manual](https://github.com/riscv/riscv-isa-manual) of RISC-V International, which is published under CC BY 4.0.
- Lab 25 contains a shortened part of the [SKY130 cell library](https://github.com/google/skywater-pdk), copyright the SkyWater PDK authors, under the Apache License 2.0.
- The pages are built with [MkDocs](https://www.mkdocs.org) (BSD license) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) (MIT, copyright Martin Donath). The formulas are drawn by [KaTeX](https://katex.org) (MIT, copyright Khan Academy and other contributors), and its fonts come with it. The search uses [Lunr](https://lunrjs.com) (MIT, copyright Oliver Nightingale). Some icons are from [Pictogrammers](https://pictogrammers.com) (Apache License 2.0). The [full license texts](https://leorium.com/arch/assets/licenses.txt) come with the book.
