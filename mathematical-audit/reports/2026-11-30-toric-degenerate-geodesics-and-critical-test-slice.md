# Toric weak geodesics with degenerate Newton bodies and the critical test-curve slice

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Starting audit head: 616a468ee7ad4e71ba6c77f0836e7e1732b27455.

## Scope

Integrated reading edition: docs/sections/toric-pluripotential-theory-on-big-line-bundles/index.html, blob d77d383b4bee977cca473ea43627ee7ac449cfda. New selected mathematical reading: physical lines 916–1388 (21.13.54 continuation through the explicit conjugate computation in 21.13.73). Selected rechecks: lines 29–165, 293–497, 685–915 for the toric setup, normalization, convex dictionary and earlier results. The approximation lemma 21.13.38 and approximation-dependent comparison 21.13.39 are not reopened or certified. Prior strict-slack and legacy equation-label findings are not counted again.

Premise interfaces: docs/sections/convex-functions-and-convex-bodies/index.html, 21.11.38 (permanent 6FCC352452C3, lines 412–458), compact slope/finite convex bounds, and 21.11.34 (permanent 8B18F2B2DE3B, as cited in 21.13.58); docs/sections/toric-pluripotential-theory-on-ample-line-bundles/index.html, lines 96–114, normalization log|chi^m|^2. We use the integrated toric correspondence 21.13.53, model formula 21.13.58 and subgeodesic correspondence 21.13.62 as premises, not transitive certifications. No additional approximation or analytic regularization argument is needed.

## POME-TORIC-DEGENERATE-NEWTON-GEODESIC-001

Severity: low. Status: verified conditional deduction (extension, not a refutation). Anchor: Corollary 21.13.68, SGPT AAD391B4 / permanent 551D529C92A2, physical lines 1243–1287; equation 21.13.69 permanent 8A0A9FDE2DF5. Related: Proposition 21.13.62, C9824A08 / D5C47A3AE82D, lines 1063–1154; Corollary 21.13.66, 7412780A / 03A225BFC03C, lines 1159–1238. The printed statement assumes positive mass for both endpoints.

**Extension.** Let phi_0, phi_1 be arbitrary (not identically minus infinity) torus-invariant theta-psh potentials on the smooth projective toric variety of 21.13.1. Let F_i be their finite convex functions on N_R, G_i=F_i^*, and K_i=closure(dom G_i) their nonempty compact Newton bodies inside P_D. A torus-invariant subgeodesic attaining both endpoints exists if and only if K_0=K_1. The maximal toric subgeodesic, in the affirmative case, is given for 0<t<1 by
\[
F_t=((1-t)G_0+tG_1)^*,\qquad
G_t=(1-t)G_0+tG_1.
\]
This holds even when the common K has empty ambient interior. In view of the existing model formula, equality of Newton bodies is also equivalent to equality of the P-envelopes in the printed toric setting.

**Necessity, without a mass argument.** For a jointly finite convex function F(x,t) of a subgeodesic, with pointwise endpoint convergence as in 21.13.62, define G_t=F_t^*. Joint convexity shows that if G_t(p) is finite at an interior time, then p belongs to both endpoint slope bodies: for fixed x,y, apply
\[
F((1-t)x+ty,t)\leq(1-t)F_0(x)+tF_1(y).
\]
The right-hand side follows first with nearby interior times and then by endpoint convergence and interior continuity of F. Taking the supremum over x,y separately gives
\[
G_t(p)\geq (1-t)G_0(p)+tG_1(p).
\]
In particular dom G_t is contained in C=K_0 intersect K_1, which is necessarily nonempty. By 21.11.38, for each t,
\[
F_t(x)-F_t(0)\leq h_C(x).
\]
Take t to each endpoint to obtain the same upper support bounds for F_i; 21.11.38 again gives K_i subset C. Hence K_0=K_1.

**Sufficiency and endpoint recovery.** Suppose both slope bodies equal K. Put A=aff K. The relative interior ri K lies in dom G_i: for any nonempty convex effective domain D with closure K, ri D=ri K. For completeness, around a relative interior point take a small simplex in A containing the point in its relative interior; perturb its vertices into the dense set D and preserve containment. Convexity gives the claim, including the singleton case. Thus both G_i are finite on ri K. The functions H_t=(1-t)G_0+tG_1 for 0<t<1 are proper closed convex functions (each G_i is bounded below by -F_i(0)); their domains lie in K and contain ri K. Consequently H_t^* is finite on N_R. Explicitly,
\[
F(x,t)=\sup_{p\in\operatorname{dom}G_0\cap\operatorname{dom}G_1}
\{\langle p,x\rangle-(1-t)G_0(p)-tG_1(p)\}
\]
is jointly convex, being a supremum of affine functions. It is bounded above by (1-t)F_0+tF_1. For a fixed p in the common domain, taking t to 0 in the corresponding affine lower bound gives liminf F(x,t) >= <p,x>-G_0(p). Taking the supremum over ri K gives F_0(x): indeed for each p in dom G_0, choose q in ri K and take p_s=(1-s)p+sq with s decreasing to zero. Then p_s in ri K, and convexity together with lower semicontinuity implies G_0(p_s) tends to G_0(p). The analogous argument holds for t to 1. Thus both endpoints are recovered pointwise. Proposition 21.13.62 realizes this path as a toric subgeodesic.

For any competing toric subgeodesic with these endpoints, the necessity inequality G_t>=H_t reverses on conjugation, giving F_t<=H_t^*. This proves maximality. Even a possibly noninvariant competitor can be dominated by a torus-invariant one: take the usc-regularized supremum of its compact-torus translates, using the endpoint upper bounds for a subgeodesic; alternatively use the invariant Perron characterization in the printed proof of 21.13.68. The extension established here is explicitly the maximal toric path; no general non-toric zero-mass existence theorem is asserted.

In dimension one a singleton K yields affine spatial potentials and the ordinary linear interpolation of the dual constants, not a positive-mass path. In higher dimension ri K, not ambient Int K, is indispensable. This proof uses no volume comparison, no positive-mass approximation and no interchange of a nonuniform limit with a supremum: each lower bound is taken for a fixed p first.

**Proof detail for 21.13.66.** At line 1187 the extension of F to the closed time strip is asserted to be closed. All slices have slopes in the fixed compact P_D by the toric correspondence, hence have a uniform spatial Lipschitz constant max_{p in P_D}|p|. Pointwise time endpoint convergence now gives joint convergence at (x,0) and (x,1), by the triangle inequality and this uniform spatial estimate. Convexity on the closed strip follows by passing to the endpoints in convexity on the open strip. Extend by +infinity outside. This explicitly justifies the closedness step without assuming uniform temporal convergence. Conversely the lower bound G^*(x) in lines 1225–1228 is finite since the proper G in (21.13.67) has domain contained in dom G_phi0 intersect dom G_phi1, thus in P_D; a proper closed convex function on this compact effective-domain closure is bounded below by an affine minorant. In the boundary-time limit, the resulting finite closed convex F equals its one-sided limits by the usual one-variable convexity and lower semicontinuity.

Affected dependents: the hypothesis of 21.13.68 can be weakened in the toric setting; the proof of 21.13.66 can receive the stated local detail. The existing positive-mass statements need not be altered to use this extension. The arbitrary lower-dimensional ray-class definition is not certified in this increment.

## POME-TORIC-CRITICAL-TEST-CURVE-SLICE-001

Severity: low. Status: verified conditional deduction (endpoint strengthening). Anchor: Corollary 21.13.73, SGPT 6DD4A24F / permanent AFC1919DC91A, lines 1346–1388, with Corollary 21.13.71, SGPT 7D4617A8 / permanent 23F2FB292586, lines 1298–1341. The printed slice formula is restricted to tau < -inf g.

Under precisely the ray hypotheses of 21.13.71–73, let K=Delta(theta,phi), G_phi the reference conjugate, and g proper closed convex with closure(dom g)=K. The reference is a model potential. Proposition 21.13.58 implies G_phi is finite on the whole K and +infinity outside K. Since K is compact and g is closed proper, its infimum is a finite attained minimum a. The minimizer set S={g=a} is a nonempty compact convex subset of K. For the raw inverse Legendre slice defined by inf_{t>0}(ell_t-t tau), the formula at lines 1382–1388 extends to the **critical endpoint** tau=-a:
\[
G_{\ell^*_{-a}}=G_\phi+I_S,\qquad
\Delta(\theta,\ell^*_{-a})=S,
\]
where I_S is 0 on S and +infinity outside.

Proof: for any real tau and any x, use the printed identity G_{\ell_t}=G_phi+t g, then take the infimum in t of the finite convex functions F_{\ell_t}(x)-t tau. Its joint convex infimum is convex as an extended-valued function. Its conjugate, computed as the supremum over (x,t), is exactly G_phi+I_{\{g<=-tau\}}, using sup_{t>0}t(g(p)+tau). When tau<=-a this conjugate is proper. The infimum itself is finite on N_R: for any fixed p in the sublevel set, all t satisfy F_{\ell_t}(x)-t tau >= <p,x>-G_phi(p); using t=1 gives a finite upper bound. Finite convex functions on the full vector space are continuous, so biconjugation is legitimate and no closure correction is needed. The conjugate is finite precisely on the closed sublevel set. The toric correspondence identifies the resulting psh potential; the equality on X follows either by Kiselman's minimum principle as used in the ray/test-curve dictionary or directly from the usc psh extension and the one-sided comparison with each ell_t-t tau. For clarity, the dense-torus comparison only shows that the psh extension is <= every ell_t-t tau on X, hence <= their raw infimum. The reverse inequality does not follow from upper semicontinuity alone. Equality everywhere uses Kiselman's minimum principle for the circle-invariant jointly psh ray complexification on the punctured disc (locally add a smooth potential of theta and subtract the affine logarithmic time term). The infimum over logarithmic time is psh or identically minus infinity; it is finite on the dense torus in the present case and so is the canonical extension. This analytic premise is not recertified here. Thus the Newton formula is asserted for the canonical psh inverse Legendre slice, not for an arbitrary modification of the endpoint convention in a definition of a test curve.

For tau>-a the same conjugate computation gives identically +infinity; directly F_{\ell_t}(x)-t tau<=h_K(x)-inf_K G_phi-t(a+tau), so the raw slice is identically minus infinity on the dense torus. At tau=-a, in contrast, it is nontrivial, although it can have zero mass.

By 21.13.28 the critical slice has mass n! vol_n(S), and by the elementary continuity from above of finite Lebesgue measure on nested compact sublevel sets,
\[
\lim_{\tau\uparrow-a}\int_X\theta_{\ell^*_\tau}^n
=n!\operatorname{vol}_n(S).
\]
The critical slice has positive mass iff S has nonempty ambient interior. Example: on P^1 with K=[0,1], g(p)=p^2 gives critical slope body {0}, so a nontrivial zero-mass critical slice; g identically zero gives the entire K. More generally a flat minimum on a full-dimensional convex subset produces positive endpoint mass. No claim of continuity of potentials in an energy metric at the endpoint is made.

Affected: 21.13.73 and its Newton-body formulation of the ray/test-curve correspondence. If a separate test-curve definition deliberately excludes the endpoint, retain that convention and state this as a result about the raw inverse Legendre slice. Existing strict-range statement is correct. The non-pluripolar normalization and Kiselman principle remain premises.

## Coverage and status

Selected new direct mathematical lines 916–1388 in §21.13, with the stated rechecks, not a whole-section review. 747 exact section coordinates in docs/chapters/index.html (blob c0c07abf4d8f7575b54cff2ec694fcf987f51cf8) match the 747 unique matrix coordinates at the starting audit head. No new confirmed false theorem; two conditional deductions, one local proof detail, no complete upstream certificates. Existing findings and all excluded programmes remain unchanged/deferred-by-user. No build, test suite, CI, publication, source/registry/body or permanent-tag edit.
