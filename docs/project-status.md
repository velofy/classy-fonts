# Project status

Current state of the Classy Fonts repository: what is published, how the docs moved, what is not present, and known gaps in the data.

## Current state

- The default branch is `main`. The repository has three commits at the time of writing, no tags and no releases.
- The catalogue was generated on 2026-07-18 and holds 324 faces: 192 commercial use and 132 personal use.
- The repository is about 40 MB, mostly font files (`fonts/`) and specimen images (`specimens/`).
- There is no package, no install command, no tests and no CI workflow. Nothing is published to a package registry.

## Documentation move

The docs and the gallery moved from the old GitHub Pages site to this site. The gallery is now at [/classy-fonts/gallery/](gallery.md). It loads the data, fonts and specimen images from the repository through jsDelivr. The old site's `index.html` in the repository is now a redirect to this page.

## Known gaps

- The build scripts depend on a `classy-fonts-build/` folder and a `fontshare_raw.json` file that are not in the repository, so the Fontshare step cannot be reproduced from the repository alone. See [How the collection was gathered](how-it-was-gathered.md).
- The data has one placeholder designer value. See [Data format](data-format.md).
- The repository licence file is MIT for code with a font carve-out, which GitHub reports as "NOASSERTION". See [Licences](licences.md).

## Contributing

To ask for a removal or a credit correction, open an issue at [github.com/velofy/classy-fonts/issues](https://github.com/velofy/classy-fonts/issues).
