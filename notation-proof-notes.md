# Complement notation — 2026-12-09

The manuscript uses `E^c` for the complement of an event. The saved definition in `section/preparation.tex` already states this convention as `\calE^c = \Omega \setminus \calE`.

Replaced all 14 remaining uses of `\overline` for complements in `section/concentration.tex`: `A_n` (6), the edge-count event (1), `\calH` (4), and `\calD` (3). The edge-count event is written `\calT_n^c`, matching its definition as `\calT_n = \{M \le Cn\}`.

A full search of the main manuscript, its included sections, and local style files leaves 23 uses of `\overline`: 10 for the averaged normalizer, 11 for closures, and 2 for complex conjugation. These have different meanings and are retained. No mathematical argument was changed.

Validation: `git diff --check` passed. The initial root-directory build failed while reading a malformed generated `.aux` file. A fresh TeX Live/pdfLaTeX build of the root manuscript in `output/complement-notation-20261209/` succeeded, with no unresolved references or citations. The existing 4.80713pt overfull box in `section/statistical-physics-benchmark.tex` remains. The rendered complement notation on PDF page 18 was visually checked, and the verified PDF was copied to `random-graph-condensation.pdf`.
