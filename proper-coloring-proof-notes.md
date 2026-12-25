# Local zero-freeness at the proper-coloring endpoint

Date: 2026-12-06.
Main source: `section/proper-coloring.tex`.

## Result and scope

For fixed `q>=3` and `0<d<d_cond(q,0)`, the section proves high-probability nonvanishing of `P_G(z)` on a fixed closed disk centered at `t_*=-1/(q-1)`. It also proves that the graph event used for truncation has probability tending to one under the original `G(n,d/n)` law. A rational change of parameter gives a fixed complex activity disk about `0` on which `Z_G(q,zeta)` is nonzero with high probability. Colorability is a consequence of the same event.

The proof uses the variational/free-energy results established in the preceding sections, and proves the new endpoint estimates in the article. It does not assume colorability, a zero-temperature Gibbs distribution on uncolorable graphs, or typicality of the truncation in advance. It does not prove the density boundary `d=d_cond(q,0)`, an exponential unweighted failure bound, or the subsequent interpolation/counting theorem.

## Fixed choices and dependencies

1. Fix `q,d` and a density margin `d<d'<d_cond(q,0)`.
2. Extend the polynomial moment calculation to a complex neighborhood of `t_*`; fix its overlap ball `B` and all uniform profile constants.
3. Establish uniform concentration constants and a uniform edge cap `C_e` for positive anchors `s_epsilon=t_*+epsilon`.
4. Prove real truncation errors with exponent `gamma_epsilon=c_*/(1+log(1/epsilon))^6`.
5. Choose one sufficiently small **fixed** `epsilon>0` paying for the complex comparison, then keep both this anchor and its graph event unchanged while `n` tends to infinity.
6. Use real evaluation points strictly to the right of `t_*` for small-subgraph conditioning and original-law typicality. Only afterwards identify the holomorphic limit at and around `t_*`.

There is no sequence `epsilon_n` and no interchange of a zero-temperature limit with the graph-size limit.

## Threshold and variational bounds

If `s=theta t_*`, let `pi_theta` be the law of `u+theta(mu-u)` under `pi`. All vertex terms at `(s,pi)` equal those at `(t_*,pi_theta)`. With `X=q t_* <mu_1-u,mu_2-u>`, convexity and `E X=0` imply that `E Lambda(1+aX)` is nondecreasing in `a>=0`. Comparing the edge terms at `theta` and `theta^2` gives

`B_{r,s}(pi) <= B_{r,t_*}(pi_theta)`.

Thus every positive-temperature threshold is at least the endpoint threshold. The fixed density margin is valid for every positive anchor; no continuity theorem is needed.

The section proves `d_cond(q,0)<=(q-1)^2` directly by perturbing the uniform message law. To control the Poisson remainder, it first retains only degrees `D<=K`, using nonnegativity of every discarded vertex entropy. At any `r t_*^2>1`, first choose `K` large and then the message perturbation small to obtain positive Bethe value. This yields the strict local stability condition `d t_*^2<1` from the stated strict density assumption.

For the noisy likelihood mean, the exact ratio in the existing variational proof simplifies to

`L_0(s)^2/(4 kappa(s)) = d(q-1)(1+(q-1)s^2) exp(d')/(d'-d)`.

It is bounded above by `d q exp(d')/(d'-d)`, uniformly down to the endpoint. Therefore the observation rate used to test a fixed overlap deviation can be chosen independently of `epsilon`.

The endpoint variational definition was checked against COKPZ18, Theorem 1.2 and Equation (1.7): <https://arxiv.org/pdf/1611.00814>. The new threshold comparison and stability bound are proved in the article rather than imported from that reference.

## Why the polynomial moments extend to the endpoint

The finite-profile logarithm is applied to the graph-averaged factor `1+(d/n)Q`, not to an individual edge weight. These averaged factors stay close to `1`, even when the diagonal entry of `K_{t_*}` is zero. The first moment needs only `Re z<0`; the local pair saddle needs positive real parts of `1-dz`, `1-dz'`, and `1-dzz'`. The forced-subgraph calculation divides only by background factors close to `1`, never by `K_z`.

Consequently the first, central pair, and mixed cycle moments share one fixed endpoint neighborhood and overlap ball. This extension concerns polynomial expectations only and does not create a Gibbs law at the endpoint.

## Explicit rate accounting

Set `L_epsilon=1+log(1/epsilon)`. At the positive anchor,

`k_-=(q-1)epsilon`, `k_+=q/(q-1)-epsilon`.

Each edge edit changes the noisy log likelihood or the log soft-overlap functional by `O(L_epsilon)`. Conditional edge means remain `O(1/n)`, and the total conditional coordinate mean remains `O(n)`. The latent profiles have uniform Gaussian-type bounds. Their first absolute deviations are `O(n^-1/2)` by summing the profile lattice estimate with one additional norm factor.

Coupling latent assignments gives conditional-mean sensitivity `O(n L_epsilon ||p-p'||_1)`. The mean-center correction is therefore `O(L_epsilon sqrt(n))`. For each fixed `epsilon,beta`, this is eventually smaller than a prescribed fraction of `beta n`. Sparse-product concentration then yields

`Pr(|X-E X|>beta n) <= C exp(-c beta^2 n/L_epsilon^2)`.

The two-replica observation test uses shared Poisson locations and independent label noises. Its vertex summands are **three-valued**, so the proof explicitly invokes Freedman's inequality on their exposure martingale: centered increments are bounded by `1` and the total conditional variance is at most `n u exp(-u)`. It does not treat the summands themselves as Bernoulli variables.

The resulting overlap tail has exponent `c_ov/L_epsilon^2`. Choosing `alpha_epsilon=a_0/L_epsilon^2`, the positive-mass Cauchy--Schwarz argument forces the local pair mean of `log R` below `-3 alpha_epsilon n/4`. Applying concentration at deviation `alpha_epsilon n/4` gives exponent `c/L_epsilon^6`.

The three real errors, on the same graph event, are:

- lost single-replica mass;
- lost central pair mass;
- retained noncentral pair mass.

A common weighted edge-count tail controls both lost masses outside `M<=C_e n`. Uniform normalizer bounds and fixed-prefactor absorption give their summed bound `exp(-gamma_epsilon n)`.

## The comparison that reaches zero temperature

At `t = s_epsilon`, Section 5 gives `L_t = (q-1)/((q-1)epsilon) = 1/epsilon`. Its condition `2 L_t h <= 1` forces `h <= epsilon/2`, whereas the endpoint is at distance `epsilon` from the center. This explains why Section 7.3 compares weights on a disk centered at the endpoint itself.

For `|z-t_*|<=epsilon`, the diagonal edge factor obeys

`|K_z(a,a)| <= K_{s_epsilon}(a,a)`.

The off-diagonal ratio is at most

`(b_*+epsilon)/(b_*-epsilon) <= exp(2epsilon)`, where `b_*=q/(q-1)`.

Hence the single and pair configuration comparisons cost only `exp(2epsilon M)` and `exp(4epsilon M)`. Choose the fixed anchor so that

`4epsilon<=1`, `4epsilon C_e <= gamma_epsilon/2`.

This is possible because `epsilon (1+log(1/epsilon))^6 -> 0`.

The resulting estimates control expected suprema of the absolute first and pair truncation errors over the entire endpoint disk. They transfer all needed moments and give local second absolute-moment bounds for the truncated random polynomial.

## Analytic limit and absence of circularity

In Lemma 7.7, small-subgraph conditioning is applied at real `x` in `(t_*,t_*+epsilon)`. Conditioning on the same cycle counts at all these points gives joint limits with the same Poisson variables. We let `n` tend to infinity first and then let the cycle cutoff `L` tend to infinity.

At `x_0=t_*+epsilon/2`, every graph has `P_G(x_0)>0`. The identity `(E_n^*)^c={Y_n^*(x_0)=0}` and strict positivity of `W_*(x_0)` give typicality under the original graph law.

The second moment bound in Proposition 7.6 gives tightness by Corollary 2.6. At `x_m=t_*+epsilon/(m+2)`, continuity recovers `c_0(f)=lim_m f(x_m)`. The recursion in the proof of Lemma 6.6 then recovers the higher Taylor coefficients at `t_*`.

These are measurable functions of the countable evaluation sequence. Taylor polynomials reconstruct the function throughout the centered disk. Thus the entire probability law is identified without having first established a real Gibbs law or an SSC theorem at `t_*` itself.

For `q>=3`, both `d|t_*|^2<1` and `(q-1)|t_*|^3<1`. The compensated logarithmic cycle series therefore converges absolutely uniformly on a neighborhood of the endpoint. Its exponential is nowhere zero. At `q=2`, odd-cycle factors vanish, which explains the restriction.

In Theorem 7.1, Lemma 2.8 applies to the truncated polynomial from Lemma 7.7 on the closed disk of radius `h_* = epsilon/2` centered at `t_*`. Its nonvanishing is equivalent to the joint event that `E_n^*` holds and `P_G` has no zero on this disk. Evaluating at the center gives colorability.

The same event also gives nonvanishing for complex activities. The bound `|zeta| <= (q-1)/2` keeps the normalization factor nonzero and gives `|t(zeta)-t_*| <= 2q|zeta|/(q-1)^2`. The second bound `|zeta| <= h_*(q-1)^2/(2q)` places every image point in the closed disk.

## Corrections to directly used earlier formulas

While checking the inputs, corrected the following formulas in the existing benchmark and concentration sections:

- `v(pi)` is centered at the uniform vector, and the variational penalty is `-kappa v(pi)^2`.
- The entropy first-difference indices and the value `B_{0,t}=0` now match their proofs.
- The noisy Poisson correction uses `E binom(L,2)`, yielding `s^2/2`.
- The noisy log likelihood subtracts `log P_G(t)`, and its bounded-edit constant is allowed to depend on the positive temperature.
- The single-profile exponential has coefficient `+dqt/2` (negative because `t<0`), and the multinomial entropy exponent is `nH(alpha)`.
- The simple-Poisson reference probability is `d/(n+d)`; the graph density ratio and planted normalizer ratio now have consistent orientations.
- Nonnegativity is asserted for the planted expectation of the log likelihood as a relative entropy, rather than pointwise for the log likelihood itself.

The positive-temperature zero-freeness section now points to the endpoint section for its zero-temperature extension. Its theorem and proof otherwise remain unchanged. The local-moment source has not been modified.

## Mathematical review

Three separate read-only reviews checked the threshold and variational margin, the concentration/truncation exponents, and the endpoint moment/analytic transfer. The observation-test wording was strengthened to state its martingale increments and variance explicitly. No blocking issue remained in these reviews. This records mathematical checking relative to the previously established inputs; compilation and page inspection are recorded separately below.

## Root build and PDF validation

- Compiled the root `random-graph-condensation.tex` with the LaTeX plugin helper and the detected TeX Live/latexmk toolchain. The final build succeeded and produced a 52-page PDF (588522 bytes).
- The final log contains no undefined references or citations and no compile errors. The only remaining overfull box is the pre-existing 4.80713pt warning in `section/statistical-physics-benchmark.tex` (now lines 353–358). The new endpoint section introduces no remaining box warning.
- Rendered and visually inspected the contents page (2), the corrected earlier formula pages (6, 7, 12, 15, 16, 21–23), the full endpoint section (43–51), and the bibliography (52). Equations, references, and page breaks are legible and consistent.
- Confirmed that `section/local-moment.tex` is byte-for-byte unchanged. The only change in `section/zero-freeness.tex` is its cross-reference to the newly completed endpoint section.
- Copied the verified PDF and SyncTeX to the project root and verified matching SHA-256 hashes against `output/pdf/`.
- Before-edit snapshots, the build report, extracted PDF text, and page renders are retained in `tmp/proper-coloring-20261206/`.

Compilation and rendering check the document artifacts; the mathematical reviews recorded above separately check the endpoint argument and its explicit dependence on the preceding results.

## Edge averaging at the coloring endpoint (2026-12-18)

For fixed vertex types, the two replicas use the same edge indicator. Averaging the weight $1+Q_{u,v}$ over this indicator gives $1+(d/n)Q_{u,v}$, which equals $1-d/n$ when the edge weight vanishes. Lemma 7.3 now defines the logarithm of the product by summing the individual logarithms normalized at $1$. The uniform $O(n^{-3})$ remainder for each pair gives $O(n^{-1})$ after summation. Prescribing an edge replaces its averaged factor by $(d/n)K_x(a,b)$, so a vanishing edge weight never appears in a denominator.
