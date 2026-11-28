# One-point vanishing: geometric premise reference and partial-rank descent

Date: 2026-11-29. Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`.
Starting audit head: `849f1f7645d1bfe7a9fa37f023bd3f0d3e5fd848`.

## Scope and exact anchors

Physical lines of the integrated reading edition on reviewed main; source labels precede permanent tags.

- `docs/sections/one-point-curvature-positivity-and-vanishing/index.html`, blob 486c362a6c5655f71bdf0dda262fed2620677a8a, line 5: heading-only §10.90 (3209A23008E4).
- `docs/sections/one-point-curvature-positivity-and-vanishing--one-point-positivity-and-modification-descent/index.html`, blob 95b3f78a729e01664c4a24d3ef8aa96143ead523, whole mathematical lines 7–119: 10.91.1 CAB0AEA4/35E27213FA56 (8–41), 10.91.2 156BC1D4/8532D3ED47E8 (46–71), 10.91.3 A5BEAA10/83408D8C2839 (76–115), transition (119).
- `docs/sections/one-point-curvature-positivity-and-vanishing--one-point-vanishing-on-compact-complex-manifolds/index.html`, blob 92bd47c3486213df134952fce23f4291c3ae81ca, whole mathematical lines 7–69: 10.92.1 269B809F/B3500F172230 (8–29), 10.92.2 D736EC97F02B (34–69).
- Selected `docs/sections/section-growth-and-kahler-modifications/index.html`, blob bcaa3d33d9f662c141be1c4ed23153ae854d6e1c, 9.66.2 9D28EC5D/DC74B9CCEB47, lines 42–57.
- Selected `docs/sections/hodge-theory-curvature-and-compact-vanishing--one-point-curvature-vanishing/index.html`, blob 2e93425bed7c9a6092407b10e1a276b1f42552f9, 10.48.2 EE004E73/4D525971142A (39–64), 10.48.3 77A7269F/2CCDF84C1B3C (76–99). Prior whole-section visit retained.
- Statement checks `docs/sections/vector-bundles-connections-and-extensions--tensor-curvature-and-determinant-twists/index.html`, blob 602137fd659e52bbb7d2b1e459e92fb44709ed53, 10.34.7 73ECFA9A/FB187755A875 (120), 10.34.9 F0D0D54A/A86F8BFD9ADD (165).

## POME-ONE-POINT-VANISHING-GEOMETRIC-PREMISE-XREF-001

Low severity; confirmed reference/transition defect; verified local reference repair proposed, not a false theorem.

At §10.92.1 line 28 the proof says that the preceding theorem supplies an actual compact Kähler modification from a semipositive line metric positive at one point. But the preceding section ends with 10.91.3, which assumes such a modification; 10.91.2 also assumes it. Neither is the existence theorem. Moreover the transition in §10.91 line 119 promises to establish existence in the next step, while the next section merely invokes it. This is a stale relative locator after subject placement.

The precise result is Theorem 9.66.2, source 9D28EC5D, permanent DC74B9CCEB47. Its hypotheses are exactly compact connected complex X of dimension at least one, a smooth semipositive line metric with positive definite curvature at one point. It explicitly depends on the geometric existence input 9.65.8 (6C9DB22E/9CA80A318258). Its printed proof invokes 19.10.1 and 9.65.9. The external elimination premise stays external; the analytic section-growth chain is not certified here.

Proposed correction: in 10.92.1 replace the relative locator with an explicit internal reference to source 9D28EC5D; for 10.92.2 line 68 replace the unnamed line criterion by the same link. In §10.91's transition say the next section applies the established criterion rather than promising to prove it there. Preserve tags, conclusions and attribution. Reader numbers must be generated from stable labels. Affected dependents: both corollaries of §10.92; no production patch applied.

## POME-ONE-POINT-PARTIAL-RANK-MODIFICATION-VANISHING-001

Low severity; verified conditional deduction, not a printed error.

Let X be a compact connected complex n-manifold admitting a modification from a compact Kähler manifold. Let L have smooth semipositive curvature with at least d positive eigenvalues at one point, 1 <= d <= n. Then H^(n,q)_Dol(X,L)=0 for n-d+1 <= q <= n. For seminegative L with at least d negative eigenvalues at one point, H^(0,q)_Dol(X,L)=0 for 0 <= q <= d-1.

Proof: the set where the curvature has rank at least d is open by continuity of the d-th largest eigenvalue. It meets the biholomorphic locus of the modification since the complement is proper analytic. Pullback is semipositive globally by evaluation on the differential; at the chosen point the invertible differential preserves rank. Apply 10.48.3 upstairs with s=n-d+1 and descend by 10.91.1. Apply the negative clause of 10.48.3 in the same way for seminegative L. If X has a separate semipositive line metric strictly positive somewhere, 9.66.2 provides the required geometric premise conditional on its stated inputs; no common point of positivity is needed. Partial rank alone is not claimed to imply a Kähler modification.

Sharpness: let X=P^d x A with A an abelian variety of dimension n-d (a point if n=d), and L=pr_1^*O(d+1) with the Fubini–Study metric on the first factor. Its curvature has exactly d positive eigenvalues. K_X tensor L is trivial since K_A is trivial. Hence H^(n,n-d)_Dol(X,L) is isomorphic to H^(0,n-d)_Dol(X,O), nonzero: pull back a constant antiholomorphic top form on A. It is not exact since its wedge with the holomorphic volume form has nonzero integral on A, by Stokes (or use a nonzero constant in dimension zero); restriction to a slice recovers that class. By analytic Serre duality H^(0,d)_Dol(X,L^{-1}) is nonzero as well. Thus both adjacent excluded degrees really cannot be included uniformly. Ordinary Dolbeault/Serre comparison and canonical bundle identities suffice.

## Direct checks

10.91.1: test contraction is globally defined by the scalar projection formula and holomorphic frame transformations. Properness supplies compact support; equal dimensions remove any relative-degree sign. Degree-one change of variables outside exceptional analytic subsets gives mu_*mu^*=id on smooth forms as currents. Smooth/current comparison (10.43.11) remains a genuine premise; degree zero needs no negative-degree primitive.

10.91.2: tensor rank cannot increase when applying the tangent differential. Strictness on rank-at-most-m unit tensors is uniform at the strict point by compactness and persists on an open neighborhood. Choose a point of the isomorphism locus there. Negative curvature uses the actual negative conclusion of 10.48.2, not an unjustified claim of dual rank-positivity preservation.

10.91.3: the hypotheses of the three curvature constructions match 10.34.7 and 10.34.9. The dual determinant-twist bound (mr-1) epsilon is strictly positive exactly in the indicated cases; the excluded r=m=1 twist is trivial. In the subbundle application use rank S, not rank E, and add the semipositive scalar curvature of L tensor (det Q)^(-m); zero rank is immediate.

10.92.1–2: the determinant curvature is the sum of curvature on rank-one tensors in a unitary frame. Each summand is strictly positive at the strict point for nonzero tangent vector; the dual determinant handles negative curvature. Once 9.66.2 is identified, the remaining deductions have the exact needed hypotheses; no circularity is required.

## Coverage

Two whole current direct conditional sections §§10.91–92; one heading-only §10.90; selected premise checks above. No historical first-visit assertion. The 109 distinct chapter-10 TOC coordinates agree with the matrix, which has 747 distinct rows overall; no claim of rereading all chapters. Older generically finite Hodge transfer is not counted again. One new reference defect, one conditional deduction, zero new false theorem, mathematical proof gap or complete upstream certificate. All excluded programmes remain deferred-by-user. No source, registry, tag, build, test, CI or publication changes.
