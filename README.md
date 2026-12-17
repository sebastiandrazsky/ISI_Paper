# ISI_Paper

LaTeX sources and built PDFs for the ISI Paper Series. The International Sovereignty Index (ISI) scores how concentrated each EU-27 country's critical foreign suppliers are. It applies Herfindahl-Hirschman concentration on six axes (financial, energy, technology, defence, critical inputs, logistics) and averages them into one composite between 0 and 1. The code that computes the scores is in [isi-backend](https://github.com/sebastiandrazsky/isi-backend).

The papers are published under the name International Sovereignty Institute, Research Unit. The series covers methodology v1.0 and the 2024 data vintage.

| Document | Sources | Built PDF | DOI |
|---|---|---|---|
| Paper 1, Technical Specification v1.0 (February 2026) | `main.tex`, `sections/` | `main.pdf` | [10.5281/zenodo.18764227](https://doi.org/10.5281/zenodo.18764227) |
| Paper 2, EU-27 Empirical Results 2024, v1.0 (February 2026) | `paper2/` | `paper2/main.pdf` | [10.5281/zenodo.18764170](https://doi.org/10.5281/zenodo.18764170) |
| Paper 3, External Supplier Concentration in the EU-27, English (February 2026) | `paper3_en/` | `paper3_en/main.pdf` | |
| Paper 3, German edition | `paper3/` | `paper3/main.pdf` | |
| Country briefs, 27 four-page profiles (March 2026) | `country_briefs/` | `country_briefs/ISI_EU27_country_briefs.pdf` | |

Paper 1 defines the index and Paper 2 reports the 2024 results for all 27 countries. Paper 3 is a 9-page brief built around one result from Paper 2: the defence and logistics axes together account for 69.4% of the cross-country variance in the composite.

## Install

You need TeX Live with pdfLaTeX, BibTeX and latexmk. The builds were checked with TeX Live 2025, and a full install has every package Paper 2 uses. On a smaller install, `tlmgr install tex-gyre` adds the fonts. Merging the country briefs uses `pdfunite` from Poppler, and regenerating the tables needs Python 3.10 or later with NumPy 2.0 or later.

## Build

```bash
latexmk -pdf main.tex                      # Paper 1, writes output/main.pdf
make -B -C paper2 main.pdf                 # Paper 2, writes paper2/main.pdf
(cd paper3_en && latexmk -pdf main.tex)    # Paper 3, English
(cd paper3 && latexmk -pdf main.tex)       # Paper 3, German
```

Pass `-pdf` for Paper 1. The root `.latexmkrc` defaults to XeLaTeX, and the shared style file only works with pdfLaTeX. Pass `-B` for Paper 2: in a fresh clone `make` can treat the committed `main.pdf` as up to date and skip the build.

The country briefs build one file at a time, two passes each, and are then merged:

```bash
cd country_briefs
for f in isi_country_brief_??.tex; do
  TEXINPUTS=..: pdflatex -interaction=nonstopmode "$f"
  TEXINPUTS=..: pdflatex -interaction=nonstopmode "$f"
done
pdfunite isi_country_brief_??.pdf ISI_EU27_country_briefs.pdf
```

`TEXINPUTS=..:` points pdfLaTeX at the style file in the repository root, because the link in `country_briefs/` only resolves on the author's machine.

[docs/building.md](docs/building.md) has the details for each paper, the Makefile targets, known problems and a list of build files that still assume XeLaTeX.

## How it works

`isi-series.sty` in the repository root holds the shared layout: TeX Gyre fonts, A4 margins, numbered natbib citations and the title page macros. The `isi-series.sty` files in `paper2/`, `paper3/` and `paper3_en/` are relative symlinks that lead to it, so a change to the root file reaches all of them. The one in `country_briefs/` points to an absolute path on the author's machine instead.

`paper2/scripts/isi_results_paper2.py` embeds the 27 country scores and writes the table fragments and plot data in `paper2/tables/`. `paper3/scripts/isi_results_paper3.py` does the same for `paper3/tables/`.

[docs/papers.md](docs/papers.md) lists what each directory contains, including the drafts that the current builds do not use, and the release tags.

## Checks

There are no unit tests. The checks are a warning audit for Paper 2 and a chktex pass over Paper 1:

```bash
make -B -C paper2        # builds Paper 2, then fails if its log has any overfull box or warning
make -C paper2 audit     # prints those warnings from the last build
./scripts/lint.sh        # chktex on main.tex, preamble/ and sections/, advisory, always exits 0
```

The Paper 2 audit does not pass today. [docs/building.md](docs/building.md) has the numbers.

To confirm the tables reproduce, run both scripts and check that git sees no change:

```bash
python3 paper2/scripts/isi_results_paper2.py
python3 paper3/scripts/isi_results_paper3.py
git status --short paper2/tables paper3/tables
```

## Citation

Cite Papers 1 and 2 by their Zenodo DOIs. [docs/papers.md](docs/papers.md#citation) has BibTeX entries.

## License

All rights reserved.
