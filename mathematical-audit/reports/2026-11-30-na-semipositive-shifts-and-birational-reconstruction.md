# Semipositive perturbations and explicit birational reconstruction of NA metrics

Date: 2026-11-30. Production main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Integrated section: docs/sections/non-archimedean-pluripotential-theory/index.html, blob 8448d710690ebe1cc28040f9611d05c9d008a961. Source variant sgpt. Audit-only; no changes to statements or tags.

## POME-NA-SEMIPOSITIVE-SHIFT-RECONSTRUCTION-001
Severity low; status **verified conditional repair / deduction**, not a false theorem. Proposition 22.1.17 (source D30D14E9, permanent 817C1BB3E570, physical lines 312–320) has only the “almost identical argument” after 22.1.15. The latter's diagonal argument is valid for Kähler forms (see the November 18 report), but by itself does not show that projection to a possibly degenerate semipositive form is represented by a positive-mass test curve. Its footnote explicitly warns that the larger poset is not directed. Here are the missing details, conditional on the printed positive-volume lifting and envelope results.

Let X be connected compact Kähler, theta a smooth closed real (1,1)-form of pseudo-effective class, G in PSH^NA(X,theta). Write A_b=PSH^NA(X,theta+b)_{>0}, and B_b=PSH^NA(X,theta+b). For every smooth closed semipositive b with positive integral of b^n, the shift G_b=P_{theta+b}[G]_I of Definition 22.1.14 (source 5A9D4C43, permanent CCAAC9DA4E2F, lines 255–265) satisfies the quantitative bound
\[
    \operatorname{vol}(G_b)\ \geq\ \int_X b^n>0.
\]
Indeed fix a Kähler form eta and epsilon>0. The component of G_b at theta+b+epsilon eta is the I-envelope of the component of G at theta+epsilon eta in the enlarged background, by the transition rule (22.1.3). If u is a slice of the latter at tau<G_max, then u is an admissible competitor for its own I-envelope v (it is normalized <=0). Thus v>=u. Put S=theta+epsilon eta+dd^c u>=0. By the mixed non-pluripolar product expansion and mass monotonicity,
\[
 \int_X \langle(\theta+b+\epsilon\eta+dd^cv)^n\rangle
 \ge \int_X\langle(S+b)^n\rangle\ge\int_X b^n.
\]
The last inequality follows from positivity of all terms, with the smooth b^n term unaffected by deleting the pluripolar pole locus. The -infinity slice is less singular than every finite slice, so the same lower bound holds for its mass. The ray epsilon eta is cofinal among Kähler forms in the reverse order (prior report, not a new cofinality finding). Passing to the infimum gives the displayed bound, with no exchange of different limits. Lemma 22.1.10 (source 7CAC00AD, permanent 9A2678C2C223, lines 174–225) and 22.1.6 identify G_b uniquely with an element of A_b. The estimate is sharp: theta=0 and the homogeneous metric of the zero potential has shifted curve identically zero before its cutoff; its volume is exactly integral b^n by 22.1.8.

Let P be the poset of the above semipositive forms, ordered as in 22.1.17. The Kähler forms are a subset K. For b<=c in P the representatives just constructed are compatible: after any further Kähler shift this is exactly the compatibility in 22.1.2/14, and 22.1.6 is injective. Conversely let (g_b)_{b in P} be any compatible family in A_b. Its restriction to K defines G. Given b in P, choose a Kähler c>=b, e.g. b+eta. Both g_b and the constructed representative of G_b have the same projection g_c at theta+c. Projection by the Kähler form c-b=eta is injective on A_b by the proof of 22.1.6 (lines 94–115), which compares I-equivalence of every slice. They coincide. This proves the first bijection in 22.1.17 without calling K cofinal in P.

For a compatible family (h_b) in B_b, restricting to K and using 22.1.15 recovers G; for b in P choose c=b+eta as above. To determine h_b's component at theta+b+eta' for any Kähler eta', use c'=b+eta', itself in K. The compatibility h_{c'}=P_{theta+c'}[h_b]_I and the definition of that projection imply that this component is the positive-volume representative of h_{c'} (when the latter is embedded via 22.1.6). More explicitly, since h_{c'}=G_{c'} is positive volume by the preceding bound, its representative and the component of h_b at c' have identical images under every further Kähler shift; injectivity of 22.1.6 gives equality. Thus h_b=G_b. This supplies the second bijection of 22.1.17; the Kähler-only case is the earlier diagonal construction.

### Consequence: arbitrary shrinking semipositive big ray

Fix a smooth closed semipositive b0 with integral b0^n>0 and t_j decreasing to 0, t_j>0. Then the canonical map
\[
 \mathrm{PSH}^{NA}(X,\theta)\ \simeq\
 \varprojlim_j \mathrm{PSH}^{NA}(X,\theta+t_j b_0)_{>0}
\]
is bijective even if b0 degenerates. For the reverse construction from compatible g_j, given Kähler eta choose j with t_j b0<=eta (compactness and smoothness give b0<=C_eta eta), and project g_j by 17.14.6 to the background theta+eta. Choice independence follows by taking a larger j and using composition. For every fixed j, compare the reconstructed representative at t_j b0 to g_j after the Kähler shift eta, i.e. at t_j b0+eta. The definition of the reconstructed Kähler components and compatibility give identical images; injectivity gives equality. This is not an invocation of cofinality in P: for example, on a nontrivial blowup no Kähler form can be bounded above by a pulled-back Kähler form at an exceptional tangent direction.

### Explicit proof of Corollary 22.1.19

Source 93D7BBCD, permanent 347399E47277, lines 322–337. For a proper bimeromorphic morphism pi:Y->X of compact Kähler manifolds, fix eta0 Kähler on X. The sequence t_j eta0 represents the NA space of X, while the semipositive sequence t_j pi^*eta0 represents the NA space of Y by the preceding result: integral (pi^*eta0)^n=integral eta0^n>0, by change of variables on the isomorphism locus. At each level 17.14.4 gives a bijection between the positive-mass I-model curves. The union over positive-mass model bases is allowed because all potentials in the pulled-back background descend (5.17.8, as used in 17.12.15), the model property is preserved (16.4.1), and total NPP mass is invariant under the modification (the non-pluripolar measures agree off the exceptional/center loci and charge neither). The bijections commute with the transition maps by 16.6.10, applied in the larger background. Passing to compatible sequences proves 22.1.19, without pretending pullbacks are Kähler or that the semipositive index set is directed. Affected dependents: 22.1.19 and every subsequent use of birational identification or projections by a semipositive shift, including 22.1.25/28/32/36.

## POME-NA-CROSS-BACKGROUND-ORDER-REFERENCE-001
Severity low; status **verified conditional repair of reference scope**, not a false definition. Definition 22.1.21 (source 6220FB96, permanent DA2917901B54, lines 347–353) permits different backgrounds theta and theta'. Its justification cites Lemma 17.15.3, whose literal statement assumes both curves in the same background. The latter is not directly applicable to the different-background case.

The repair is to use the actual P-preorder of Definition 16.8.2 and the slice equivalence in Example 16.8.6, plus Definition 17.15.1. For any two Kähler shifts alpha,beta, choose a Kähler gamma dominating both. Each finite slice of each positive-mass I-model curve is a model potential of positive mass, so is P-equivalent to its I-envelope in the gamma-enlarged background: indeed the enlarged I-envelope has the original I-type, and the original slice is I-good (18.1.11); 22.1.5 proof explicitly uses equality of P and I projections at every finite slice. In the enlarged background the original slice has positive mass, and 16.8.6 gives equivalence to its P-envelope. The P-preorder is defined on all QPSH(X), not only on one background, and is transitive. Therefore the comparison of slices before and after each transition is equivalent, with the cutoff inequality unchanged. Comparing through gamma proves independence of the chosen shift for distinct theta and theta'. This also verifies the same-background 22.1.22 after an additional Kähler shift. Replace the sole citation at 22.1.21 with 16.8.2, 16.8.6, 17.15.1 and the finite-slice argument used in 22.1.5. No change to statement/tag. The scope of 17.15.3 itself need not change. Affected dependents: 22.1.22 and 22.1.38 (cross-background monotonicity).

## Coverage and dependency interfaces

Direct selected §22.1 physical lines 170–613, with 22.1.10–15 reviewed again only as needed, and new explicit proof of 22.1.17/19/21. Checked order/cutoff and component typing in 22.1.22–38, including common Kähler shifts for sum and supremum; their deeper operations theorems not certified. Earlier cofinal Kähler ray and diagonal reconstruction not counted as new. No claim of first historical visit or whole §22.1 certification.

Selected premise statements (and the cited local reasoning where indicated):
- docs/sections/test-curves--model-test-curves/index.html, blob e058100104283d27de55bc64b4ce784f66ace28b, 17.14.1 lines 11–18 (06C25A3F / 6CC72AA0EA90), 17.14.4 lines 64–76 (854E88D7 / 92E487FB0DA8), 17.14.6 lines 91–105 (3F2306F9 / BF40FB71C62C).
- docs/sections/test-curves--operations-on-test-curves/index.html, blob 3da617be8f58713f764d49ba22f49b803149a5e8, 17.15.1–3 lines 13–36 (6060DDFA / DF47E4B2060A; 0060DABE / CA55D62C74E0), 17.15.9 statement lines 191–195 (E64EB227 / 8571F1340B16).
- docs/sections/comparison-of-singularities--the-p-and-mathcal-i-preorders/index.html, blob 99e301ceb84460dc9bfeff03280d517dc8890ea5, 16.8.2–4 lines 14–96 (D4B3E008 / 4E959BD934C4; AEBA911B / A3C93A5CDBF4), 16.8.6 lines 99–105 (A2EA28E7 / 14285897F9E7), 16.8.17 lines 366–388 (B0226FF8 / 2E8F613E7CBE).
- docs/sections/the-envelope-operators--multiplier-ideal-envelopes/index.html, blob e37e0c4f6273acf41ee2e6d46d99ee5018bf78d5, 16.6.10 lines 180–205 (D63378B8 / E535E4DC5384).
- docs/sections/test-curves--the-notion-of-test-curves/index.html, blob 6dfdfc2b5e599eb3a19a9558a9c963e79df71dc7, 17.12.15 lines 222–234 (076A771E / 2059587BD91B).
- docs/sections/the-envelope-operators--p-envelopes--properties-of-the-p-envelope/index.html, blob 8e6c974a566fdf9d42b6bffbdb67422b7427f655, 16.4.4 statement lines 112–130 (DE839E2D / 048490BEAC8C), not its deeper proof.
- Mixed non-pluripolar monotonicity 13.13.11, mass expansion, I-goodness 18.1.11, positive-volume lifting 22.1.10 and the cited underlying analytic envelope/transition results remain conditional inputs. No new external theorem asserted. Any regularization, Bergman, L2, OT, multiscale or positivity-loss proof-completion dependencies remain deferred-by-user, not resolved.

No builds, tests, CI, publication, registry/source/production edits or transitive proof-chain certification. Proposed additions are audit text only.
