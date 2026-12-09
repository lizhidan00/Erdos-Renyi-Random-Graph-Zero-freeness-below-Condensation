# Erdos-Renyi Random Graph - Zero-freeness below Condensation

Research manuscript: **Zero-freeness and FPTAS for Potts Antiferromagnets on Sparse Erdős–Rényi Random Graphs up to Condensation**, by Zhidan Li, Ke Shi, and Kuan Yang.

The manuscript studies local zero-freeness and deterministic approximate counting for sparse random graphs, using local moments, small-subgraph conditioning, and fixed-graph truncation. It also treats the proper-coloring endpoint and Ising and Viana–Bray applications.

## Files

- [`random-graph-condensation.tex`](random-graph-condensation.tex): main LaTeX document.
- [`random-graph-condensation.pdf`](random-graph-condensation.pdf): compiled manuscript.
- [`section/`](section/): manuscript sections.
- [`reference.bib`](reference.bib), [`macros.sty`](macros.sty), and [`notation.sty`](notation.sty): bibliography and local style files.
- `*-proof-notes.md`: working notes on the proofs.

## Build

Use a TeX installation with pdfLaTeX, BibTeX, `latexmk`, and the packages loaded by the document and its style files. The manuscript has been compiled with TeX Live 2024.

From the repository root:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  -file-line-error -outdir=output/pdf random-graph-condensation.tex
```

The output is `output/pdf/random-graph-condensation.pdf`. After a successful build, update the tracked PDF with:

```sh
cp output/pdf/random-graph-condensation.pdf random-graph-condensation.pdf
```

## Synchronize changes

The local `main` branch tracks `origin/main`. With a clean working tree, retrieve remote changes using `git pull --ff-only`. After editing and rebuilding:

```sh
git add random-graph-condensation.tex random-graph-condensation.pdf \
  section reference.bib macros.sty notation.sty *-proof-notes.md README.md .gitignore
git commit -m "Update manuscript"
git push
```

Temporary files, compilation intermediates, editor settings, and the independent reference manuscript are retained locally and excluded from version control.
