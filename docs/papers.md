# What each directory holds

The four paper directories (the repository root, `paper2/`, `paper3/` and `paper3_en/`) share one shape: a `main.tex` that sets the title page and inputs the body, a bibliography file, an `isi-series.sty` and the committed `main.pdf`. Only the root `isi-series.sty` is a real file. The other three are relative symlinks that lead to it. Several directories also keep drafts that the current `main.tex` no longer inputs. They are listed here so you can tell them apart from the live sources.

## Paper 1, Technical Specification v1.0 (repository root)

`main.tex` inputs `sections/00_abstract_body.tex`, then `sections/01_introduction.tex` through `sections/16_architecture_overview.tex`, then the appendix in `sections/A0_appendix.tex`. Citations come from `bibliography.bib`.

The specification covers the six axes and their measurement channels, the aggregation into a composite and a four-tier classification, the scenario engine, the integrity chain (SHA-256 hashes signed with Ed25519), determinism rules, the snapshot layout, the read-only API contract, a threat model and the pipeline state model. Scores are rounded to eight decimal places.

Not used by the build:

- `sections/00_abstract.tex`, an older copy of the abstract with its own `abstract` environment
- `preamble/`, the XeLaTeX and biblatex preamble from the first commit
- `figures/` and `tables/`, which hold only a `.gitkeep`

## Paper 2, EU-27 Empirical Results 2024 (`paper2/`)

`main.tex` inputs `sections/00_executive_summary.tex` through `sections/10_data_availability.tex` (with `07b_compensability.tex` after the country profiles) and the four appendices in `appendix/`:

- `appendix_a_tables.tex`, full rankings for each axis and the covariance matrix
- `appendix_b_robustness.tex`, leave-one-axis-out, z-score, Dirichlet weight and winsorization tables
- `appendix_c_reproducibility.tex`, software versions and the reproduction steps
- `appendix_d_code.tex`, which prints `scripts/isi_results_paper2.py` with `listings`

Because Appendix D prints the script, any edit to `isi_results_paper2.py` changes the PDF.

`scripts/isi_results_paper2.py` writes everything in `tables/`. `figures/` holds pgfplots and TikZ sources, from the architecture diagram to the eight country radar charts.

Not used by the build:

- `sections_v1/` and `scripts/isi_results_paper2_v1.py`, the shorter draft kept when the paper was expanded on 22 February 2026. The v1 script writes into the same `tables/` folder and changes five of the current files, so restore them with `git restore paper2/tables` if you run it.
- `test_hfuzz.pdf`, a one-page test output.

## Paper 3, External Supplier Concentration in the EU-27 (`paper3_en/`, `paper3/`)

Paper 3 is a 9-page brief that summarises Papers 1 and 2. `paper3_en/` is the English edition and `paper3/` the German one, titled "Externe Lieferantenkonzentration in der EU-27". In both, `main.tex` inputs a single body file, `sections/brief_body.tex`, which has its numbers inline. The German `main.tex` keeps babel on English and renames the contents, references and abstract headings by hand.

`paper3/` also holds a longer version of the paper that `main.tex` does not input: `sections/00_executive_summary.tex` to `sections/08_conclusion.tex`, `appendix/`, `figures/`, and the generated `tables/` from `scripts/isi_results_paper3.py`. `paper3/ISI_Analytical_Brief_Kurier.md` holds German notes for offering the brief to the newspaper Kurier: a draft cover email and suggested headlines.

## Country briefs (`country_briefs/`)

One four-page brief per EU-27 member state, dated March 2026. Each `isi_country_brief_XX.tex` loads `isi-series.sty` and inputs no other files. Its two references are typed inline, so none of the briefs reads `country_briefs/references.bib`. The 27 single-country PDFs are committed next to their sources. `country_briefs/isi-series.sty` is a symlink to an absolute path outside the repository; [building.md](building.md) shows how to build around it.

`ISI_EU27_country_briefs.pdf` is all 27 briefs (108 pages) in ISO-code order, Austria first and Slovakia last. `MERGE_ORDER.txt` describes a different merge: by composite rank, Malta first, into a file called `ISI_EU27_Country_Brief_Series_2024.pdf`. That file is not in the repository.

## Release tags

- `v1.0`, methodology v1.0 with the 2024 vintage, on the commit that added the country briefs
- `isi-paper-3-v1.0`, the frozen Paper 3 release in both languages (28 February 2026)
- `paper3-v1.0-final`, `isi-paper3-eu27-v1.0` and `v1.0-paper3`, earlier Paper 3 builds from 27 and 28 February 2026

## Citation

```bibtex
@misc{isi_paper1,
  author       = {{International Sovereignty Institute}},
  title        = {{International Sovereignty Index} ({ISI}) Technical
                  Specification, Version~1.0},
  year         = {2026},
  howpublished = {Zenodo},
  note         = {ISI Paper Series, Paper~1},
  doi          = {10.5281/zenodo.18764227},
}

@misc{isi_paper2,
  author       = {{International Sovereignty Institute}},
  title        = {{International Sovereignty Index} ({ISI}): {EU-27}
                  Empirical Results~2024~(v1.0)},
  year         = {2026},
  howpublished = {Zenodo},
  note         = {ISI Paper Series, Paper~2},
  doi          = {10.5281/zenodo.18764170},
}
```
