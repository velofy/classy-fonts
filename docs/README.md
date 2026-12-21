# Overview

What Classy Fonts is: 324 free typefaces in two licence groups, a live specimen gallery, and the scripts and data behind it.

Classy Fonts is a curated cabinet of 324 free typefaces. Each face is listed with its designer, category, licence and a link to where to get it. The collection is browsable as a live specimen gallery.

[Open the live gallery](gallery.md)

The interface of the original site was set in fonts from the collection itself (Fraunces, Hanken Grotesk and Space Mono). The typefaces were gathered with [curl_reap](https://github.com/anishfyi/curl_reap).

## How the collection is organized

Free to use and free to redistribute are different rights. The collection therefore keeps the typefaces in two groups, counted from `data/fonts.json` (generated 2026-07-18).

- **Commercial use: 192 faces.**
  - 110 faces under the SIL Open Font License 1.1. Their `.woff2` and `.ttf` files are stored in the repository under `fonts/`, each family with its own `OFL.txt`.
  - 82 faces from Fontshare under the ITF Free Font License. They are not stored in the repository. They load from the Fontshare CDN, and each links to the official download.
- **Personal use: 132 faces.** Free for personal projects only. The repository holds one specimen image per face, not the font files. Each entry links to the designer or source page.

Every face falls in one of five categories: display serif, editorial serif, display, grotesk and mono.

| Category | Commercial | Personal |
| --- | --- | --- |
| Display serif | 29 | 48 |
| Editorial serif | 36 | 1 |
| Display | 51 | 83 |
| Grotesk | 62 | 0 |
| Mono | 14 | 0 |

## What it does and does not do

- It catalogues fonts, shows live specimens, and links to downloads.
- It does not sell or relicense anything. Fonts keep the licence their designers chose.
- It is not a font package. There is no install step. The 110 OFL families can be downloaded or referenced directly from the repository.

## Where to go next

- [Using the fonts](using-the-fonts.md): download a font or load it in CSS.
- [Licences](licences.md): what each group permits, and why each font's own licence file governs.
- [How the collection was gathered](how-it-was-gathered.md): the scripts and the data pipeline.
- [Data format](data-format.md): the fields in `data/fonts.json`.
- [Project status](project-status.md): repository state and known gaps.

Source: [github.com/velofy/classy-fonts](https://github.com/velofy/classy-fonts).

## Pages

- [Using the fonts](using-the-fonts.md) — How to download a font from Classy Fonts or load it in CSS, and which licence conditions apply to each of the three hosting types.
- [Licences](licences.md) — The licence groups in Classy Fonts, what each permits, and why each font's own licence file governs over any summary in these docs.
- [How the collection was gathered](how-it-was-gathered.md) — The four Python scripts in scripts/ that downloaded the fonts, built the Fontshare and personal-use manifests, and generated the data file.
- [Data format](data-format.md) — The structure of data/fonts.json: top-level keys, the fields on each font entry, and the values used for hosting, licence kind and category.
- [Project status](project-status.md) — Current state of the Classy Fonts repository: what is published, how the docs moved, what is not present, and known gaps in the data.
