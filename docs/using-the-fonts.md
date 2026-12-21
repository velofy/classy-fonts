# Using the fonts

How to download a font from Classy Fonts or load it in CSS, and which licence conditions apply to each of the three hosting types.

How you get a font depends on its group. Open the [live gallery](gallery.md), pick a face, and the detail view shows its licence and the right download link.

## OFL faces (110 faces, stored in the repository)

Each family lives in `fonts/<slug>/` as `.woff2` and `.ttf` files plus an `OFL.txt`. For example, `fonts/anton/` holds `anton-v27-latin-regular.woff2`, `anton-v27-latin-regular.ttf` and `OFL.txt`.

The files are the Latin subset, in the weights listed in each entry's `files` array.

### Download

Open the family folder on GitHub, or download the TTF through the links in the gallery detail view. The `download` field in the data points at the regular-weight TTF.

### Reference from CSS

The repository is public, so its files are reachable through jsDelivr. The gallery itself loads fonts this way.

```css
@font-face {
  font-family: "Anton";
  src: url("https://cdn.jsdelivr.net/gh/velofy/classy-fonts@main/fonts/anton/anton-v27-latin-regular.woff2")
    format("woff2");
  font-weight: 400;
  font-display: swap;
}

h1 { font-family: "Anton", sans-serif; }
```

`@main` follows the branch and can change. For a stable reference, self-host the file, or pin a commit hash in the URL in place of `main`.

### Conditions

The SIL Open Font License 1.1 lets you use, study, modify and redistribute the fonts, including in commercial work, provided the licence and copyright notice travel with the files. Read the family's `OFL.txt` for the full terms, including the reserved font name rules.

## Fontshare faces (82 faces, loaded from the Fontshare CDN)

These files are not in the repository. Each entry has two fields:

- `cssUrl`: a Fontshare CSS URL that declares the `@font-face` rules.
- `download`: the official Fontshare download URL for the family.

Example, taken from the entry for Bespoke Serif:

```html
<link rel="stylesheet"
  href="https://api.fontshare.com/v2/css?f[]=bespoke-serif@300,400,500,700,800&display=swap">
```

To use the font on your own site, follow the ITF Free Font License and Fontshare's own terms. The collection's README states that the licence allows serving from Fontshare's CDN but not re-hosting the files on your own public server. Confirm this on the Fontshare page linked in each entry before you rely on it.

## Personal-use faces (132 faces, specimens only)

The repository stores a specimen image for each. There are no font files. The `download` field links to the designer or source page. These fonts are free for personal projects only. Commercial use needs a licence from the author. See [Licences](licences.md).

## Cloning the repository

The repository is about 40 MB because it contains the font files and specimen images.

```bash
git clone --depth 1 https://github.com/velofy/classy-fonts
```
