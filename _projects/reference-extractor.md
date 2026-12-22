---
title: Snowballing Reference Extractor
summary: >-
  A free Windows tool that pulls the reference list out of an academic PDF and
  saves it as a BibTeX file, ready to import into Zotero.
year: 2026
date: 2026-05-15
image: /assets/images/projects/reference-extractor.jpg
image_alt: "An open book on a desk, its references peeling off into a paper snowball beside a card index drawer"
art: e
role: Developer
tools: Unity 6, C#, iTextSharp, Claude API
links:
  - title: View the code on GitHub
    url: https://github.com/virtualosus/SnowballingReferenceExtractor
---

Systematic literature reviews often include a *snowballing* step: going through the reference list of every included paper to find relevant work the database searches missed. With dozens of papers, copying out references by hand is slow, and Zotero has no built-in way to pull out the references cited *inside* a paper.

I built this tool to do that job for my own [systematic review of AI in extended reality](/projects/ai-xr-review/), accepted to CHI 2027, and it's [free to download from GitHub](https://github.com/virtualosus/SnowballingReferenceExtractor) and use yourself; all you need is an Anthropic API key.

**How it works**

1. Download the tool from GitHub and open it.
2. Add your Anthropic API key.
3. Find and open an academic PDF.
4. The tool finds the references section from the PDF's bookmarks, falling back to scanning the text, so only those pages are processed. That cuts the amount of text sent for extraction by roughly 60–75%.
5. Claude reads those pages and returns every reference as a BibTeX entry, handling awkward cases such as several papers by the same author in the same year, article numbers in place of page ranges, and references with sparse details.
6. The result is saved as `<paper name>_references.bib`, ready to drag into Zotero.

It runs on Windows 10 and 11 and works with text-based (not scanned) PDFs. The code is open source under the MIT licence, and further updates are planned to support other large language models.
