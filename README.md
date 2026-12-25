<p align="center">
  <img src="artwork/cover.jpg" alt="Cover of the Anamnesis Edition: Space, Time, and Deity, the Gifford Lectures at Glasgow 1916–1918, by S. Alexander" width="260">
</p>

<h1 align="center">Space, Time, and Deity</h1>

<p align="center">
  <em>by Samuel Alexander · the Gifford Lectures at Glasgow, 1916–1918 · Macmillan, London, 1920, in two
  volumes</em><br>
  An Anamnesis Edition for phones, e-readers and print
</p>

<p align="center">
  <a href="https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.epub"><b>Anamnesis Edition EPUB</b></a> ·
  <a href="https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.pdf"><b>Anamnesis Edition PDF</b></a> ·
  <a href="https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.mobi"><b>Kindle MOBI</b></a><br>
  Original book (PDF): <a href="https://archive.org/download/spacetimedeity0000alex/spacetimedeity0000alex.pdf">Volume I</a> ·
  <a href="https://archive.org/download/spacetimedeity0000giff/spacetimedeity0000giff.pdf">Volume II</a> ·
  <a href="https://github.com/djstout/space-time-and-deity/releases">All releases</a>
</p>

---

*Space, Time, and Deity* is Samuel Alexander's system of metaphysics, given as the Gifford Lectures at Glasgow during
the First World War. It begins from the claim that Space and Time are not two things but one, Space-Time, the stuff
of which everything is made; the categories (identity, substance, cause, number) are its pervasive features. Out of
it, at levels of growing complexity, emerge matter, secondary qualities, life and mind, each a new quality that could
not have been predicted from what lay below. Deity is the next quality in that series, the one the whole universe is
straining towards, and God is the world as it tends to it. The book was the great statement of emergent evolution,
and Whitehead, Broad, Lloyd Morgan and the process philosophers built on it. This Anamnesis Edition rebuilds both
volumes from scans as one book, so you can read it comfortably on a phone or e-reader, or print it.

## Downloads

### The Anamnesis Edition

| File | Description |
|---|---|
| [**EPUB**](https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.epub) | For a phone, tablet or e-reader: Apple Books, KOReader, Kobo, Moon+ Reader, ReadEra, Thorium and others. This is the edition at its best: the notes pop up, and every page number in the index is a link. |
| [**PDF**](https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.pdf) | For a computer, or for printing: 814 pages at 6 × 9 inches, with every link working. |
| [**MOBI**](https://github.com/djstout/space-time-and-deity/releases/latest/download/Space.Time.and.Deity.mobi) | For a Kindle: its web browser downloads this file straight to the Kindle (a Kindle's browser will not download an EPUB). It reads like the EPUB, with the same links and notes. |

### The original book

| File | Description |
|---|---|
| [**Volume I (PDF)**](https://archive.org/download/spacetimedeity0000alex/spacetimedeity0000alex.pdf) | The 1920 first edition, as scanned ([Internet Archive](https://archive.org/details/spacetimedeity0000alex)). |
| [**Volume II (PDF)**](https://archive.org/download/spacetimedeity0000giff/spacetimedeity0000giff.pdf) | The 1920 first edition, as scanned ([Internet Archive](https://archive.org/details/spacetimedeity0000giff)). |
| [**Volume I, 1927 (PDF)**](https://archive.org/download/in.ernet.dli.2015.207494/in.ernet.dli.2015.207494.pdf) | The new impression of 1927, with its Preface ([Digital Library of India, at the Internet Archive](https://archive.org/details/in.ernet.dli.2015.207494)). |

Use them to check anything in this edition.

## Why this edition

The book is in the public domain, but it is not on Project Gutenberg, Standard Ebooks, Wikisource or Faded Page:
there are only scans of its two volumes with their raw OCR.

It is a long, closely argued book that leans on its apparatus. Alexander summed up each stage of the argument in the
margin; he cites back and forth across the volumes by page ("vol. i. p. 276"); the index sends you to either
volume; and Book I's diagrams carry its argument for the three dimensions of Space. The 1927 reprint added a Preface
in which Alexander answered his critics, and corrected a few slips.

## What the edition adds

- **Both volumes in one book**, with Books I–IV and their chapters in the table of contents.
- **The Preface to the New Impression (1927)**, set from the 1927 printing, and the twelve corrections that printing
  made in Volume I, each listed in the note on the text.
- **Alexander's marginal notes.** All 413, each read from the scan and checked there, set in small bold type before
  the paragraph they stand beside. The Contents list them as the printed Contents do, each a link to its page.
- **Notes that pop up.** All 435 footnotes (and the 1927 Preface's eight), linked both ways and numbered through
  each chapter (the book numbers them afresh on each page). Each gives the page it is printed on.
- **The five diagrams** of Book I, from the scan, each with a description for screen readers.
- **The index, linked.** All 914 of its page numbers are links to their pages, in the volume the entry names.
- **The italics.** None of the readings keeps them. They were recovered by measuring the slant of every word on the
  scan and checked by eye.
- **The 1920 page numbers of both volumes.** Each original page is marked as the index cites it, i.185 or ii.143, so
  "go to page" in your reader uses them.
- **The Greek**, set in Greek.
- **A layout that adapts.** Your reader's font, size and day, sepia and dark modes are respected.

## How accurate is it?

No paid OCR was used. Each page was read six ways: the Internet Archive's OCR and Apple Vision, each of the volume's
own scan and of two further copies printed from the same plates. Where they differ, the reading most of them share
was taken, and every place that did not settle it was checked on the scan.

- The corrections live in [`scripts/proofreading.py`](scripts/proofreading.py), each checked against the scan:
  misreadings all the readings shared, the 1927 corrections, and the book's few obvious misprints. The misprints are
  listed in [`proofreading/book-errors.md`](proofreading/book-errors.md) with the words as printed. Alexander's
  spellings (*localisation*, *recognise*) are kept.
- Paragraphs and notes were laid out from the position and size of every printed line, and every note's mark was
  tied to its note and checked.
- The index was read from the scan entry by entry, and every page number checked against the text
  ([`scripts/index_check.py`](scripts/index_check.py)).

A misreading that all the readings share can still slip through. Before you quote the book, check the scan: every
page is marked.

### Found a mistake?

[Open an issue](https://github.com/djstout/space-time-and-deity/issues) with the page number, what the edition says,
and what the scan says. Corrections confirmed against the scan go into the next release.

## Building it yourself

Everything is built from the readings of the scans in `proofreading/readings/` and `original/`, which are never
edited. All corrections live in the scripts and the lists in `proofreading/`, so every change to the text can be
traced.

You'll need Python 3 and Pillow. The PDF needs [WeasyPrint](https://weasyprint.org), and checking needs
[EPUBCheck](https://www.w3.org/publishing/epubcheck/). Remaking the readings of the scans needs macOS (for Apple
Vision) and the scans' page images (see `scripts/read_scan.py`).

```sh
python3 scripts/layout.py        # the text laid out from the settled readings and the line geometry
python3 scripts/notes.py         # the footnotes, tied to their marks
python3 scripts/find_italics.py  # the italics, from the slant of each word
python3 scripts/build_epub.py    # the EPUB, in a few seconds
python3 scripts/check_epub.py    # XML errors, broken links and leftovers
python3 scripts/build_pdf.py     # the PDF (brew install weasyprint)
epubcheck "build/Space, Time, and Deity.epub"   # the official validator (brew install epubcheck)
```

### What's where

```
original/        the two scans, their OCR (the Internet Archive's hOCR) and page numbers; further copies in witnesses/
artwork/         the cover, and the five diagrams cut from the scan (scripts/figures.py)
scripts/
  read_scan.py         the Apple Vision reading of every page
  read_witnesses.py    Apple Vision's reading of the further copies
  split_rows.py        splits Vision's lines that run a marginal note into the text beside it
  reconcile.py         the six readings compared and settled, word by word (settled.py: the places decided by eye)
  review_sheets.py     crops of the scan for the places the vote leaves open
  margin_notes.py      the marginal notes, voted and checked on their own
  proofreading.py      every correction, checked against the scan, and the 1927 corrections
  text.py              the settled text with those corrections, which the other scripts read
  layout.py            paragraphs, headings, notes and figures, from the position of each line
  notes.py             ties each footnote to its mark
  read_slant.py        measures how much every word on the scan leans
  find_italics.py      turns that into the italics (italics_mark.py records each check)
  index_draft.py       a first reading of the index, column by column (index_check.py checks it against the text)
  crops.py             crops of the scan's pages, to settle a reading by eye
  figures.py           cuts the diagrams from the scan
  build_epub.py        turns all that into the EPUB
  build_pdf.py         typesets the EPUB as a PDF
  check_epub.py        checks a build and counts known problems
  make_release.py      builds, checks and publishes a GitHub release
proofreading/    the readings, the settled text, the marginal notes, the 1927 Preface and the index as read, the
                 italics, the book's own mistakes, and the note on the text
docs/            the plan
build/           the EPUB (the PDF is attached to releases instead)
```

## Copyright and sources

**This edition is in the public domain in the United States**, where the book (1920) and its 1927 Preface have
entered it. Samuel Alexander died in 1938, so it is also free wherever copyright lasts seventy years from the
author's death.

The scans come from the Internet Archive: Volume I
([spacetimedeity0000alex](https://archive.org/details/spacetimedeity0000alex)), Volume II
([spacetimedeity0000giff](https://archive.org/details/spacetimedeity0000giff)), and the 1927 Volume I from the
Digital Library of India ([in.ernet.dli.2015.207494](https://archive.org/details/in.ernet.dli.2015.207494)).
