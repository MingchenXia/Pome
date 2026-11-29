# Monotone model nets and locally uniform envelope-system volume limits

Date: 2026-11-29. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: 026dc1ff1258f6f7d7da099dd997fca74c1206ce.

## Scope and anchors

Integrated reading edition: docs/sections/volumes-under-bounded-mass--monotone-limits/index.html, blob 2aa812a8962e7108459c80492c893c0c64a70b6d. Read lines 7–243 and 274–336, including the sequential arguments, corrected-background construction, recovery argument and endpoint qualification. The trace corollary (lines 243–273, source DB7EBA57 / permanent 293D12D027CC) uses analytic approximants and is not reopened. Recovery's uniform exponential-integrability and valuative inputs at lines 320–330 are retained as conditional inputs, not newly verified. No Demailly approximation, regularization, Bergman, weighted L2, OT, atlas or positivity-loss programme was resumed.

Selected repeat: docs/sections/the-envelope-operators--p-envelopes--rooftop-operator-and-the-definition-of-the-p-envelope/index.html, blob 97681f31628eb362950837daaadde67d10507a2f, lines 7–159, including the definition and bounded gauge/obstacle comparisons. The rest of that section is not reviewed here.

Premise interfaces read at docs/tag/D7019DA65027/index.html (13.17.1, source 6412693D), docs/tag/1C00C4C5A656/index.html (13.17.2, source A9C88774), docs/tag/169DBA6BAF3B/index.html (13.18.3, source 0442EA52), docs/tag/CB29AE1DFDA3/index.html (13.19.5, source 66EB0216), and docs/tag/F4C607C7C503/index.html (13.20.6, source 95AB9149); their printed mathematical statements and proof bodies were read, not all transitive dependencies.

Freshly checked AGENTS.md and documentation/proof-expansions.md on main, LATEST.md, README.md, LEDGER.md and SECTION_MATRIX.md on the audit head. The matrix has 747 distinct coordinates; its chapter 13 coordinates agree exactly with the 32 section links of docs/chapters/non-pluripolar-mass/index.html. No first-ever visit claim.

## POME-MODEL-VOLUME-DIRECTED-NET-001

Severity: low. Status: verified conditional deduction, not a false printed theorem or a demonstrated gap.

Anchors: Theorem 13.21.1, source 3DA9EA38 / permanent 453D4DA50352, lines 10–78; Theorem 13.21.2, source 1220EC31 / permanent BE27C58EE55B, lines 82–198; Proposition 13.21.3, source 1500C241 / permanent EE58E71478F6, lines 203–223.

Retain the compact complex manifold, big background, bounded-mass and all other standing assumptions of the printed statements. Their conclusions extend to arbitrary directed monotone nets, with the following precise interpretations. A decreasing background net of smooth real (1,1)-forms converges uniformly to theta from above. The decreasing potential limits are pointwise and are assumed to belong to PSH in the limiting background. For increasing potentials the limit is the upper-semicontinuous regularization of the pointwise supremum, as in the printed theorem.

**Countable selection, not a cofinality hypothesis.** For a decreasing family of upper-semicontinuous functions f_i on a second-countable space, put f=inf_i f_i. For each rational r the open set {f<r} is the union of {f_i<r}. It is Lindelof, so countably many of these open sets cover it. Collecting the indices for all rational r yields a countable collection with exactly the same pointwise infimum. This includes the value minus infinity. For an increasing family, choose a countable set of indices preserving the supremum over each element of a countable open basis, using rational thresholds (also allowing an infinite supremum); the neighborhood formula for upper regularization then gives the same regularized supremum. These selections do not say that the index set has a countable cofinal subset.

Choose successive indices j_k dominating the first k selected indices and j_(k-1). If a decreasing background converges uniformly, include one additional index per k after which the uniform error is at most 1/k. If a monotone finite scalar family is to have its infimum or supremum preserved as well, include indices approaching that extremum to within 1/k. Finitely many simultaneous function families and scalars can be handled in the same construction. The resulting increasing sequence of indices has the specified extremal limits.

**Increasing case (13.21.1).** Apply the selection to u_i, then apply the printed sequential theorem to u_(j_k). Write p_i=P_theta[u_i], p=P_theta[u]. Monotonicity gives p_(j_k)<=p_i<=p for i>=j_k. Hence the upper-regularized supremum of p_i equals p, and the capacity of the difference exceeding any fixed epsilon is at most that of the corresponding difference for p_(j_k). Differences on the common pole set can be ignored in capacity. This proves capacity convergence of the original net. Both volumes are bounded above by the corresponding volumes of u, and the sequential limits attain those bounds. Thus the original monotone scalar nets converge to those same limits. On a fixed compact smooth modification, Lelong differences are nonnegative in the direction nu(u_i)-nu(u), and are bounded pointwise by the differences for u_(j_k) for i>=j_k. Uniform Lelong convergence follows from the printed theorem. Positivity of the limiting lower volume is unchanged.

**Decreasing models (13.21.2).** Select a sequence preserving the pointwise infimum of q_i and the uniform background limit. Apply 13.21.2 to the selected sequence (discard an initial part if necessary). It proves the fixed-point property and lower-volume identity including zero limit. The entire net of lower volumes is decreasing and bounded below by the volume of q by 13.17.1, so the sequential limit squeezes the whole net. If the limiting lower volume is positive the same argument applies to the upper volumes, and Lelong differences now lie between zero and nu(q)-nu(q_(j_k)) for i>=j_k. Uniform convergence on any fixed modification follows. No uniformity over the collection of all modifications is asserted.

**Arbitrary decreasing potentials (13.21.3).** Require positive lower volume of u, as printed. The ordinary envelopes p_i=P_(theta_i)[u_i] decrease by background/potential monotonicity, dominate p=P_theta[u] (normalize u_i by a common constant on one tail), and their infimum q is theta-psh by the selected decreasing sequence and uniform convergence of the backgrounds. Select a single sequence preserving the pointwise infima of both u_i and p_i, the background limit, and the infimum of the upper-volume scalar net of u_i. The scalar is finite on an initial tail by bounded mass. Apply 13.21.3 to this sequence: q=p iff that scalar infimum equals upper-vol_theta(u). This proves the equivalence for the original net, not merely the chosen sequence. Under the equivalent conditions, lower-volume convergence and uniform Lelong convergence on a fixed modification again follow from the sequential theorem and monotone squeezing.

The positive-lower-volume conditions and background ordering are not removed. No sequential compactness of an arbitrary index space, nor commutation of an arbitrary uncountable union of pluripolar exceptional sets, is used. The example of finite subsets of an uncountable set ordered by inclusion shows why a countable cofinality assertion would be false; the selection merely preserves the particular extrema used here.

Proposed addition: a short net corollary following 13.21.3, or a separately reviewable note. Affected interfaces: 13.21.4 fixed-potential perturbations, 13.21.7 envelope-system recovery, and any subsequent argument replacing sequences by directed limits. No existing result or tag is changed.

## POME-ENVELOPE-SYSTEM-LOCAL-UNIFORM-VOLUME-001

Severity: low. Status: verified conditional deduction, not a false printed theorem or demonstrated gap.

Anchor: Theorem 13.21.7, source A62EB312 / permanent 9EA752566EF2, lines 282–336; in particular the lower-volume estimate at 298–306 and the pointwise convergence conclusion at 307–319. Keep the exact hypotheses of the theorem, including ell=lower-vol_theta(Gamma_a)>0, a<c, and all its standing assumptions. Write Gamma_j(t)=Gamma^(h/j)_t and Gamma(t)=R(Gamma system)_t. Let W_j(t) and W(t) denote either lower or upper volume in the respective backgrounds. Fix a<=b<c. Choose a common Hermitian form Omega>=theta+h, with K=v_+(Omega)<infinity. All these volumes are between 0 and K by 13.17.1 and bounded mass.

For any a<=s<t<c choose r with t<r<c. Concavity gives
Gamma_j(t) >= lambda Gamma_j(s)+(1-lambda)Gamma_j(r), lambda=(r-t)/(r-s).
By homogeneity, addition (13.17.2), and monotonicity (13.17.1), W_j(t)>=lambda^n W_j(s). The same inequality holds for the limiting curve. Let r increase to c in the scalar coefficient only; no endpoint slice is introduced. Since the curves decrease in t, for W equal to either W_j or the limit,
\[
 ((c-t)/(c-s))^n W(s) \le W(t) \le W(s).
\]
In particular, by taking s=a, the lower volume of Gamma(t) is at least ell*((c-t)/(c-a))^n. This is an explicit stronger version of the printed intermediate-r bound, not a positive bound uniform up to c.

For a<=s<t<=b, the elementary inequality 1-(1-x)^n<=nx for 0<=x<=1 yields
\[
 0\le W(s)-W(t) \le \frac{nK}{c-b}(t-s).
\]
Thus all W_j and W are Lipschitz with the same constant. Pointwise decreasing convergence from 13.21.7 implies uniform convergence on [a,b]: use a finite mesh of diameter at most epsilon/(3L) when L=nK/(c-b)>0, choose j sufficiently large at its finitely many nodes, and use the two Lipschitz bounds. The constant-left-part condition extends this uniform convergence to the entire half-line t<=b.

Now put delta_b=ell*((c-b)/(c-a))^n>0 and let E_j be the supremum over t<=b of upper-vol_(theta+h/j)(Gamma_j(t))-upper-vol_theta(Gamma(t)). It is nonnegative and tends to zero by the uniform volume statement. For t<=b the lower volume of Gamma_j(t) is at least delta_b. The deficit used in 13.18.3 is
\[
 0\le D_j(t)=\overline{\mathrm{vol}}_{\theta+h/j}(\Gamma_j(t))-
 \overline{\mathrm{vol}}_{\theta+h/j}(\Gamma(t))\le E_j
\]
by background monotonicity. The Lelong bound C_pi in 13.18.3 can be chosen using pi^*(theta+h), as in 13.21.2 Step 4, for every j and t. Consequently
\[
 \sup_{t\le b,\ z\in Z}|\nu(\Gamma_j(t)\circ\pi,z)-\nu(\Gamma(t)\circ\pi,z)|
 \le C_\pi\min(1,(E_j/\delta_b)^{1/n})\longrightarrow0.
\]
The estimate concerns each fixed smooth compact modification pi:Z->X. It does not assert uniformity as b tends to c, over all modifications, or a numerical rate in j. The recovery of multiplier ideals still uses the exact printed valuative premises; this argument does not reprove them or any excluded regularization result.

Proposed addition: a compact-parameter uniformity corollary immediately after 13.21.7, useful for integration in the parameter and comparing finite-time segments of envelope systems. Keep endpoint caveats and all permanent tags. No production edits.

## Review outcome

The nonexcluded parts of the sequential proof at 13.21.2 Steps 1–4 and 13.21.3–4 were followed directly: the initial lower-volume positivity argument precedes the use of a strict barrier, the varying-background correction uses c_j=d/(d+epsilon_j), and the fixed-potential perturbation bound is used only after controlling the corresponding upper-volume limit. No new confirmed false statement or demonstrated proof gap was established. The trace approximation and any excluded upstream proof remain deferred-by-user, not certified. Two conditional deductions; no whole-section certificate, no complete upstream certificate. No project tests, build, formalization, CI, publication or source/registry/tag changes were run.
