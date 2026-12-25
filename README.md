# Erdos-Renyi Random Graph - Zero-freeness below Condensation

**Zero-freeness and Approximate Counting for Potts Antiferromagnets on Sparse Erdős–Rényi Random Graphs under Condensation**, by Zhidan Li, Shuai Shao, Ke Shi, and Kuan Yang.

The manuscript proves zero-freeness and deterministic approximate counting below condensation on sparse Erdős–Rényi random graphs. Strictly above condensation, every fixed neighborhood of the interpolation interval contains a zero with high probability. The paper also treats the proper-coloring endpoint and applications to the Ising and Viana–Bray models.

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
