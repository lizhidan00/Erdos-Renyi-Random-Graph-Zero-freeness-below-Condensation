# Erdős–Rényi local moments: proof revision

Date: 2026-12-06.
Target: `section/local-moment.tex`, `lem:Erdos-Renyi-local-moments`.

## Background and scope

This revision completes the local-moment lemma using the existing finite-profile and prescribed-cycle calculations in `belief-propagation/potts-fptas-below-condensation.tex`, independently rechecking the constants and convergence arguments in the notation of this manuscript. The original local section contained only a first-moment calculation. The new proof handles the first moment, the overlap-restricted second moment, and all fixed mixed cycle factorial moments.

The probability space is explicitly `G ~ G(n,d/n)` with fixed q and d. The assumptions are `q >= 2`, `d > 0`, `-1/(q-1) < t < 0`, and `d t^2 < 1`. All parameter limits are locally uniform in the stated complex neighborhood. The proof itself does not require the earlier planted overlap-concentration result.

## Corrections

- In the overlap definition, replace `tau(v)=1` by `tau(v)=b`.
- In `H_{G,B}(z,z')`, the second replica uses `K_{z'}`, rather than a second copy of `K_z`.
- The constant second-order correction in the first moment is `-(q-1)d^2 z^2/4`, not `-(q-1)^2 d^2 z^2/4`. The uniform-spin average of `(q 1[a=b]-1)^2` is `q-1`.
- Define `a_n(z)=E P_G(z)` for complex arguments, specify the analytic logarithm branches, and justify its eventual nonvanishing on each compact subset before dividing by it.
- State the fixed finite list `k_3,...,k_L`, the convention `(X)_0=1`, and the use of unoriented simple cycles explicitly.

## Proof method and verification points

1. **Finite-profile expansion.** For symmetric Q with constant diagonal D, the logarithm of the edge expectation is
   `dn p^T Q p/2 - dD/2 - d^2 sum(p_u p_v Q_uv^2)/4 + O(1/n)`.
   This holds uniformly over the whole probability simplex and bounded parameter sets. The squares are complex squares, not squared moduli. The omitted diagonal and the Bernoulli second-order correction are both retained.

2. **First moment.** The scaled color profile `Y_n=sqrt(qn)(r-u)` has limiting standard Gaussian law on the zero-sum space. The finite-profile expansion gives a deterministic bound `|W| <= C exp(-c ||Y_n||^2)` on a closed disk in `Re z<0`. This supplies a uniform integrable tail before using the multinomial central limit theorem. The Gaussian integral yields exactly the existing definition of `a(z)`.

3. **Local second moment.** Decompose the pair-profile tangent space into row, column, and interaction directions. The energy eigenvalues are `q^2 z`, `q^2 z'`, `q^2 zz'`, with multiplicities `q-1`, `q-1`, `(q-1)^2`. Strict positivity of the real parts of `1-dz`, `1-dz'`, `1-dzz'` yields a uniform negative entropy-energy quadratic bound on a fixed interior ball B. Stirling's formula and a Gaussian lattice-cell comparison control all fluctuation tails within B. No unrestricted second moment outside B is used.

4. **Gaussian integral.** Retain the exact diagonal and squared-kernel constants. Their product with the three Gaussian determinant factors is `a(z)a(z') exp((q-1)^2 A_d(zz'))`. The cycle series follows from `d|zz'|<1`; the argument does not assume `d|z|<1`.

5. **Cycle moments.** Prescribing finitely many spins shifts the scaled multinomial profile by only `O(n^-1/2)`. Removing finitely many background-edge factors changes the conditional first moment by `o(1)`. For a fixed prescribed graph F with e edges, the result is `(d/n)^e [a(x) Z_F(x)+o(1)]`, with an additive error valid even if the complex polynomial `Z_F` vanishes. Vertex-disjoint cycles give the transfer-matrix trace `1+(q-1)x^ell`. Ordered factorial-moment lists have `(n)_s / product(2 ell)^{k_ell}` embeddings, with no extra factorial divisor. Any intersecting union has at least one more edge than vertex, so all such contributions total `O(1/n)`.

## Boundary limitation

The introductory theorem currently assumes `d <= d_cond(q,w)`. The benchmark section states only `d_cond(q,w) t^2 <= 1`; this implies `d t^2 < 1` when `d < d_cond`, but not automatically when equality holds. At `d t^2=1`, the interaction Hessian degenerates and the asserted finite Gaussian determinant is singular. The revised lemma and its following remark explicitly exclude that boundary. The introductory theorem has not been changed or independently established by this local proof.

## Validation of the first revision

- Separate read-only mathematical reviews checked Steps 1–4 and Step 5; no blocking issue remained. Their sole wording suggestion, explicitly naming the eigenvalues of Q, was incorporated.
- Built the actual root `random-graph-condensation.tex` using the LaTeX compilation skill and the installed TeX Live/latexmk toolchain, both before and after the change. Both builds exited with code 0.
- That revision produced a 32-page PDF. Rendered and visually inspected all six affected pages, 26–31. No new overflow, clipping, or broken references were found.
- The final log has no undefined-reference/citation or LaTeX-error diagnostics. The sole overfull hbox is the same pre-existing 4.80713 pt warning at lines 356–361 of `section/statistical-physics-benchmark.tex`, outside this revision.
- Independent finite-n first-moment check: exact multinomial summation with `q=3`, `d=4`, `z=-0.25+0.04i` gives absolute errors from the stated limit of 0.0058912, 0.0029398, 0.0014686, and 0.0007340 for n=40,80,160,320. This is a numerical consistency check, not a substitute for the proof.
- Build reports, the original local source, the original PDF, and numerical-check data are retained under `tmp/local-moment-20261206/`. The compiled deliverable is under `output/pdf/`; the root PDF and SyncTeX copy have been synchronized to that build.


## Fixed graph truncation extension (2026-12-06)

The extension appends three subsections after the existing local-moment proof. The earlier lemma and its proof are preserved exactly.

### Inputs and scope

The local two-replica concentration lemma uses the finite-temperature condition `k_-=1+(q-1)t>0`, `dt^2<1`, the proved local profile estimate, and the existing sparse-product concentration lemma. The graph truncation then additionally uses `lem:strong-overlap-tail`; in the manuscript this is invoked for `0<w<1` and `d<d_cond(q,w)`. The upstream variational and ensemble-transfer arguments are inputs to this extension, not independently re-established here.

### Construction and supporting results

- Write `B={rho in Delta_(q^2): ||rho-rho0||_F<r_B}` and use the **relative complement in the simplex**. The soft penalty is `psi_B(rho)=max{r_B-||rho-rho0||_F,0}`. This avoids the erroneous ambient-space distance, which would vanish identically for a subset of the simplex's affine hyperplane.
- Define `R_G=E_(mu_G,t^2) exp(-n psi_B(rho))`. It satisfies `exp(-r_B n)<=R_G<=1` and `P_G(t)^2-H_(G,B)(t,t)<=R_G P_G(t)^2` on every graph.
- Define the exact local two-replica joint law and its graph marginal with density `H_(G,B)(t,t)/b_(n,B)` relative to the original graph law. Conditional edge independence is asserted only after specifying both full latent spin assignments.
- Prove exponential concentration of `log R_G` under that local law. The proof includes latent-profile concentration, edge sensitivity `L=2 log(k_+/k_-)`, common-uniform coupling of graphs after recoloring latent pair types, the conditional-mean Lipschitz estimate, and the passage from a rounded uniform center to the actual mean.
- Use `K_e=d k_+^2` for the conditional expected-edge bound under both planted laws. The weighted tail is
  `E_nu[exp(s M) 1{M>Cn}] <= exp([K_e(exp(s+1)-1)-C]n)`.
  Choosing `C_e=K_e(exp(2)-1)+2` makes this at most `exp(-2n)` simultaneously for `0<=s<=1`.

### The three errors and their rates

Let `c_ov` be the previously proved overlap-tail exponent at radius `r_B/2`, set `alpha=min{r_B/2,c_ov,1}/4`, and define

`T_n={R_G<=exp(-alpha n)}`,

`E_n^0={R_G<=exp(-alpha n/2)}`,

`E_n=E_n^0 intersect {M<=C_e n}`.

The single-replica planted tail gives `Q_(n,t)(T_n^c)<=exp(-2 alpha n)`. Cauchy–Schwarz under the original graph law gives a fixed positive lower bound for `Q_(n,B)(T_n)`. This does not assume any unrestricted second-moment bound or any prior typicality of `E_n` under the original law.

Concentration of `log R_G` first places its local-pair mean below `-3 alpha n/4`, and then makes `Q_(n,B)((E_n^0)^c)` exponentially small. If `c_pair` is its exponent at deviation `alpha n/4`, the three real errors before the edge cap have rates:

| Error | Bound |
| --- | --- |
| Lost single mass | `a_n(t) exp(-2 alpha n)` |
| Lost local-pair mass | `b_(n,B) exp(-c_pair n)` |
| Retained noncentral-pair mass | `2 b_(n,B) exp(-alpha n/2)` |

The edge cap adds only `O(exp(-2n))`. With `gamma=min{alpha,c_pair,1}/4`, their sum is at most `exp(-gamma n)` for sufficiently large n.

### Fixed complex disk and consequences

Set `L_t=(q-1)/k_-`. Choose the disk radius h **after** fixing the real event and edge cap, with `D_h` inside the local-moment disk, `2L_t h<=1`, and `2L_t h C_e<=gamma/2`. Termwise comparison gives `|K_z|<=exp(L_t|z-t|)K_t`.

For `Y_n(z)=P_G(z)1{E_n}`, the proof establishes the stronger absolute estimates

`E sup_(z in D_h) |P_G(z)-Y_n(z)| = O(exp(-gamma n/2))`,

`E sup_(z,z' in D_h) |Y_n(z)Y_n(z')-H_(G,B)(z,z')| = O(exp(-gamma n/2))`.

The noncentral term always lies below the edge cap. Only the single or local-pair mass is needed above the cap, controlled by the exponentially weighted edge-count tail. There is no appeal to an unrestricted second moment outside the cap and no reliance on complex cancellation.

The graph event is independent of z, so each `Y_n` remains a polynomial. The proof transfers the first moment, restricted-pair moment, and every fixed mixed cycle factorial moment; the latter follows because the fixed cycle product is bounded by `n^s`. Conjugation gives a uniform second absolute moment on the disk.

### Precise limitation on graph probability

The results control lost **weighted mass**. At this stage Cauchy–Schwarz directly gives only

`liminf P_n(E_n) >= a(t)^2/b_B(t) = exp(-sum_(ell>=3) mu_ell delta_ell(t)^2) > 0`.

They do not yet prove `P_n(E_n)->1`. A later small-subgraph-conditioning argument showing `Y_n(t)` converges to an almost surely positive variable suffices for that step, since `E_n^c={Y_n(t)=0}`. This distinction is stated in the manuscript, and no high-probability assertion is used circularly in the truncation proof.

### Mathematical review

Three separate read-only reviews checked the local-pair concentration, the real/complex error budgets and moment transfer, and the entire dependency chain. No substantive mathematical issue remained. In particular, the reviews verified the relative complement, full-assignment conditioning, the improved edge-sensitivity constant, the Cauchy–Schwarz seed, and the distinction between weighted mass and original-law probability.

### Build and rendering validation of the extension

- The actual root `random-graph-condensation.tex` compiles successfully with the LaTeX compilation skill using TeX Live/latexmk (exit code 0). The final PDF has 38 pages.
- Rendered and visually inspected the updated contents page and pages 31–37, including all new proof material on pages 31–36. No new clipping, overfull formulas, or broken references were found.
- The final log has no undefined-reference/citation diagnostics or LaTeX errors. Its sole overfull hbox is the pre-existing 4.80713 pt warning at lines 356–361 of `section/statistical-physics-benchmark.tex`, already present before the changes.
- A source-prefix check confirms that the preceding 320-line local-moment section was preserved exactly. New results are Lemma 5.3, Lemma 5.4, Proposition 5.5, Corollary 5.6, and Remark 5.7.
- The final root PDF and SyncTeX files match the verified files under `output/pdf/` byte for byte. Before-edit snapshots, the build report, and rendered checks are under `tmp/fixed-truncation-20261206/`.
