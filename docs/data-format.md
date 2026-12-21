# Data format

The structure of data/fonts.json: top-level keys, the fields on each font entry, and the values used for hosting, licence kind and category.

The catalogue is one file, `data/fonts.json`. The gallery reads it directly. You can load it too:

```text
https://cdn.jsdelivr.net/gh/velofy/classy-fonts@main/data/fonts.json
```

## Top-level keys

- `generated`: the build date, `"2026-07-18"` in the current file.
- `commercial`: array of 192 entries (the commercial-use tab).
- `personal`: array of 132 entries (the personal-use tab).
- `counts`: `{"commercial": 192, "personal": 132, "local": 110, "cdn": 82}`.

## Fields on every entry

- `id`: unique string. Prefixes are `ofl-`, `fs-` (Fontshare) and `p-` (personal).
- `family`: display name.
- `designer`: designer credit, comma separated. May be empty.
- `category`: one of `display-serif`, `editorial-serif`, `display-expressive`, `grotesk`, `mono`.
- `license`: human-readable licence string.
- `licenseKind`: `ofl`, `apache`, `fontshare` or `personal`.
- `hosting`: `local`, `cdn` or `image`.
- `download`: where to get the font. A repository path for `local`, a URL otherwise.
- `source`: the page the entry came from.
- `tags`: array of strings. Empty for all current entries.

## Extra fields by hosting type

### local (110 entries, OFL)

- `css`: the CSS `font-family` name.
- `weights`: numeric weights included.
- `italic`: whether an italic file is included.
- `files`: array of `{"w": "Regular", "ttf": "<path>", "woff2": "<path>"}`. Paths are relative to the repository root.

### cdn (82 entries, Fontshare)

- `css`, `weights`, `italic`: as above.
- `cssUrl`: Fontshare CSS URL to load the font.

### image (132 entries, personal use)

- `specimen`: repository path to the specimen image, for example `specimens/personal/acthirey-font.jpg`.

## Example entry

```json
{
  "id": "ofl-abril-fatface",
  "family": "Abril Fatface",
  "css": "Abril Fatface",
  "designer": "TypeTogether",
  "category": "display-serif",
  "license": "SIL Open Font License 1.1",
  "licenseKind": "ofl",
  "hosting": "local",
  "weights": [400],
  "italic": false,
  "download": "fonts/abril-fatface/abril-fatface-v25-latin-regular.ttf",
  "files": [
    {"w": "Regular",
     "ttf": "fonts/abril-fatface/abril-fatface-v25-latin-regular.ttf",
     "woff2": "fonts/abril-fatface/abril-fatface-v25-latin-regular.woff2"}
  ],
  "source": "https://fonts.google.com/specimen/Abril+Fatface",
  "tags": []
}
```

## Known data quirks

- One personal-use entry has the placeholder designer text `Submit a`, a scraping artifact.
- The `apache` licence kind is supported by the scripts but unused in the data.
