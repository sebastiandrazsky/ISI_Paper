# Building the papers

Every document in the repository builds with pdfLaTeX. Citations go through BibTeX and natbib in the numbered `unsrtnat` style, which `isi-series.sty` sets up. The style file says not to compile with XeLaTeX or LuaLaTeX. Under XeLaTeX the build stops at `\begin{document}` with a microtype error, because font expansion does not work there.

The commands below were all run with TeX Live 2025 (pdfTeX 1.40.27) on macOS.

## Paper 1

From the repository root:

```bash
latexmk -pdf main.tex
```

latexmk reads the root `.latexmkrc`, which writes everything to `output/` and allows up to five passes. The same file sets `$pdf_mode = 5`, which means XeLaTeX, and `-pdf` overrides it. latexmk finds the `\bibliography` call and runs BibTeX, so the Biber command configured in `.latexmkrc` is never used. When latexmk exits, an `END` block in `.latexmkrc` prints a warning if `output/main.log` reports undefined references or citations. It does not change the exit status.

Without latexmk, the sequence from the header of `main.tex` writes `main.pdf` next to the sources, where the committed copy sits:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

`./scripts/clean.sh` runs `latexmk -C` and deletes the files in `output/`.

## Paper 2

`paper2/Makefile` has these targets:

- `all`, the default: three pdflatex passes with BibTeX after the first, then `check`
- `main.pdf`: the build without `check`
- `check`: counts overfull and underfull boxes, LaTeX and package warnings, and lines containing "undefined" in `main.log`, and fails unless the total is zero
- `audit`: prints each of those lines
- `quick`: a single pdflatex pass
- `clean`: removes the auxiliary files
- `distclean`: also removes `main.pdf`

The Makefile sends pdflatex output to `/dev/null`. When a pass fails, read `paper2/main.log`.

The `main.pdf` rule depends on `main.tex`, `references.bib` and the files in `sections/`, `tables/` and `figures/`. It does not list `appendix/` or the script that Appendix D prints. In a fresh clone, `make` can also treat the committed `main.pdf` as up to date. The make that ships with macOS (GNU Make 3.81) compares timestamps in whole seconds, and a checkout usually writes `main.pdf` and its sources within the same second. Pass `-B` to force a full build:

```bash
make -B -C paper2
```

`check` reads `main.log` without testing that it exists. If the build was skipped and there is no log, it prints grep errors and reports zero warnings, so a plain `make -C paper2` in a fresh clone on macOS passes without building anything.

## Paper 3

```bash
(cd paper3_en && latexmk -pdf main.tex)
(cd paper3 && latexmk -pdf main.tex)
```

Neither directory has a `.latexmkrc`, so latexmk uses its defaults and writes `main.pdf` in place. The four-step pdflatex and BibTeX sequence from Paper 1 also works. Both editions come out at 9 pages with no overfull boxes and no LaTeX warnings.

## Country briefs

```bash
cd country_briefs
for f in isi_country_brief_??.tex; do
  TEXINPUTS=..: pdflatex -interaction=nonstopmode "$f"
  TEXINPUTS=..: pdflatex -interaction=nonstopmode "$f"
done
pdfunite isi_country_brief_??.pdf ISI_EU27_country_briefs.pdf
```

`country_briefs/isi-series.sty` is a symlink to an absolute path on the author's machine. Anywhere else the link is dangling and pdfLaTeX stops because it cannot find `isi-series.sty`. `TEXINPUTS=..:` adds the repository root, which holds the real file, to the search path.

Each brief needs two passes. After the first, the sentence that refers to the axis-profile table prints "??" in place of the table number. There are no BibTeX citations in the briefs.

`pdfunite` ships with Poppler. The shell glob sorts the files by ISO code, which is the page order of the committed combined PDF. According to its metadata that PDF was written by Ghostscript, but `pdfunite` gives the same 108 pages in the same order.

## Regenerating the tables

The two scripts need only NumPy. They find their output folder from their own path, so they can be run from any directory:

```bash
python3 paper2/scripts/isi_results_paper2.py    # writes paper2/tables/
python3 paper3/scripts/isi_results_paper3.py    # writes paper3/tables/
```

Both seed NumPy's random generator before the Dirichlet weight simulation (20240222 for Paper 2, 42 for Paper 3). With Python 3.14 and NumPy 2.5.5 they reproduce every committed table byte for byte. Appendix C of Paper 2 records its own test run with Python 3.14.0 and NumPy 2.2.6.

The Paper 2 script embeds the 27 country scores and writes `.tex` table fragments and `.dat` plot coordinates into `paper2/tables/`. Paper 2 inputs all 31 of the `.tex` fragments. Its other tables, such as the summary statistics and the correlation matrices, are written directly in the section files. Two figures, the ECDF and the Lorenz curve, read their data from the `.dat` files. The other pgfplots figures in `paper2/figures/` carry their data inline. `paper3/scripts/isi_results_paper3.py` does the same job for `paper3/tables/`, which only the unused long draft of Paper 3 reads.

## Known problems

The committed root `main.pdf` (Paper 1) was built without a BibTeX run, so seven citations print as question marks and the reference list is missing. A fresh build fixes both and comes out at 66 pages instead of 65.

The Paper 2 warning check fails. `make -B -C paper2` writes `main.pdf`, then `check` counts 213 overfull boxes and make exits with status 2. Appendix C of Paper 2 says the build should have zero.

Appendix C of Paper 2 gives the Dirichlet seed as `np.random.seed(42)`. The Paper 2 script uses 20240222, and the committed tables match that seed.

Several files still assume the XeLaTeX and Biber setup from the first commit. The papers moved to pdfLaTeX and natbib later and these files were not updated:

- `.latexmkrc` defaults to XeLaTeX and configures Biber
- `scripts/build.sh` calls `latexmk -xelatex` and fails at the microtype error, and `scripts/watch.sh` runs the same command in watch mode
- `.vscode/settings.json` has a LaTeX Workshop recipe that runs `latexmk -xelatex`, with forward and inverse search set up for the Skim viewer
- `.github/workflows/ci.yml` builds `main.tex` with `latexmk_use_xelatex: true`
- `preamble/` loads fontspec and biblatex, and `main.tex` does not input it

`scripts/clean.sh` and `scripts/lint.sh` work as they are.
