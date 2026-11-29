# Relative collar products: a quantitative arbitrary-weight trace estimate

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit only; no production change.

## POME-BT-RELATIVE-COLLAR-ARBITRARY-WEIGHT-TRACE-001

Severity: low. Status: verified conditional deduction, not a printed error.

### Anchors and scope

- docs/sections/classical-products-with-controlled-unbounded-loci--collars-relative-to-the-support-of-the-base-current/index.html, blob 86de377d6e6f17fc1a08a6e789a681ddfaabfac5: 7.31.2 (source 6CBD358C, permanent F6EE68FA9FDA), lines 28–47, and 7.31.3 (source AE90937D, permanent CF64F301AEAF), lines 52–65. 7.31.4 lines 70–77 checked at its hypothesis interface. Earlier partial coverage is retained. New direct coverage of 7.31.3 and the relative zero-extension/mass argument; no whole-section certificate.
- docs/sections/classical-products-with-controlled-unbounded-loci--classical-products-with-compact-unbounded-loci/index.html, blob 65666651048e9ada933a763b7d381766f8b43965: 7.29.1, tag 438B9224299E, lines 11–42 (mass and collar exchange); 7.29.5, tag 8FBB0E4DE397, lines 47–130 (selected recursive construction and limits).
- docs/sections/quantitative-chern-levine-nirenberg-bounds/index.html, blob efb37e29f386268fefb8c17bfd31ab2ef123dc4d: 7.32.2, lines 8–45, comparison of scope. That estimate controls a single potential by its relative collar supremum; the estimate below instead controls an arbitrary additional weight by its base-current integral.
- Lemma 7.31.1, tag FDDB630F0AA9, is used only as the stated fixed-neighborhood smooth-majorant interface. Its finite-cover vanishing-curvature-error regularization proof and upstream dependencies are **deferred-by-user**. No work on them is undertaken. All collar-product inputs remain conditional, not transitively certified.

### Claim

Let T be a closed positive current of bidimension (p,p) near the closure of a relatively compact domain D with smooth strictly PSH exhaustion. Let 1 <= q <= p-1 and let u_1,...,u_q be PSH near the closure of D with
\[
\partial D\cap L(u_j)\cap\operatorname{supp}T=\varnothing .
\]
Let V be PSH near the closure of D, not identically minus infinity on any component used, and locally integrable for the trace of T there. No collar condition on V is required. For every compact K inside D, V is coefficient-integrable for the classical product R_0=P_T(u_1,...,u_q) near K.

More precisely, choose an exhaustion sublevel Omega compactly contained in D and a smaller sublevel Omega_delta containing K and all modified factors' noncollar regions, as in 7.31.2–3. Set psi=rho-c, omega=dd^c psi, and choose the same A>0 for each factor's relative collar modification. Let W be a buffered neighborhood of the closure of Omega compactly contained in D. There are finite constants depending on the collar choices, not on V, such that
\[
\int_K |V| R_0\wedge\omega^{p-q}
\le A^q(\|\chi\|_\infty C_\eta+C_\chi)
\int_W |V| T\wedge\omega^p
\]
for nonpositive V on W. For general V use an upper normalization V-c_0 <=0 on the compact buffer, and add |c_0| times the trace mass on K. Here chi is a nonnegative compactly supported smooth cutoff in Omega equal to -psi near the closure of Omega_delta, eta is a nonnegative cutoff in W equal to one near the closure of Omega, and the constants are any nonnegative bounds satisfying
\[
-C_f\omega\le dd^c f\le C_f\omega,\qquad f=\eta,\chi,
\]
on their respective domains. All integrals are trace integrals, with no arbitrary normalization of dd^c.

### Proof

Use the relative collar construction of 7.31.2 for the factors only, leaving them unchanged near K. Write R for their product with T. On a neighborhood of the support of T in the outer collar R=A^q omega^q wedge T; extension by zero across the complement of the support is legitimate, since the currents vanish locally off that closed support. On K and a neighborhood R=R_0. The mass identity of 7.29.2 applies also with any smooth positive closed (1,1)-form beta wedged with T as base, since the support of beta wedge T is contained in the support of T. In particular
\[
\int_\Omega \beta\wedge R\wedge\omega^{p-q-1}
=A^q\int_\Omega \beta\wedge T\wedge\omega^{p-1}.
\]
This uses q <= p-1, and either the compact-current-difference argument or smooth-factor compatibility and the mass identity in 7.31.2.

First take V smooth and nonpositive on the buffer. By distributional integration by parts with the compact cutoff chi,
\[
\begin{aligned}
\int_{\Omega_\delta}(-V)R\wedge\omega^{p-q}
&=\int_\Omega \chi\,dd^cV\wedge R\wedge\omega^{p-q-1}\\
&\quad-A^q\int_{\Omega\setminus\Omega_\delta}
V\,dd^c\chi\wedge T\wedge\omega^{p-1}.
\end{aligned}
\]
The partition uses Borel sets and does not ignore mass on the level boundary. On that boundary both the fixed collar equality and the identity dd^c chi=-omega hold. No boundary regularity or Stokes theorem on the level set is needed.

The first term is bounded above by
\[
A^q\|\chi\|_\infty \int_\Omega dd^cV\wedge T\wedge\omega^{p-1}
\le A^q\|\chi\|_\infty \int_W\eta\,dd^cV\wedge T\wedge\omega^{p-1}
\le A^q\|\chi\|_\infty C_\eta\int_W(-V)T\wedge\omega^p .
\]
The last inequality is another compact-cutoff integration by parts, using closedness of T and omega and two-sided form comparison. The absolute value of the second term is bounded by A^q C_chi times the same base trace integral. This proves the quantitative estimate for smooth V.

For a general nonpositive V, choose a slightly larger fixed buffer carrying the strict exhaustion and apply only the stated smooth decreasing majorant interface of 7.31.1 (proof deferred). If necessary restrict W and discard an initial segment after a strict negative upper normalization. Then V_k decreases to V on W, with V<=V_k<=0; the base integrals of -V_k are bounded by that of -V. The estimate for each V_k has the same cutoffs and constants. Monotone convergence on the **fixed** positive trace of R yields the claimed bound for V; coefficient domination gives integrability of all coefficients. For a general upper normalization use the triangle inequality and finite trace mass of R. There is no simultaneous variable-measure limit.

### Necessity of some base-weight control and limits

One cannot remove all control on V for an arbitrary base current. In a coordinate ball in a complex n-manifold, n>=p+1 and p>=2, take T=[Z] for the smooth coordinate p-plane Z, take every u_j=|z|^2, and take V=log|z_{p+1}| (locally on the ball). The factors have empty unbounded loci and obey every relative collar assumption. The product R_0 is smooth positive volume in the appropriate degree on Z and has nonzero trace there, while V=-infinity on Z. Hence V is not integrable for R_0. This is a local example with potentials defined near the closed ball; it does not require a noncompact global X in violation of 1.1. The condition V in L^1(trace T) holds automatically for T=1 by ordinary PSH local integrability, recovering 7.31.3 with a quantitative strengthening. No necessity claim for this exact condition when q>0, no assertion for q=p, and no new simultaneous weighted continuity claim for varying base currents or unrestricted V.

Proposed correction: optional generalization after 7.31.3 with explicit base-weight hypothesis and estimate; no change needed to the original statement. 7.31.2 and 7.29.1 are dependencies, not refuted. 7.32.2 remains a distinct estimate; no canonical deduplication proposed. No other affected dependent verified.

## Additional coverage

Read docs/sections/history--positivity-and-hermitian-volume/index.html, blob 1cef99684050a4459b6aea22a2036a440b32155c, all historical paragraphs lines 5–23. Checked distinctions among spectral holomorphic Morse inequalities, transcendental volume subtraction, relative canonical positivity, balanced-cone modification inputs and Hermitian mass bounds at the exposition level only. No underlying external theorem certification; historical attribution retained. Checked the global convention at docs/sections/conventions/index.html, blob ef778e54d8d7413242387e95c52269b3c7d42cae, line 123.

Current TOC reconciliation: 747 distinct section-matrix coordinates; chapter 7 has 33 and chapter 25 has 11, both matching their actual chapter pages exactly. This is a coordinate check, not a whole-project mathematical audit. Historical first visits remain unreconciled.

One new conditional deduction, zero new confirmed printed errors, zero newly demonstrated proof gaps, zero complete upstream certificates. No builds, tests, CI, source edits, tag changes or publication. Demailly approximation, Bergman, weighted L2/OT, multiscale and positivity-loss programmes remain deferred-by-user.
