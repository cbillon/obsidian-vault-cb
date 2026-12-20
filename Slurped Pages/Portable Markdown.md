---
link: https://portablemarkdown.com/
excerpt: "A document format that is one text file: Markdown you can read in any
  editor, with fixed pages that are the same on every machine."
slurped: 2026-12-12T08:08
title: Portable Markdown
---

## One text file that reads as text and prints as pages.

A .pmd file is Markdown with its style, fonts and pictures in the same file. Any editor opens it. The rules that turn it into pages are part of the format, so it breaks into the same lines and pages on every machine.

The dark pane is the file as it is on disk. The white sheets are its pages, laid out in your browser by the reference implementation. Change the text and the pages follow. Download .pmd gives you the file with your changes. You can also drop a .pmd file on this page. It is read on your machine and sent nowhere.

## What is in the file

Text

The body is Markdown. A person reads it in any editor, and a program reads it with no extraction step and no OCR.

Style

A small subset of CSS says how the document looks: fonts, sizes, margins, running headers and page numbers.

Fonts and pictures

They are sections of the same file, as base64 or as text. Nothing comes from outside the file, so nothing can go missing.

Pages

Layout is specified down to the rounding of each division, in whole numbers. A file can record where every word is, and anyone can lay it out again and compare the result byte for byte.

Forms

Fields are written in the body. The answers are in a section of their own, one to a line, so filling in a form moves nothing on the pages.

Comments

Notes, replies and highlights are a layer over the document, in their own section. Adding one changes no line and no page.

PDF

The same pages can be written as a PDF, tagged for screen readers, with the outline, links, form fields and notes.

Signatures

A place for them is reserved in the file. How they work is not specified yet.

## Put a document on your page

```
<script type="module" src="https://portablemarkdown.com/pmd-view.js"></script>

<pmd-view src="https://portablemarkdown.com/invoice.pmd"></pmd-view>
```

The element needs three files next to each other: `pmd-view.js`, `pmd.js` and `pmd.wasm`. They load nothing else.

Each page is drawn as a picture, so nothing in a document runs on your page. The text lies over the picture, so it can be selected, searched and read aloud, and links can be followed.

Add `panes="source pages"` to show the text of the file beside its pages, and `editable` to let a reader change it.