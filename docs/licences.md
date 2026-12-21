# Licences

The licence groups in Classy Fonts, what each permits, and why each font's own licence file governs over any summary in these docs.

**Each font's own licence file governs.** This page summarizes the licence groups recorded in `data/fonts.json`. It is not legal advice, and it does not replace the licence text that ships with, or is linked from, each font.

## The groups

The data records three licence values, counted from all 324 entries.

| Group | Faces | Hosting | Licence value in data |
| --- | --- | --- | --- |
| OFL | 110 | Files in the repository | SIL Open Font License 1.1 |
| Fontshare | 82 | Fontshare CDN | ITF Free Font License |
| Personal use | 132 | Specimen image only | Free for personal use |

The first two groups make up the commercial-use tab (192 faces). The third is the personal-use tab.

### SIL Open Font License 1.1 (110 faces)

The licence text is in `fonts/<slug>/OFL.txt` for every one of the 110 families. It allows using, studying, modifying and redistributing the font, including commercially. The licence has conditions, for example the copyright notice and licence must stay with the font, and the font may not be sold on its own. Read the file for the exact terms.

The `licenseKind` field also allows an `apache` value, and the README mentions Apache faces. The current data contains none: all 110 vendored faces are OFL.

### ITF Free Font License, Fontshare (82 faces)

The data labels these "free for personal & commercial use". The files are not stored here. They load from Fontshare's CDN and the official download is linked from each entry. Per the README, the licence permits serving from the foundry's CDN but forbids uploading the files to a public server. The licence text is on Fontshare, not in this repository, so check it there.

### Free for personal use (132 faces)

These come from the Fontesk "free for personal use" listing. They are free for personal projects only. The repository stores a specimen image and links to the designer. It does not distribute the fonts. Terms differ by designer, so read the licence on the source page before any use, and get a licence from the author for commercial work.

## The repository's own licence

The `LICENSE` file is the MIT licence and applies to the site code only: HTML, CSS, JavaScript and the build scripts. It states that the grant does not extend to any font. Fonts under `fonts/` keep their OFL terms. Personal-use and Fontshare faces are not covered by the MIT licence.

GitHub shows the repository licence as "NOASSERTION". The LICENSE file adds a scope statement ahead of the MIT text, which likely stops GitHub from matching it to a standard licence. The MIT grant itself is unchanged.

## Removals and corrections

If you are a designer and want a face removed or a credit corrected, open an issue at [github.com/velofy/classy-fonts/issues](https://github.com/velofy/classy-fonts/issues).
