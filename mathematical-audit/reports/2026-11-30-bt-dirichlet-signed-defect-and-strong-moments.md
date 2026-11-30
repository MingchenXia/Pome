# Local Dirichlet comparison with signed measure defects, and strong subcritical moment convergence

Date: 2026-11-30. Main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: 1715edb77a105f910a887edc230edcfc84d5e085. Audit-only proposal; neither finding is a false printed theorem. Both are low severity / verified conditional deductions, with no full upstream proof-chain certificate.

## Scope and anchors

- Integrated reading edition: docs/sections/bedford-taylor-products-and-local-capacity--local-energy-moments/index.html, blob e619f7aa95f80ce11aa676193b054db3180e59d4. Newly directly read physical lines 543–704 (bounded subsolution and limiting equation); Lemma 7.11.27, source CA871C5F, permanent A2369B2DB317, lines 557–606; Corollary 7.11.29, source 18C76092, permanent 25E0E9371996, lines 611–618; Theorem 7.11.30, source 426B9EFB, permanent 6C02DFB33B7C, lines 623–696. Selected repeat lines 7–105 and 180–245 (7.11.2 and 7.11.9). Existing coverage of the intervening convergence and subsequent mixed-energy passages is retained, not re-certified.
- Internal premise interfaces: docs/sections/bedford-taylor-products-and-local-capacity--bounded-potentials-and-recursive-products/index.html, blob 18bd2395f3b76941b2c677079c09eb6accc5a9cb, Proposition 7.2.2 permanent D9911E035563, lines 30–51 (positive additive homogeneous products). docs/sections/bedford-taylor-products-and-local-capacity--decreasing-continuity-and-symmetry/index.html, blob 96a9e39e85fab5774ebdac0c6d9d006338a4e42c, 7.3.7 symmetry interface lines 138,148 and 7.3.11 permanent D0AF90DDC7A5, lines 304–320. docs/sections/bedford-taylor-products-and-local-capacity--quasi-continuity-and-convergence-in-capacity/index.html, blob 464778b7ca6f1a456e36b24ecb4a0c93ab6948d3, Definition 7.5.1 and Lemma 7.5.3 statements lines 11 and 45. Downstream use: docs/sections/bedford-taylor-products-and-local-capacity--mixed-products-for-a-common-measure/index.html, blob e33955e433d3d863f053dc34ed3ed38b3397671f, lines 37–57, compactly supported exhaustion and common grids.

## POME-BT-DIRICHLET-SIGNED-DEFECT-001

Status: verified conditional deduction (low). Anchor: Theorem 7.11.30, lines 623–629 and maximal-subsolution proof 687–695.

Let B be a ball in C^n, n>=1. Call a positive finite measure admissible if it has compact support in B and is dominated by the Monge–Ampere measure of a bounded PSH function on B. For admissible eta write U_eta for the unique bounded zero-boundary solution of MA(U_eta)=eta provided by 7.11.30. It is nonpositive and is the largest bounded PSH subsolution with nonpositive upper boundary limits. Zero has solution zero.

For two admissible measures mu,nu, let sigma=(mu-nu)_+ and tau=(nu-mu)_+ be the positive and negative Jordan defects of mu-nu. They are admissible, because sigma<=mu and tau<=nu. Their supports are in the compact union of the input supports. No absolute continuity or common carrier hypothesis is needed for the following exact signed comparison:
\[
U_\sigma \le U_\mu-U_\nu \le -U_\tau .
\tag{A}
\]
Indeed, the bounded PSH function U_nu+U_sigma has zero boundary values. By 7.2.2 and 7.3.7, expansion of its Bedford–Taylor product gives MA(U_nu+U_sigma)>=nu+sigma>=mu; all mixed terms are positive (also in dimension one, when no mixed terms occur). The maximal-subsolution characterization gives U_mu>=U_nu+U_sigma. Interchanging mu and nu gives the other bound. Both inequalities are pointwise, not just almost everywhere.

For any admissible lambda and nonnegative numbers a,b, assume sigma<=a lambda and tau<=b lambda. Monotonicity from the same characterization and homogeneity/uniqueness U_(c lambda)=c^(1/n) U_lambda (including c=0) imply
\[
a^{1/n}U_\lambda \le U_\mu-U_\nu\le -b^{1/n}U_\lambda .
\tag{B}
\]
Consequently if |mu-nu|<=epsilon lambda, then
\[
\|U_\mu-U_\nu\|_\infty\le \epsilon^{1/n}\|U_\lambda\|_\infty.
\tag{C}
\]
In particular, if mu=f lambda and nu=g lambda for bounded nonnegative measurable f,g, this gives a uniform stability modulus with epsilon=ess sup_lambda |f-g|, including densities vanishing on sets of positive measure. Each measure is admissible by scaling the bounded subsolution. For nonzero lambda, equality in (C) is attained by mu=epsilon lambda, nu=0; hence coefficient one and exponent 1/n are sharp for this class of density bounds as epsilon decreases to zero. This is not a bound in total variation mass alone.

Proposed addition: a corollary after 7.11.30 with (A)–(C). Keep all existing assumptions, proof and tags. The compact-exhaustion construction in 7.12, lines 37–57, is a direct downstream user of 7.11.30 and could use (A) whenever the omitted measure has its own admissible solution. No claim of a uniform exhaustion rate or of an admissible solution for an arbitrary noncompactly supported remainder.

## POME-BT-FIXED-CARRIER-STRONG-SUBCRITICAL-MOMENTS-001

Status: verified conditional deduction (low), not a gap in 7.11.29. Anchor: lines 611–618, with 7.11.2 (lines 26–40) and 7.11.9 (lines 186–194).

Under exactly the compactness and fixed finite carrier hypothesis of 7.11.29, replace its energy assumption by sup_j e_p(phi_j)=E<infinity for any fixed p>=1. The PSH representative u of the L1_loc limit is assumed as in the corollary. Write x_j=-phi_j>=0, x=-u>=0 (possibly infinite on poles), N=n+p, M=osc_B w, K=2^(n+p)(n+1)! M^n E. Equation 7.11.3 gives for each t>0
\[
\nu(x_j>t)\le Kt^{-N}.
\tag{D}
\]
If K=0 the positive tails are zero, with the same conclusion below. For a fixed T>0, truncations min(x_j,T) converge in L1(nu) to min(x,T): the corresponding negative truncations are bounded PSH, converge in L1_loc by the Lipschitz property of max, and 7.11.9 applies to the dominated measure. The limit is nonpositive by the PSH representative uniqueness.

For t>0, choose T>t. For 0<s<t, the set {x>t} is contained in the union of {x_j>s} and { |min(x_j,T)-min(x,T)|>=(t-s)}. Chebyshev and (D) imply nu(x>t)<=Ks^(-N); let s increase to t. Thus (D) holds also for x, which in particular is finite nu-almost everywhere. No exchange of the truncation and approximation limits is needed. For any real 0<q<N, the layer-cake identity with a threshold yields, uniformly for y=x_j or x,
\[
\int_{\{y>T\}} y^q\,d\nu
=T^q\nu(y>T)+q\int_T^\infty t^{q-1}\nu(y>t)\,dt
\le \frac{N}{N-q}K T^{q-N}.
\tag{E}
\]
For the bounded truncations, L1 convergence implies convergence of the integral of their absolute difference to the power q (use the uniform bound for q>=1, and Jensen for 0<q<1, or convergence in measure and boundedness). The pointwise decomposition of x_j-x into the two truncation errors and the truncated difference, followed by |a+b+c|^q<=max(1,3^(q-1))(|a|^q+|b|^q+|c|^q), and (E), gives
\[
u\in L^q(\nu),\qquad \int_B|\varphi_j-u|^q\,d\nu\longrightarrow0
\quad (0<q<n+p).
\tag{F}
\]
In particular the original p=2 hypothesis implies strong L2 convergence, not just membership of the limit in L2 and strong L1 convergence. It also gives convergence for every q<n+2. This is a convergence statement distinct from the previously recorded POME-BT-SUBSOLUTION-MOMENT-SPECTRUM-001 (2026-11-21), which is a uniform moment estimate on individual E0 functions. That estimate is not recounted as a new finding. No strong endpoint q=n+p claim is made.

Proposed addition: strengthen the conclusion in 7.11.29 or add the above corollary. 7.11.30 Step 2 (lines 653,665) needs only L1(nu_epsilon), so its proof remains valid unchanged. No varying-carrier strong moment claim is made.

## Other direct checks and remaining limits

For 7.11.27, the upper bound on the limiting measure is needed only on open exceptional sets: the weak convergence lower bound on open sets passes the monotone modulus as printed, with no assumption of right continuity of that modulus. The compactly supported continuous extension of the bounded fixed weight is valid by 7.5.3. The two continuous ramps at lines 593–605 correctly give the lower open and upper closed level bounds; without the null-level hypothesis one must retain those distinct bounds. The proof works for directed nets as well since it uses eventual inequalities, fixed cutoffs and scalar limits, not subsequence compactness. This observation is not counted as an additional finding.

For 7.11.30, the barrier W=max(w0,A rho) is exactly w0 in an open neighborhood of the carrier and A rho on a boundary collar; its strict perturbation has finite mass and the positive determinant term has coefficient epsilon^n. The exceptional levels are countable for the finite sum of the two measures. The truncation threshold in line 657 preserves both the strict and equality sets needed for Lemma 7.11.27. The comparison signs in Steps 3 and 4 are consistent, and an almost-everywhere order between PSH representatives becomes a pointwise order by uniqueness. The last subsequence argument is used for the stated sequence of canonical approximants only; no net compactness claim is inferred.

Uncertified upstream premises include the bounded-density Dirichlet solver, weighted Bedford–Taylor convergence, Błocki's tail estimate and canonical cube-average bounds, as well as the complete mixed-product proof in 7.12. All user-excluded Demailly approximation/regularization and its dedicated Bergman/L2/OT/multiscale/positivity-loss programme remain deferred-by-user; nothing in this local bounded-potential audit reopens them. No source, registry, permanent tag, main, CI or publication changes; no tests or builds run.

Accounting: newly direct lines 543–704 of 7.11; selected repeat and premise interfaces as above. No new whole-section or historic-first-visit assertion, no new confirmed theorem error or demonstrated gap, two conditional deductions, zero full upstream certificates.
