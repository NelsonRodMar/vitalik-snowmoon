<p align="center">
  <img src="assets/cover.jpg" alt="Snowmoon — cover" width="360">
</p>

<h1 align="center">Snowmoon</h1>

<p align="center">
  <em>A novel by <strong>Vitalik Buterin</strong>, now as an EPUB and a PDF</em><br>
  <a href="https://vitalik.eth.limo/snowmoon/">Read it online</a> ·
  <a href="Snowmoon.epub?raw=1"><strong>Download the EPUB</strong></a> ·
  <a href="Snowmoon.pdf?raw=1"><strong>Download the PDF</strong></a>
</p>

---

## About

**Snowmoon** is a novel by Vitalik Buterin, first published on his website at
[vitalik.eth.limo/snowmoon](https://vitalik.eth.limo/snowmoon/).

This repository has an **unofficial EPUB and PDF edition** of the story, so you can read it
on an e-reader (Kobo, PocketBook, Kindle via *Send to Kindle*, Apple Books, Calibre,
KOReader…), on a tablet, or on paper, instead of in a browser.

> *Gladias was walking along a foot path, with tall trees towering on both sides…*
> — Chapter 1, Meldan, Veridia · 3724 Snowmoon 3

## What's inside

| | |
|---|---|
| **Title** | Snowmoon |
| **Author** | Vitalik Buterin |
| **Formats** | [EPUB 3](Snowmoon.epub?raw=1) (with an EPUB 2 `toc.ncx` fallback for older readers) and [PDF](Snowmoon.pdf?raw=1) (A5, 517 pages, page numbers, chapter bookmarks) |
| **Content** | Cover, title page (license and AI-usage notes), table of contents, 32 chapters |
| **Illustrations** | The original inline SVG diagrams are kept |
| **Language** | English |
| **Source** | <https://vitalik.eth.limo/snowmoon/> |

## How to read it

### EPUB: best for e-readers (text reflows to fit your screen)

1. Download [`Snowmoon.epub`](Snowmoon.epub?raw=1).
2. Open it in any e-book reader:
   - **Apple Books** (macOS / iOS): double-click the file or AirDrop it.
   - **Kobo / PocketBook / KOReader**: copy it onto the device over USB.
   - **Kindle**: use [Send to Kindle](https://www.amazon.com/sendtokindle), which supports EPUB.
   - **Desktop**: [Calibre](https://calibre-ebook.com/) or [Thorium Reader](https://thorium.edrlab.org/).

### PDF: best for printing, tablets and computers

Download [`Snowmoon.pdf`](Snowmoon.pdf?raw=1) and open it in any PDF viewer. The pages are
A5, a standard paperback size, so the file also prints well, two pages per A4 sheet. Use the
viewer's bookmarks or outline panel to jump to a chapter.

## How it was made

The EPUB was built from the text and SVGs on the original web page. I made it with
help from [Claude](https://claude.ai). Every word of the story is Vitalik's: only the
packaging (EPUB structure, navigation, cover, styling) is new.

The PDF was made from the EPUB with Calibre's `ebook-convert`:

```sh
ebook-convert Snowmoon.epub Snowmoon.pdf \
  --paper-size a5 \
  --pdf-page-margin-left 54 --pdf-page-margin-right 54 \
  --pdf-page-margin-top 54 --pdf-page-margin-bottom 60 \
  --pdf-default-font-size 13 --pdf-serif-family "Georgia" \
  --pdf-page-numbers --pdf-add-toc --preserve-cover-aspect-ratio
```

## License

As the author states on the title page, *Snowmoon* is released under the
**GNU General Public License v3** ([GPL-3.0](LICENSE)). This EPUB edition is a
derivative work, and the EPUB and PDF are both distributed under the same license.

From the author's note:

> You are free to go turn it into a movie or a vibe-coded anime or whatever, but if you
> do that, you are required to open-source the pipeline (AI prompts, scripts,
> task-specific harness, etc) and other non-commodity materials that you used to make
> it so that other people can build on top of your work.

## Credits

- **Story:** [Vitalik Buterin](https://vitalik.eth.limo/)
- **EPUB edition:** [@NelsonRodMar](https://github.com/NelsonRodMar)

This edition is unofficial and is not affiliated with or endorsed by the author.
Spotted a typo or a rendering issue on your reader? [Open an issue](../../issues).
