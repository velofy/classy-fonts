# How the collection was gathered

The four Python scripts in scripts/ that downloaded the fonts, built the Fontshare and personal-use manifests, and generated the data file.

The collection was built by four scripts in `scripts/`. Three of them use or produce data from the sources below, and the last assembles everything.

## Sources

- [Google Fonts](https://fonts.google.com) for the OFL families, plus the `google/fonts` GitHub repository for per-font metadata and licence files.
- [Fontshare](https://www.fontshare.com) for the 82 CDN-served faces.
- [Fontesk](https://fontesk.com) for the 132 personal-use faces.

## The pipeline

The scripts read and write intermediate files in a `classy-fonts-build/` folder next to them. That folder is not in the repository. Run them in this order, as listed in the README:

```bash
pip install curl-reap pillow
python scripts/dl_ofl.py
python scripts/build_fontshare.py
python scripts/build_personal.py
python scripts/generate_site.py
```

### dl_ofl.py

Downloads a curated list of families, grouped by display category in the script. For each slug it:

1. Fetches the family metadata and a zip of the Latin subset in woff2 and ttf from the `gwfh.mranftl.com` API. It requests the weights 300, regular, 500, 600, 700, 800, italic and 700italic where the family offers them.
2. Reads `METADATA.pb` from `google/fonts` for the designer, the real family name and the licence, and saves the licence file (`OFL.txt`, `LICENSE.txt` or `UFL.txt`) next to the fonts.
3. Writes `commercial_ofl.json`.

### build_fontshare.py

Reads a `fontshare_raw.json` file in the build folder and writes `commercial_fontshare.json`. Each entry gets a CSS URL for the Fontshare CDN, a download URL and a category mapped to the local buckets. The script does not fetch data itself. The raw Fontshare data has to be in place first, and this repository does not include the step that produced it.

### build_personal.py

Scrapes the first six pages of the Fontesk "free for personal use" listing with `curl_reap`, opens each font page, and extracts the name, designer, licence text and a preview image. It saves the image into `specimens/personal/`. Fonts without a preview image are skipped, and only entries whose licence reads "Free for personal use" are kept. Output is `personal.json`. The category is guessed from keywords in the name and tags.

### generate_site.py

Normalizes the three manifests into `data/fonts.json`, generates the `@font-face` CSS for the vendored faces, sorts the entries, and copies the assets into the repository layout. A Fontshare face is skipped if a family with the same name is already vendored as OFL. The script sets the `generated` date to a fixed value.

## The tool used

The download scripts use [curl_reap](https://github.com/anishfyi/curl_reap) sessions (`reap.Session` with `impersonate="chrome124"` and a retry policy of 3).

## Repository layout

```text
classy-fonts/
  index.html            redirect to the new docs site
  assets/               styles.css, app.js, fonts.css (original site)
  data/fonts.json       the catalogue manifest
  fonts/<slug>/         vendored OFL families (woff2, ttf, OFL.txt)
  specimens/personal/   specimen images for personal-use faces
  scripts/              the build pipeline
```

The gallery at [/classy-fonts/gallery/](gallery.md) reads `data/fonts.json`, the font files and the specimen images from this repository.
