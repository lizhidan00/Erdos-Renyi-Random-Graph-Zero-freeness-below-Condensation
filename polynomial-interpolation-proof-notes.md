# Polynomial interpolation proof revision — 2026-12-06

## Section 8 exposition

The opening explains how the zero-free neighborhood of `[t,0]` reduces approximation of `P_G(t)` to computing the first logarithmic coefficients at zero. Section 8.1 controls the number of connected vertex sets for all sizes on one event. Section 8.2 proves the disk at zero for the full polynomial and covers the rest of the segment by the local results of Sections 6 and 7. Only the latter part uses the strict condensation assumption.

Section 8.3 defines the logarithm on a slightly larger open disk before estimating its Taylor remainder. Section 8.4 accounts separately for the two approximation errors and for the two early exits. Membership in the zero-free event is used only in the proof of accuracy. The algorithm tests the number of enumerated sets and the size of the rational exponent directly.

The revised section keeps the original labels used in Section 9. The existing exact coefficient and enumeration tests passed again on 1,188 graph cases covering 5,988 coefficient degrees. These finite checks cover the algebra and enumeration, with the probability bounds proved separately in the manuscript.

## Result and scope

Completed `section/polynomial-interpolation.tex` with a proof of the deterministic approximation theorem in the introduction. The fixed parameters are integer q ≥ 2, d > 0 and rational w in [0,1], with q ≥ 3 for proper colorings, under the strict assumption d < d_cond(q,w). The introduction previously included the threshold boundary; it now states the strict inequality required by the existing local zero-freeness theorems.

The output is a rational multiplicative exp(±epsilon) approximation on one graph event of probability 1-o(1) under G(n,d/n). This event works simultaneously for every rational epsilon in (0,1). The bit running time is polynomial in (n + bit(epsilon))/epsilon on every graph, including graphs outside the success event. The trivial w=1 and edgeless cases are exact.

The section includes all additional coefficient, interpolation, and arithmetic lemmas it uses. It relies on the local zero-freeness results already established in this article. It contains no attribution to an unpublished comparison manuscript. Published methodological references are retained, with the required arguments proved explicitly.

## Proof structure and decisions

1. **Coefficient support.** Leaf averaging cancels each edge-set term with a leaf. A nonzero term with j edges has at most j incident vertices. The formal logarithm permits repeated and intersecting edge sets; the total support still has size at most j. Subset inversion and additivity over connected components give the connected induced-set formula.
2. **Exact coefficient computation.** For every retained vertex set S, enumerate colorings over each T ⊆ S, costing (q+1)^|S| assignments in total. Multiply linear edge factors with degree truncation, and use P' = P(log P)' to recover the logarithm. No enumeration of all edge subsets of a k-vertex graph is needed.
3. **Common denominators.** The coefficient of degree j in P_H has denominator dividing q^j; the corresponding logarithmic coefficient has denominator dividing j!q^j. Together with explicit magnitude bounds, this gives polynomial bit lengths, including partial sums and the final composition.
4. **Enumeration event and stopping.** A spanning-tree union bound yields E N_s ≤ n[e(d+1)]^s. With integer B > 2e(d+1), the single event N_s ≤ n²B^s for all 1 ≤ s ≤ n has failure probability O(1/n). Enumerate connected sets by extension and deterministic deduplication. Stop immediately if a layer exceeds its budget. A failure layer can generate proposals only from an already completed bounded layer, so its own cost is controlled.
5. **Product point.** A direct Gaussian–Hoeffding bound gives an unrestricted second-moment bound for the full polynomial in a disk around zero, without a condensation assumption. Analytic tightness and fixed Taylor coefficients identify its limit as a nonzero Poisson cycle product. This covers q=2 as well.
6. **Whole segment.** The general softening comparison shows d_cond(q,w_s) ≥ d_cond(q,w) for s between t and zero. Apply the existing positive-temperature theorem, the proper-coloring endpoint theorem if needed, and the new product-point lemma. A finite half-radius cover yields a fixed closed zero-free tube. No joint convergence across distinct local disks is assumed.
7. **Rational polynomial map.** Truncate -log(1-alpha z), then normalize by the value at 1. Explicit rational parameter choices map a disk of fixed radius R > 1 into half the zero-free tube, with endpoints 0 and t. The graph polynomial composed with this map is suitable for logarithmic Taylor approximation.
8. **Interpolation error.** Factoring Q into roots outside the disk gives the error D/[(k+1)(R-1)R^k]. Choose k = O(log(n/epsilon)) using exact rational comparisons. Compose the first k logarithmic coefficients exactly.
9. **Positive rational output.** For rational x, write x=nu*y with |y|≤1/2, truncate the exponential series, and take an exact integer power. The log error is at most epsilon/4. An explicit test |x|≤C(n+m+1) guarantees polynomial output length on arbitrary graphs. Positivity and elementary partition-function bounds show that the test never fails on the success event, including at w=0.
10. **Error and complexity.** The analytic and rational exponential errors are each at most epsilon/4. The normalization q^n xi^m is exact. The enumeration and zero-free events are independent of epsilon, so the all-accuracy assertion needs no infinite union bound. The coefficient cost is poly(n,k)[B(q+1)]^k; all remaining operations have polynomial bit cost.

The theorem fixes q,d,w in advance. The rational tube width and polynomial map may be hardwired into the algorithm. The proof does not provide a uniform algorithm for extracting a numerical tube width from a numerical condensation-gap estimate, nor a boundary result at d=d_cond.

## Independent mathematical review

Three independent reviews checked separate pieces of the newly written proof:

- Connected support, denominators, exact coefficient computation, the enumeration stopping budget, and the event for all cutoffs.
- The product-point second moment, Gaussian constants, analytic tightness, cycle coefficient identification, softening comparison, and finite tube cover.
- The rational map, root-tail error, rational exponential output, composition bit lengths, and arbitrary-input running time.

No substantive gap was identified in these reviews. A missing math delimiter was corrected, and the partial-sum denominator argument was made explicit. These reviews concern the added reduction and its use of the previously established statements, not a new independent audit of all earlier statistical-physics inputs.

## Exact finite diagnostics

`tmp/polynomial-interpolation-20261206/verify_coefficients.py` uses exact integers and `fractions.Fraction`.

- Exhaustive q=2 graphs on n=0,...,5, through degree 5: 1100 cases.
- Exhaustive q=3 graphs on n=0,...,4, through degree 5: 76 cases.
- Twelve additional q=2/q=3 cases through degree 9: triangles, four-cycles, disjoint triangles, triangles sharing a vertex or an edge, and K5.
- Total: 1188 graph cases, 5988 coefficient degrees, 11976 denominator checks, and 20650 connected vertex sets.

All checks passed: direct color-sum coefficients, formal logarithm versus recursion, connected induced-set inversion, support and disconnectedness vanishings, both denominator bounds, and enumeration versus brute force. Machine-readable results are in `tmp/polynomial-interpolation-20261206/coefficient-checks.json`.

These are finite diagnostics, not proofs of the identities, random-graph probability bounds, or asymptotic running times. Those proofs are in the LaTeX source.

## Bibliographic checks

Added published references for the two methodological precedents:

- Alexander Barvinok, *Combinatorics and Complexity of Partition Functions*, Algorithms and Combinatorics 30, Springer, 2016. Publisher metadata: https://link.springer.com/book/10.1007/978-3-319-51829-9 . The publisher lists copyright 2016 and electronic publication in 2017; the bibliography uses the standard 2016 book year.
- Viresh Patel and Guus Regts, *Deterministic Polynomial-Time Approximation Algorithms for Partition Functions and Graph Polynomials*, SIAM Journal on Computing 46(6):1893–1919, 2017. Publisher metadata: https://epubs.siam.org/doi/abs/10.1137/16M1101003 .

The proof does not invoke an unproved algorithmic theorem from either reference.

## Build and rendered PDF validation

Pre-edit snapshots are retained in `tmp/polynomial-interpolation-20261206/before-*`.


- Final root build: TeX Live / latexmk, exit code 0; BibTeX was explicitly refreshed. Evidence: `tmp/polynomial-interpolation-20261206/build-final.json` and `bibtex.log`.
- PDF: 60 pages. The new section is on pages 51–59. Root PDF and `output/pdf/random-graph-condensation.pdf` are byte-identical; the root SyncTeX and bibliography were also synchronized.
- Rendered and visually inspected pages 2–3 and 51–60, covering the contents, revised theorem, every new proof page, and references. No clipping, overlap, missing symbols, or unresolved links were seen in the changed material.
- No undefined citations, undefined cross-references, or TeX errors. No new overfull boxes; the sole remaining warning is the pre-existing 4.80713pt overfull box in `section/statistical-physics-benchmark.tex`, lines 353–358.
- The local-moment, zero-freeness and proper-coloring section sources remain byte-identical to the pre-edit snapshots for this task.
- Active article TeX and bibliography contain no reference to the unpublished source name.
- Machine-readable final validation and PDF digest: `tmp/polynomial-interpolation-20261206/validation-final.json`.

A successful build and a visual check validate the document artifacts; the mathematical arguments are supported separately by the proofs and reviews described above.
