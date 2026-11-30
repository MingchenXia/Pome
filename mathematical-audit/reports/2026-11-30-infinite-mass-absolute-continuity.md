# Exact density and finite-level total variation for the infinite-mass series

Date: 2026-11-30. Main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit only.

## Finding POME-INFINITE-MASS-SERIES-EXACT-DENSITY-001

Low / verified conditional deduction; not a false printed theorem. The inequality of Proposition 13.14.21 (source non-kahler-pluripotential-theory:85E051EB, permanent D889AEAF2866) is correct, but equality holds for its particular constructed series, even when the total mass is infinite. No assertion of absolute continuity for arbitrary integrable-coefficient currents is made.

Source: docs/sections/non-pluripolar-monge-ampere-measures/index.html, blob 5d0f652ffaaaef81cf74d1786082e429f71b3b89. Anchors: Theorem 13.14.18 (F56A8389/AEE72111FEDA), lines 280–338; Proposition 13.14.21, lines 371–441; Corollary 13.14.22 (0A5C17B4/1D7A78F6BD02), lines 444–470. Fixed-level measure identity 13.14.3 (059FFA20/99C7ACBB2589), lines 62–89; weighted bounded-product continuity argument in 13.14.8 (F1DA4E83/64174941A7D1), lines 139–160.

### Claim

Retain the hypotheses and series of 13.14.18 and 13.14.21 on compact X, in particular smooth normalized nonpositive omega-PSH functions u_j, positive weights a_j=2^{-j}, partial potentials U_N, their decreasing limit U, and T=omega+dd^c U. Write S_N=sum_{j<=N} a_j(omega+dd^c u_j), delta_N=2^{-N}, T_N=S_N+delta_N omega. For every smooth semipositive form B (not necessarily closed),

\[
\mathrm{MA}^{\mathrm{ext}}_{\omega+B}(U)=\det_\gamma(T+B)\,\gamma^n.
\]

Moreover on every fixed D_t={U>-t}, t>0,

\[
\|\mathbf1_{D_t}((T_N+B)^n-\mathrm{MA}^{\mathrm{ext}}_{\omega+B}(U))\|_{\mathrm{TV}}\longrightarrow0 .
\]

The restrictions are finite measures; this is NOT a global finite-TV assertion.

### Proof

1. By the printed trace argument S_N increases in matrix order to T almost everywhere and T has integrable coefficients. Reuse the fixed-level tail construction at lines 413–434: V_N=U-U_N<=0 and delta_N omega+dd^c V_N>=0. The bounded function W=U_N+max(V_N,-t) equals U on D_t, as does max(U,-t). The form/current with background omega+B and potential W is S_N+B plus a positive bounded-potential current. Plurifine locality and positivity therefore give

\[
\mathbf1_{D_t}(S_N+B)^n\le \mathbf1_{D_t}\mathrm{MA}^{\mathrm{ext}}_{\omega+B}(U).
\]

Let N increase. Matrix determinant monotonicity and monotone convergence on every Borel subset of D_t give the same inequality for the pointwise determinant of T+B. In particular, replacing B by B+omega shows that det_gamma(T+B+omega) is integrable on D_t: its integral is bounded by the finite fixed-level mass of MA_ext with background 2omega+B (13.14.3). This step is essential; no global integrability of a determinant is assumed.

2. Since 0<=S_N<=T a.e. and 0<=delta_N<=1, we have 0<=T_N+B<=T+B+omega a.e. Also T_N+B tends pointwise a.e. to T+B. Dominated convergence on D_t thus gives L1 convergence of their determinants there. It remains to identify the limit with the *entire* extended measure rather than only a lower bound.

3. For any t>0 let h_t(x)=min(1,max(0,(U(x)+t)/t)), with value zero at poles. This bounded quasi-continuous weight is positive exactly on D_t; it is a continuous function of max(U,-t). Put v_N=max(U_N,-t), v=max(U,-t). The v_N decrease to v and are uniformly bounded omega-PSH, hence converge in capacity by bounded monotone capacity convergence. For any continuous test f, bounded weighted product continuity gives

\[
\int f h_t(\omega+B+dd^c v_N)^n\to
\int f h_t(\omega+B+dd^c v)^n.
\]

Precisely, choose a constant C with omega+B<=C omega, use the finite mixed expansion and the uniform capacity estimate in 5.29.16 (3894071E/F56E1BEB2997); the fixed quasi-continuous weight f h_t is continuously approximable outside open sets of arbitrarily small capacity as in 13.14.8. This does not assume the indicator of D_t is continuous or quasi-continuous. Since U_N>=U, on D_t one has U_N>-t, so the left product equals (T_N+B)^n there by locality. The right product on D_t is the extended measure. Outside D_t the weight vanishes. Step 2 gives the same limit as the integral of f h_t det_gamma(T+B) gamma^n. The two finite weighted measures are equal by continuous tests; dividing by the positive weight on D_t (or restricting to {h_t>=1/k} and taking k to infinity) identifies their unweighted restrictions. Exhaust X minus the pole set by D_t; neither measure charges the pole set. This proves the asserted equality, and Step 2 now gives the full finite-level TV claim.

4. A consequence is exact equality for all lower mixed powers with a fixed smooth Hermitian form eta: on D_t expand the proved identity with B=s eta, s>=0. Both polynomials of measures on D_t have finite coefficients (positive coefficients are bounded by the value at s=1). Testing on arbitrary Borel subsets and comparing coefficients gives

\[
\mathbf1_{D_t}\langle T^k\rangle\wedge\eta^{n-k}
=\mathbf1_{D_t}(T_{\rm matrix}^k\wedge\eta^{n-k}),\qquad 1\le k\le n.
\]

Here the right-hand wedge means the pointwise measurable matrix polynomial, not a product of arbitrary distributional coefficients. Exhaustion gives equality globally as extended positive measures. The original k=n case is therefore entirely absolutely continuous in the measure-theoretic sense (sigma-finite, but not locally finite everywhere); no residual singular measure is present.

### Dependencies and scope

The proof is conditional on the actual infinite-mass construction, Gauduchon trace identity, bounded locality/multilinearity (5.28.2, source 890BD62D/permanent 3EDAB69A7289), bounded decreasing capacity convergence, and weighted continuity and capacity bound as above. The smooth-supremum equality in 13.14.15 cites 5.32.1, which is deferred-by-user: it is not re-proved or certified. The argument starts from the smooth series once supplied. The all-exponential-integrability construction in 13.14.18 is retained; the new argument does not need it. Corollary 13.14.22 inherits exact absolute continuity by scaling the background and adding (1-epsilon)omega. Corollary 13.14.23 does not require changes.

Direct review: 13.14 nonexcluded mathematical lines 7–242 and 247–514 (the approximation proof at lines 243–246 is omitted; no whole-section certificate). This includes finite-level positivity, locality, contact inequality, weighted lower semicontinuity, density/trace inequalities, metric-independence algebra, infinite-mass series, and prescribed smooth mass interpolation. The previously visited definition lines 223–231 are repeat context. Selected premise checks: 5.29.16, docs/sections/plurisubharmonic-functions-and-singularities--hermitian-capacity/index.html, blob 77a9098e9bb922425d11c5b04d8927a3997ad44e, lines 316–335; 5.28.2 statement and proof excerpt in docs/tag/3EDAB69A7289/index.html, blob 27c1fd2e59b53928577d37ca583cd76f7fd47bf8. No transitive proof certification. All excluded programmes remain deferred-by-user. No build, tests, CI, production, registry, tag, or website edits. Proposed strengthening only.
