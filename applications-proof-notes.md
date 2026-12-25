# Ising and Viana–Bray applications — 2026-12-06

## Section 9 revision

The introduction links the two-state specialization and independent edge signs to Section 8. The proof of Lemma 9.3 uses `lambda(z)` for the Ising moment bound so that `Lambda` retains its earlier meaning in the Bethe functional. Lemma 9.4 explains how the joint law of Taylor coefficients at zero determines evaluations on a connected domain by expanding successively along a path.

For each fixed degree, the cycle products identify the analytic limits. When the degree grows with the requested accuracy, Lemma 9.5 computes the coefficients by enumerating connected sets of the underlying graph. Both algorithms use the same three interpolation steps, with tolerance `epsilon` for Ising and `epsilon/2` for Viana–Bray. The Viana–Bray normalization and argument use the same rational approximation to the exponential.

The exact diagnostics below were rerun on all 761 signed graphs. The 4,566 coefficient checks, 9,132 denominator checks and 3,805 normalization checks passed.

## Deliverable and scope

Added `section/applications.tex` as an Applications section after polynomial interpolation, and added a short introduction paragraph pointing to it. The section includes model definitions, a two-part theorem, direct complex second moments, analytic cycle limits, and deterministic counting proofs.

The results concern simple G(n,d/n) graphs. Viana–Bray inputs additionally have independent uniform signs on the present edges. The graph/sign draw is random; after the signed graph has been given, the algorithm is deterministic. No Poisson multigraph ensemble is silently substituted.

- Ising: fixed w_* in (0,1), with d[(1-w_*)/(1+w_*)]² < 1; a fixed complex neighborhood of [w_*,1] is zero-free with high probability, and one graph event supports all rational target activities in the interval and all rational tolerances.
- Viana–Bray: fixed finite beta_* > 0, with d tanh²(beta_*) < 1; a fixed disk strictly larger than the target tanh interval is zero-free with high probability, giving a fixed complex neighborhood of [-beta_*,beta_*] in the temperature variable and deterministic counting for all rational targets in that interval.

Both algorithms output rational multiplicative exp(±epsilon) approximations. Their bit running time is polynomial in (n + bit(target) + bit(epsilon))/epsilon on every valid input, including graph instances outside the high-probability event. Interval endpoints and d are fixed before the input. The proof makes no critical-boundary or two-state zero-temperature claim.

The reference source was read but not changed. The article contains the required arguments and cites published model references rather than attributing mathematical inputs to an unpublished manuscript. No q=2 condensation-threshold equality is assumed.

## Mathematical construction

1. **Common polynomial and normalization.** Use I_{G,J}(t)=2^{-n} sum_sigma product_e(1+t J_e sigma_u sigma_v). The unsigned model is exactly q=2 in the current manuscript. For Viana–Bray, Z(beta)=2^n cosh(beta)^m I(tanh(beta)). The conventional Ising Hamiltonian normalization is also stated explicitly.
2. **Untruncated Ising second moment.** Edge independence reduces the second moment to the magnetizations S_sigma, S_tau and S_{sigma*tau}. Only their Rademacher marginal laws are used; they are not assumed jointly independent. Hölder with weights proportional to d(Re z)_+, d(Re z)_+ and d|z|² gives a bound with denominator sqrt(1-d(|z|²+2(Re z)_+)).
3. **Untruncated signed second moment.** Averaging over independent signs cancels the two single-replica terms. The exact remaining product depends only on the overlap spin. The Gaussian/Rademacher bound gives E|I(z)|² ≤ (1-d|z|²)^(-1/2).
4. **General analytic identification.** Pointwise L² bounds imply analytic tightness. A finite chain of overlapping Taylor disks shows that the full coefficient sequence at zero determines all evaluations on a connected domain. This explicitly avoids assuming that a Taylor series centered at zero converges throughout a long tube. Minimum-modulus continuity then yields zero-freeness on compact sets.
5. **Finite cycle coefficients.** The exact spin expansion contains only edge sets of even degree at every vertex. Excluding positive-excess supports with at most 2k edges has probability 1-O_k(1/n), and identifies each fixed k-jet with the short-cycle product. This fixed-order probabilistic identity is used only to identify the analytic limit, not to calculate the algorithm's growing truncation order.
6. **Unsigned compensation.** The Ising cycle limit includes A_d(z) and the centered cycle series. A_d analytically continues the deterministic mean sum; no convergence of the uncompensated mean series is asserted where d|z| ≥ 1.
7. **Signed cycle limit.** Each short cycle receives an independent uniform product sign on the disjoint-cycle event. Poisson thinning gives independent positive and negative counts of means d^ell/(4ell). The two logarithms are grouped at each length before summing; their deterministic linear means cancel. Absolute local uniform convergence of the grouped series follows from the square-root fluctuation and quadratic remainder bounds. Separate uncentered positive and negative log series need not converge.
8. **Signed coefficient oracle.** Edge signs preserve leaf cancellation, connected-support inversion, and exact truncated spin enumeration. The old connected-set budget event depends only on the underlying graph, so it works for every sign assignment and every cutoff. The polynomial coefficients are in fact integers in the two-state signed model.
9. **Uniform Ising targets.** A fixed rational anchor slightly beyond the endpoint gives a fixed mapping polynomial shape. Scale this shape by the input rational t(w). The map degree, disk radius, cutoff constants, and output-size budget are uniform across all targets. In particular, the output-size constant must not depend on the numerical value of the input denominator.
10. **Viana–Bray arithmetic.** Approximate only exp(beta) by a positive rational U. Set t_tilde=(U²-1)/(U²+1) and c_tilde=(U+U^{-1})/2 exactly. These equal tanh(beta_tilde) and cosh(beta_tilde) for beta_tilde=log U, which is used only in the proof. This ensures exact normalization at one effective temperature. The bound |d log Z/dbeta|≤m controls both parameter and normalization perturbations together.
11. **Error budgets.** In Viana–Bray, the logarithmic interpolation error is at most epsilon/8, the final rational exponential error at most epsilon/8, and the effective-temperature error at most epsilon/16. The Ising construction has two errors of at most epsilon/4 each. Exact rational prefactors introduce no extra errors.
12. **Every-input runtime.** Connected-set enumeration stops at the existing budget. Before the final exponentiation, enforce a fixed O(n+m+1) size cap. Positivity for real |t|≤a<1 yields (1-a)^m≤I(t)≤(1+a)^m, showing that the cap never triggers on the good event and controls output length on arbitrary graphs. Target encoding length is explicitly included in the runtime.

## Exact finite diagnostics

`tmp/applications-20261206/verify_signed_coefficients.py` enumerates all 761 labeled signed simple graphs on 0 through 4 vertices (each possible edge is absent, positive, or negative).

All checks passed using exact integers and `fractions.Fraction`:

- Spin sum equals the even-degree edge-support expansion.
- Formal logarithm equals logarithmic differentiation recursion through degree 6.
- Connected induced-set Möbius inversion, disconnectedness cancellation, and support-size cutoff hold.
- Polynomial coefficients are integers and degree-j logarithm denominators divide j!.
- For U in {1/3,1/2,1,3/2,3}, the identity Z(log U)=2^n[(U+U^{-1})/2]^m I((U²-1)/(U²+1)) holds exactly. The left side is evaluated as a sum of integer powers of U, without numerical logarithms.

Totals: 4566 coefficient degrees, 9132 denominator checks, and 3805 normalization identities. Machine-readable results: `tmp/applications-20261206/signed-checks.json`.

These are finite algebraic diagnostics. They do not prove the probability limits, complex zero-freeness, or asymptotic complexity, which are proved separately in the section.

## Published references

Bibliographic metadata was checked against publisher and university records:

- L. Viana and A. J. Bray, *Phase diagrams for dilute spin glasses*, Journal of Physics C: Solid State Physics 18(15):3037–3051 (1985), https://doi.org/10.1088/0022-3719/18/15/013 .
- Francesco Guerra and Fabio Lucio Toninelli, *The High Temperature Region of the Viana–Bray Diluted Spin Glass Model*, Journal of Statistical Physics 115(1–2):531–555 (2004), https://doi.org/10.1023/B:JOSS.0000019815.11115.54 . The TU Eindhoven publication record confirms the journal metadata: https://research.tue.nl/en/publications/the-high-temperature-region-of-the-viana-bray-diluted-spin-glass-/ .

These references provide model background. The section proves the statements used for this simple-graph application directly.

## Review and document validation

Pre-edit root, introduction, bibliography, PDF and preceding proof sections are saved under `tmp/applications-20261206/before-*`. The unchanged reference source's digest is saved in `source-digest.json`.

Independent mathematical review and final validation results follow.


- Three independent reviews checked the unsigned second moment and analytic transfer; the signed moment, cycle limit and oracle; and both uniform-target counting algorithms and their bit complexity. No substantive gap was identified. The review clarified that the Ising cutoff is the least satisfying integer and that both tolerance inputs are rational; these changes are included.
- Final TeX Live / latexmk root build: exit code 0. BibTeX was explicitly refreshed. Logs are `tmp/applications-20261206/build-final.json` and `bibtex.log`.
- Final PDF: 67 pages. Applications is Section 9, with Theorem 9.1, on pages 59–66; references are on page 67.
- Rendered and visually inspected pages 2–4 and 59–67. The contents, introduction, all added proof pages and references display correctly. One newly detected long inline formula was changed to a display; no new overfull boxes remain.
- No undefined references, undefined citations, or TeX errors. The only overfull warning is the pre-existing 4.80713pt box in `section/statistical-physics-benchmark.tex`, lines 353–358.
- The root PDF and build-directory PDF are byte-identical. Root SyncTeX and bibliography were synchronized.
- The reference source is unchanged. The earlier local-moment, zero-freeness, proper-coloring and polynomial-interpolation proof sources are byte-identical to their snapshots for this task.
- The active article source and bibliography contain no reference to the unpublished source name.
- Machine-readable verification and PDF digest: `tmp/applications-20261206/validation-final.json`.

The build and rendering checks concern the document artifacts. Mathematical validity is assessed separately through the written arguments and the independent reviews; the finite tests do not replace those proofs.
