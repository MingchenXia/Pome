# Generalized Lelong masses: convex composition and moving sublevels

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Audit base: 95851118df0aa61694b0a2cca5a0719905602ca9. No production changes.

## Scope and anchors

- Integrated reading edition: docs/sections/lelong-densities-generalized-masses-and-multiplicity--weights-and-generalized-lelong-masses/index.html, blob 3bfe070c28159bff5f2e90a3f8d8ba695bde26e4. Direct review of mathematical lines 7–190; prior selected coverage 7–40, new direct coverage 41–190. Theorem 6.34.2 (source 9E365A7F, permanent 57F9C2832703), Proposition 6.34.5 (A74A20C0 / E1AA7F10EA92), Theorem 6.34.8 (2FE26534 / D75AE58A4C84), Theorem 6.34.10 (3E7D549C / F9C08C00DB8C), Corollary 6.34.11 (8068C499 / 97D1C4B2406B), Theorem 6.34.12 (BEE9AB81 / 09A352404A2E), Corollary 6.34.13 (D086BBFC / E7C1B9085489).
- §6.32 introduction/heading only, docs/sections/lelong-densities-generalized-masses-and-multiplicity/index.html, blob 6bcbf1598c198379c0540725501fe0da0c9ea12f, line 5, tag 89248F89BEFD.
- Selected dependency interfaces: docs/sections/bedford-taylor-products-and-local-capacity--bounded-potentials-and-recursive-products/index.html, blob 18bd2395f3b76941b2c677079c09eb6accc5a9cb, lines 125–155, Proposition 7.2.6 (2F39A3F97E8E); docs/sections/classical-products-with-controlled-unbounded-loci/index.html, blob 21dc39a9b02a4c1820f081a0c3a82e9f8ffca727, 7.28.1 (1BBBF8109419), hypotheses/convergence interface lines 5–10; docs/sections/classical-products-with-controlled-unbounded-loci--collars-relative-to-the-support-of-the-base-current/index.html, lines 28–36, 7.31.2 (F6EE68FA9FDA), statement only. §6.33, blob 48bb9c525a826e4d1e337b755fac22aaa3016e66, lines 125–147 and 152–194, repeat dependency interface. No certification of underlying unbounded-product constructions.

The normalization is dd^c=i/(2π)∂∂bar. Fix a closed positive T of bidimension (p,p), p≥1, with support S, and an extended-continuous PSH weight φ semi-exhaustive on S. Thus S∩{φ≤R} is compact for some real R. All levels below are strictly below R. Write M(r)=M_T(φ,r), M(r+)=lim_{t↓r}M(t), and ν=lim_{r→−∞}M(r). Use the independent inner-truncation definition; no general existence of unbounded ambient products is asserted.

## POME-GENERALIZED-LELONG-CONVEX-LEVEL-STIELTJES-001

Severity low. Status: verified conditional deduction, not a false printed theorem. Anchor: 6.34.5, lines 62–87, equations 6.34.6–7. Dependencies: 6.34.1–2 and 6.34.5. Proposed addition: record the level and pole mass formulas and the endpoint-sensitive product rule below.

For a finite convex nondecreasing χ, define F(r) as the mass of the composed product in the original open φ-sublevel, using any inner truncation s<r as in the proposition. Then the printed formula is F(r)=χ'_−(r)^p M(r). Convexity gives lim_{t↓r}χ'_−(t)=χ'_+(r), and hence F(r+)=χ'_+(r)^p M(r+). Both factors are nonnegative and locally finite. No differentiation of an unbounded current is involved.

In particular the exact composed mass at a finite level r (as an increment of the truncation mass, or the actual measure of that level whenever the classical product exists) is

F(r+)−F(r)
= χ'_−(r)^p [M(r+)−M(r)]
  + [χ'_+(r)^p−χ'_−(r)^p] M(r+).

Indeed, for inner truncation s<r, use one fixed bounded product at all levels in a small interval around r; its open-sublevel mass is left continuous and its closed-sublevel mass is the right limit. The expression separates a pre-existing level atom from the kink contribution. Using the left derivative on both terms would miss a kink even for smooth base level distributions.

There is a canonical level measure on the extended interval [-∞,R): define m([-∞,r))=M(r) and mχ([-∞,r))=F(r). Existence and uniqueness follow from the usual Lebesgue–Stieltjes construction on finite intervals and placing masses ν and lim F(r) at −∞; left continuity and monotonicity give consistent restrictions. This is a measure on the *level variable*, not an asserted ambient unbounded Hessian measure. In the classical case it equals the pushforward by φ of the corresponding ambient measure on low sublevels, by agreement on half-open intervals. With A(r)=χ'_+(r)^p and H(r)=M(r+), both nondecreasing right-continuous functions, the finite-level Stieltjes product identity is

dmχ = A(r−) dm + H(r) dA.

For completeness the right-continuous distribution of mχ is A H. On (a,b], the identity follows by writing A(x−)=A(a)+dA((a,x)) and H(x)=H(a)+dm((a,x]); Tonelli partitions the double increment dA⊗dm into ordered pairs with first coordinate strictly below second and the complementary order, including the diagonal once. The sum is A(b)H(b)−A(a)H(a). The finite-level identity extends from such intervals by uniqueness. At the infinite endpoint set a_−=lim_{r→−∞}χ'_−(r), which exists in [0,∞) since χ is nondecreasing convex and has finite one-sided derivatives at finite levels. The pole mass is exactly

mχ({−∞}) = a_−^p ν.

This includes a zero slope at −∞: the composition erases pole mass even if χ tends to −∞ (e.g. a convex nondecreasing function equal to −sqrt(−t) for t≤−1, continued affinely with slope 1/2 for t≥−1). If χ has finite lower limit, the bounded composition is continuous and the same assertion follows by continuity from above of its fixed measure.

Sharp endpoint example: X={|z|<2}, p=1, T=1, φ=log|z|², χ(t)=max(t,0). The normalized logarithmic density gives M(r)=1 for r<log 4; m has only the pole atom, whereas mχ has mass 1 at r=0 and none at the pole. The derivative jump is indispensable. This example only uses the local radial truncation lemma 6.33.8. No claims about p=0 involving 0^0; in that case the level measure is just φ_*T.

Affected dependents: 6.34.8 (right limits in upper semicontinuity), 6.36 weighted Jensen and boundary measures (possible additional level atoms for nonsmooth convex compositions). Existing statements need no mathematical change on account of this deduction.

## POME-GENERALIZED-LELONG-MOVING-LEVEL-TWO-SIDED-NET-001

Severity low. Status: verified conditional deduction. Anchor: 6.34.8, lines 92–117, especially the varying-weight assertion at lines 98–102. Proposed addition: two-sided inequalities for moving open and closed levels, and arbitrary nets. No false statement claimed.

Let T_i→T be a weakly convergent net of closed positive currents of fixed bidimension p with supports in S, and let φ_i be extended-continuous PSH weights with e^{φ_i}→e^φ locally uniformly. Set U={φ<R}. For fixed r<R the masses M_i(r), M_i(r+) are computed on U as in 6.34.8 (on a tail); then

M(r) ≤ liminf_i M_i(r) ≤ limsup_i M_i(r) ≤ M(r+),
M(r) ≤ liminf_i M_i(r+) ≤ limsup_i M_i(r+) ≤ M(r+).

The same conclusions hold for p=0 using the measure convention. Consequently both masses converge to M(r) at every continuity level of M; in particular all but countably many finite levels below R. The original local upper semicontinuity of the generalized pole number remains one-sided.

Proof. First extend the uniform-product continuity premise 7.2.6 to nets with continuous limits. Its estimates are eventual, not bounds over every index of an arbitrary net. On each compact neighborhood a positive trace cutoff paired with T_i has a finite limit, so is eventually bounded, as are the potentials by local uniform convergence. The CLN estimate and coefficient domination give eventual local mass bounds for each mixed product. For S_i→S with such bounds and v_i→v continuous locally uniformly, approximate v uniformly on a test support by smooth v_ε. Decompose (v_i S_i−vS) into (v_i−v)S_i, (v−v_ε)S_i, v_ε(S_i−S), and (v_ε−v)S. The middle weak term tends to zero, the first tends to zero by uniform convergence and the other two are bounded by Cε on a tail. Take ε→0; induction by dd^c gives the product convergence. The limit PSH property follows directly from passing to the submean inequality on complex lines. This is the same proof as 7.2.6 with no subsequence extraction or sequential compactness needed.

Apply this to N_i=T_i∧(dd^c e^{φ_i})^p and N=T∧(dd^c e^φ)^p, or N_i=T_i when p=0. Thus N_i→N vaguely. Fix δ>0 with r+2δ<R. Local uniform convergence on the compact K=S∩{φ≤R} gives, eventually,

S∩{φ<r−δ} ⊂ S∩U∩{φ_i<r}
⊂ S∩U∩{φ_i≤r} ⊂ S∩{φ≤r+δ}.

For example, the positive gaps between exp(r−δ), exp(r), and exp(r+δ) suffice. All upper sets in this comparison lie in the compact low support slice at r+δ, itself contained in U. Taking a fixed lower outer level above r establishes the semi-exhaustion for the moving weights restricted to U: their closed low support slices are closed in U and confined to a compact subset of U. The measure support of all N_i is in S. The lower test set {φ<r−δ} is open; its intersection with S has compact closure inside U. Test by compactly supported continuous functions from below (Radon inner regularity). For the upper bound use the compact set S∩{φ≤r+δ} and compact continuous majorants from above. Positivity and vague convergence therefore bound the liminf of the moving open masses from below by N({φ<r−δ}), and the limsup of moving closed masses from above by N({φ≤r+δ}). These are net inequalities, justified by fixed tests for each approximation.

By 6.34.7 multiply by e^(−pr) at the *moving threshold r*, not at r±δ. Let δ↓0. The increasing lower open sets exhaust {φ<r}; the decreasing closed sets intersect in {φ≤r}. Local finiteness on the fixed compact slice supplies continuity from above. This gives the claimed inequalities. Countability of discontinuity levels follows from local finiteness of the disjoint level masses on a countable exhaustion of (−∞,R). For ν_i, take ν_i≤M_i(r+) and then let r→−∞ to recover the printed upper bound, not lower semicontinuity.

A counterexample to convergence of pole masses even under these strong hypotheses: in the disc, T_i=T=1 and φ_i=log(|z|²+1/i), φ=log|z|². The exponential weights converge uniformly, all finite approximating weights have no poles, and ν_i=0 while ν=1. Their finite-level masses nevertheless converge for all low finite r. Thus the pole limit cannot be interchanged with the net limit. This uses the independent truncation definition only.

Affected dependents: the upper semicontinuity step of 6.34.12, and parameter-weight applications of 6.34.8; the stronger conclusion is at regular finite levels, not at the pole endpoint. No inference about total pole numbers outside U.

## Remaining direct checks and qualifications

6.34.2: the support of the truncation difference and its primitive is in the compact inner sublevel, so the zero extension and open-sublevel mass independence are legitimate. Classical identification remains conditional on 7.31.2. 6.34.5: the two affine replacements of the convex function preserve convexity by the left-slope inequalities; one fixed inner cutoff below all finite levels used in a local comparison suffices. 6.34.10: the sign of the negative denominator in the ratio hypothesis is correctly reversed; compactness of a low ψ-support slice plus inclusion of pole sets forces sufficiently low ψ-sublevels into the relative equality region. The maximum weight is semi-exhaustive since its low sublevels are contained in those of λφ. 6.34.12: upper semicontinuity and compactness of the prescribed pole set give uniform divergence of u_j to −∞ along shrinking support sublevels; the strict-ratio maximum agrees with v_j−c near that set, including infinite values. The maximum's unbounded locus lies in that of u_j, so the assumed intersection bounds are inherited. The monotone product limit is conditional on 7.28.1; no reproof claimed. 6.34.13: the ordinary radial comparison uses an isolated pole, so every intersection of the radial unbounded loci has zero Hausdorff measure in the positive dimension 2p−2m+1. Recursive classical products and ordinary/generalized normalization identify the coefficient under the same premises.

Two new conditional deductions; no new confirmed printed-theorem errors, demonstrated proof gaps, or complete transitive certificates. The dedicated Demailly approximation/regularization, Bergman, L², Ohsawa–Takegoshi, multiscale and positivity-loss programmes remain deferred-by-user, not resolved. No tests, build, CI, main/source/registry/tag edits or publication. Historical first visits are not asserted.
