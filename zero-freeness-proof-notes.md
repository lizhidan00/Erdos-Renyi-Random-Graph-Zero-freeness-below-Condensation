# Local zero-freeness and typicality of the fixed graph truncation

Date: 2026-12-06.
Primary source changed: `section/zero-freeness.tex`.
Additional source changed: `reference.bib`.

## Result and assumptions

The new section proves local zero-freeness of `P_G` and `P_n(E_n)->1` for the **same graph event** constructed in `section/local-moment.tex`. The assumptions are fixed `q>=2`, `d>0`, `0<w<1`, and `d<d_cond(q,w)`, with the normalization parameter `-1/(q-1)<t<0`. The argument uses the preceding section's local moments, mixed cycle moments, and fixed graph truncation as proved inputs; it does not independently re-establish their upstream variational or planted-overlap inputs.

For one fixed disk `Omega={|z-t|<h}`, the section proves convergence of both `Y_n=P_G 1{E_n}` and `P_G` as random holomorphic functions. The limit is almost surely nowhere zero. For every fixed `h'<h`, this implies

`P_n(E_n and P_G(z)!=0 for all |z-t|<=h')->1`.

The conclusion is on each fixed compact disk. It neither asserts an exponential bound on the unweighted failure probability nor covers the zero-temperature or condensation boundaries.

## Self-contained proof organization

The article states and proves the compensated-cycle limit, finite-cycle projection estimates, joint real-parameter convergence, original-law typicality, functional convergence, and minimum-modulus transfer in its own notation. References to the unpublished comparison manuscript and its bibliography entry have been removed.

The analytic disk is centered at the negative real anchor `t` and need not contain `0`. In particular, `Y_n(0)=1{E_n}`; identifying its coefficients with those of `P_G` before establishing typicality would be circular. The proof instead identifies the analytic limit through joint real evaluations inside the available disk.

The analytic preliminaries are now expanded in place: completeness and separability of `Hol(Omega)`, the area-average inequality derived from circle orthogonality, and compactness derived from Cauchy derivative bounds and diagonal extraction. Measurable recovery of the Taylor coefficients identifies the entire probability law. The final minimum-modulus estimate is also proved explicitly. Standard probability theorems retain their published references.

## Proof dependencies

1. `cor:fixed-truncation-moments` supplies `E Y_n(x)->a(x)`, `E Y_n(x)^2->a(x)^2 exp(S_infty(x))`, all mixed factorial cycle moments, and a complex second absolute-moment bound. These facts do not assume `P_n(E_n)->1`.
2. The compensated Poisson series constructs a random holomorphic `W`, and proves strict positivity at real points by a finite real exponent.
3. Ordinary and `Y_n(x)`-weighted cycle laws converge to products of Poisson distributions. The weighted normalization is `b_n(x)=E Y_n(x)`, with `b_n(x)/a_n(x)->1`.
4. Finite-cycle conditional expectation gives an `L^2` projection. A lower bound for its second moment uses finite count boxes, followed by monotone exhaustion; there is no exchange of an unbounded count sum with a limit.
5. At every finite list of real parameters, those projections are driven by the same finite cycle-count vector. The `L^2` residuals vanish as the cycle cutoff tends to infinity, yielding the required **joint**, rather than only marginal, real limits.
6. Taking the single real point `t`, strict positivity of `W(t)` and closed-set Portmanteau give `P_n(E_n^c)->0` from the exact identity `E_n^c={Y_n(t)=0}`.
7. Area averages, Markov, Cauchy derivative bounds, and diagonal compactness give tightness in `Hol(Omega)`. The joint real limits identify every subsequential law, and minimum-modulus continuity gives compact-disk zero-freeness.

This order avoids circularity: no original-law typicality is used in Steps 1–5, and the finite-temperature identity in Step 6 is applied only after the positive limit is proved.

## Quantitative estimates and normalization checks

Choose

`|t|<r<min{1,d^(-1/2),(q-1)^(-1/3)}`,

and then shrink the analytic disk, keeping the graph event fixed. Set `theta=d r^2<1` and `kappa=(q-1)r^3<1`. The choice also works for `q=2` because `|t|<1`.

On an auxiliary Poisson space, define

`W_L(z)=a(z) product_(ell=3)^L (1+delta_ell(z))^(C_ell) exp(-mu_ell delta_ell(z))`.

The two logarithmic series have expected sums of absolute supremum norms bounded by

`(q-1) sum_(ell>=3) (sqrt(d) r)^ell/sqrt(2 ell)`,

and

`(q-1)^2/[4(1-kappa)] sum_(ell>=3) theta^ell/ell`.

Tonelli therefore gives almost sure absolute uniform convergence, and `W=a exp(finite holomorphic sum)` is nowhere zero. The deterministic factor `a(z)` stays in its closed analytic form. The argument never imposes `d|z|<1`, nor uses the generally divergent uncompensated product.

For real x, both the finite-cycle Poisson product and the graph conditional expectation have the same residual scale:

`D_L(x)=a(x)^2 [exp(S_infty(x))-exp(S_L(x))]`.

The Poisson product residual equals `D_L(x)`; the graph projection residual has limsup at most `D_L(x)`. The explicit tail bound is

`S_infty(x)-S_L(x) <= (q-1)^2 theta^(L+1)/[2(L+1)(1-theta)]`.

This supplies the bounded-Lipschitz comparison for any finite vector of real evaluation points, with order of limits **first n, then L**.

The factorial-moment argument explicitly proves tightness, uniform integrability of each fixed factorial monomial, and uniqueness of the subsequential limit by its probability generating function. It does not assume finite-n uniform exponential moments. Strict positivity of the Poisson limit comes from convergence of its logarithm, not merely from an `L^2`-bounded positive martingale.

For analytic-law identification, the section avoids an unexplained invocation of the identity theorem for probability laws. The evaluations at `t` and `x_m=t+h/(m+2)` measurably recover the Taylor coefficients recursively. Equality of the countable evaluation laws gives equality of finite Taylor-polynomial laws, and the Taylor polynomials converge locally uniformly on the centered disk.

## Sources checked

- Janson (1995), *Random Regular Graphs: Asymptotic Distributions and Contiguity*, Combinatorics, Probability and Computing 4(4), 369–405: [publisher record](https://www.cambridge.org/core/journals/combinatorics-probability-and-computing/article/abs/random-regular-graphs-asymptotic-distributions-and-contiguity/87239F9181B8F1CCDD4E48AB85E5AE96). This is cited for the method; the actual finite-cycle projection argument is proved in the section.
- Shirai (2012), *Limit theorems for random analytic functions and their zeros*, RIMS Kokyuroku Bessatsu B34, 335–359: [published text](https://www.kurims.kyoto-u.ac.jp/~kenkyubu/bessatsu/open/B34/pdf/B34_020.pdf). Section 2, Proposition 2.5 and Lemma 2.6 support the analytic-function-space and area-average/tightness facts; the needed argument is supplied in the manuscript.
- Billingsley (1999), already in the project bibliography, is used for Portmanteau, continuous mapping, and Prokhorov.

## Mathematical review

Separate read-only reviews checked the full SSC and typicality argument, the compensated analytic limit and measurable-law identification, and the analytic transfer. No blocking mathematical issue remained. This validation is separate from the root build and PDF inspection recorded below.

## Initial root build and rendered-PDF validation

- Compiled `random-graph-condensation.tex` with the LaTeX plugin's compile helper using the detected TeX Live/latexmk toolchain. The root build succeeded; the final PDF has 44 pages (545654 bytes).
- Checked the final log: no undefined references or citations and no compile errors. The only remaining overfull box is the pre-existing 4.80713pt warning in `section/statistical-physics-benchmark.tex`, lines 356–361. The new section introduces no remaining box warnings.
- Rendered and visually inspected the contents page (page 2), all pages containing the new section (pages 37–43), and the bibliography (page 44). Equations, page breaks, section entries, and citations are legible and correctly placed.
- Confirmed byte-for-byte that `section/local-moment.tex` is unchanged from the snapshot taken before this task.
- Copied the final PDF and SyncTeX file from `output/pdf/` to the project root and verified that both copies agree byte-for-byte. Build output, source snapshots, and page renders are retained in `tmp/local-zero-freeness-20261206/`.
- Compilation and rendering validate the document artifacts. The separate mathematical reviews above validate the new argument relative to its explicitly stated inputs from the preceding sections; they do not establish the unfinished zero-temperature or counting sections.

## Self-contained revision on 2026-12-06

- Removed all comparison-manuscript citations and discussion from the active article, along with the corresponding bibliography entry.
- Added direct derivations of the analytic preliminary estimates and expanded the proof that joint real evaluations determine the functional law.
- Preserved all theorem statements, event definitions, and the order in which typicality and zero-freeness are established.
- Before-revision snapshots are retained in `tmp/zero-freeness-self-contained-20261206/`.

### Verification of the self-contained revision

The new analytic derivations were independently reviewed without a blocking issue. The root TeX Live build succeeded after explicitly regenerating the bibliography and replacing the stale root `.bbl` file. The final PDF has 44 pages (535879 bytes). Text extraction confirms that the removed manuscript citation and description are absent from the compiled PDF. Pages 37–44 were rendered and visually inspected, including the expanded proofs and bibliography. The final log has no undefined references or citations and no new box warnings; the pre-existing 4.80713pt warning in the statistical-physics section remains. The root PDF and SyncTeX were synchronized with the verified build. The local-moment source is byte-for-byte unchanged from the revision snapshot.

## Conditional means given short-cycle counts (2026-12-12)

In Lemma 6.4, fixing the counts $c$ specifies an atom $A_{n,c}=\{X_n^{(L)}=c\}$ of the conditioning sigma-algebra whenever the event is nonempty. The weighted graph law has density $Y_n(x)/b_n(x)$, so $b_n(x)r_{n,x}(c)$ is the expectation of $Y_n(x)$ restricted to $A_{n,c}$. Dividing by the original probability $p_n(c)>0$ gives the conditional mean in (51).

For fixed $L$ and $c$, the singleton indicator is bounded and continuous on the discrete count space. The two weak limits in Lemma 6.3 therefore give convergence of the two point probabilities. Since $p(c)>0$, the ratio is defined for all sufficiently large $n$. The revised proof combines the duplicate displays and uses the weighted Poisson factor $e^{-\lambda_\iota(x)}$. Dividing it by $e^{-\mu_\iota}$ produces the compensating exponential in $W_L(x)$.

The root manuscript compiled with all citations and cross-references resolved. The rendered proof on pages 44–45 matched the independently compiled copy.

## Closed neighborhoods in Lemma 6.6 (2026-12-13)

The proof now defines $K^\varepsilon$ using $\operatorname{dist}(u,K)\le\varepsilon$, as in the area-mean lemma. For a nonempty compact $K\subset\Omega$, choosing $\varepsilon$ smaller than the distance from $K$ to the boundary of $\Omega$ keeps $K^\varepsilon$ compactly contained in $\Omega$. For every $z\in K$, the inequality $\operatorname{dist}(u,K)\le |u-z|$ puts the entire closed disk $\overline{D(z,\varepsilon)}$ in $K^\varepsilon$. This gives a single region of integration for all centers $z\in K$.

## Opening of Section 6.4 (2026-12-17)

For each fixed closed disk $K$ inside $\Omega$, the distance from the origin to $Y_n(K)$ equals $m_K(Y_n)$. It is positive exactly on the joint event in Theorem 6.1 for the corresponding disk. The introduction connects this observation to Lemma 6.6 and the almost sure positivity of $m_K(W)$. The proof and theorem statement are unchanged.

## Tightness in Lemma 6.6 (2026-12-18)

Taking $z'=\overline z$ in the uniform limit in Corollary 5.6 verifies the second-moment hypothesis of Corollary 2.6 for the tail of the sequence. The area estimate and compactness argument are already in the preliminaries. The proofs of Lemmas 7.7, 8.3 and 9.4 now cite the same tightness criterion where they previously referred to those steps in Lemma 6.6.

The identity theorem gives uniqueness for each function. The proof retains the measurable recovery of the Taylor coefficients from countably many real evaluations to identify the law of every subsequential limit.

## Direct application of Lemma 2.8 in Section 6.4 (2026-12-18)

Lemma 6.6 gives convergence in distribution in $\operatorname{Hol}(\Omega)$ and Lemma 6.2 gives almost sure nonvanishing of $W$. Lemma 2.8 therefore applies to $Y_n$ on each fixed closed disk $K=\overline{D(t,h')}$ with $0<h'<h$. Since $K$ is nonempty, nonvanishing of $Y_n$ on $K$ is exactly the joint event in Theorem 6.1. The minimum modulus and weak convergence estimates are proved in Lemma 2.8.
