# Toric augmented base locus: the orbit-face criterion

Date: 2026-12-01. Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Audit parent: `153e5d00643779cc7b320890a228126fa39c75bc`.

## POME-TORIC-AUGMENTED-BASE-ORBIT-FACE-001

Severity: medium (wrong stratumwise equivalence in proof); status: confirmed erroneous proof assertion / verified conditional repair of Corollary 21.13.81, **not a false corollary**.

Integrated path: `docs/sections/toric-pluripotential-theory-on-big-line-bundles/index.html`, blob `d77d383b4bee977cca473ea43627ee7ac449cfda`. Corollary 21.13.81 permanent tag `9B7387A93262`, statement lines 1665–1670, proof line 1678. Setup and face definition 21.13.7, tag `498E343E626C`, lines 100–107; stable-base criterion 21.13.10, tag `0D3DB05576E8`, lines 143–163. Main hypotheses: smooth projective toric X, integral big invariant Cartier divisor D, complete smooth fan Sigma. Let O(tau) denote the orbit and V(tau) its closure. For each cone eta set Q_eta = {m in P_D : <m,u_rho> + a_rho = 0 for all rays rho of eta}. Empty dimension is minus infinity.

The printed conclusion is a union over dimension-defective faces. The proof, however, asserts that V(tau) is contained in the augmented base locus **if and only if its own Q_tau has deficient dimension**. That is stronger and false: a stratum contained in a contracted larger stratum can have full-dimensional slice in its own affine span. The invocation of Nakamaye and 20.2.34 does not establish this stratumwise equivalence. The latter theorem has a non-nef-locus exclusion and concerns the limiting restricted volume; positivity of that volume on a subvariety inside the augmented base locus is possible.

### Counterexample in positive dimension

Let S be the blowup of P^2 at a torus fixed point, E its exceptional curve, and A the pullback of O(1). Set X=S x P^1 and D corresponding to A box-times O(1). D is nef and big and semiample; its morphism contracts E x P^1 to a curve. For any torus fixed point p of E, Y={p} x P^1 is a toric orbit closure contained in E x P^1. The augmented base locus contains E x P^1: for any ample H and any sufficiently small rational epsilon>0, (D-epsilon H) has negative degree on every curve E x {t}, hence all sections of every integral positive multiple vanish along each such curve. This proves inclusion without Nakamaye. But Q_tau for Y is a point (the vertex of the P^2 triangle corresponding to the blown-up point) times the interval for O(1). Its dimension is 1=dim Y. In contrast Q for E x P^1 is that same segment, with dimension 1<2. Thus the union in the statement correctly contains Y, while the proof's asserted iff fails. Already S alone and a fixed point on E give a zero-dimensional example, but the product avoids any convention for dimension zero.

### Direct repair and stronger exact orbit criterion

For every cone tau,
```
O(tau) lies outside B_+(D)
 iff dim Q_eta = n-dim eta for EVERY face eta <= tau.
```
Equivalently O(tau) is in B_+(D) iff some face eta<=tau has deficient Q_eta. Since B_+(D) is closed invariant, and V(eta) is the union of orbits indexed by cones containing eta, this proves exactly the union in Corollary 21.13.81.

Proof. Fix an ample invariant integral divisor H with coefficients h_rho. Use the usual definition B_+(D)=B(D-epsilon H) for sufficiently small positive rational epsilon, or its equivalent intersection over such epsilon. Apply 21.13.10 to a positive integral multiple of D-epsilon H. Thus the orbit is outside B_+ iff for some sufficiently small rational epsilon its corresponding slice for D-epsilon H is nonempty. The ample toric polytope P_H has normal fan Sigma (inward convention); Q^H_eta has dimension n-dim eta, and m_tau(H) satisfies equality on the rays of tau. These standard ample-polytope facts are the toric inputs, not a regularization argument.

Necessity: if m_epsilon belongs to the perturbed tau slice, then for every eta<=tau, m_epsilon+epsilon Q^H_eta is contained in Q_eta(D). Indeed the slacks add and are nonnegative, with equality on eta. This subset has dimension n-dim eta, the maximal possible by independent ray equations. Hence all faces have the expected dimension.

Sufficiency: assume all faces eta<=tau have expected dimension. In particular Q_tau is nonempty. Let C_eta be the inward normal cone of the face Q_eta of the full-dimensional polytope P_D (allow Q_0=P_D). Each C_eta contains eta, has dimension dim eta, and is a face of C_tau, because Q_tau is contained in Q_eta. Hence span C_tau = span tau. For each facet eta of the simplicial cone tau, C_eta is a facet of C_tau with span eta; its supporting hyperplane in span tau is the same as the corresponding facet hyperplane of tau. Since C_tau contains tau, it lies on the same side of each hyperplane as tau. The intersection of those halfspaces in span tau is tau, giving C_tau=tau. For tau=0 this conclusion is immediate. In particular no defining inequality for a ray outside tau can be active at a relative interior point m of Q_tau: any such active ray would belong to C_tau=tau, contradicting the fan intersection property. There are finitely many inequalities, so m has strictly positive slack on each outside ray.

Now set m_epsilon=m-epsilon m_tau(H). The perturbed slack on rho is
```
a_rho - epsilon h_rho + <m_epsilon,u_rho>
 = a_rho + <m,u_rho> - epsilon(h_rho+<m_tau(H),u_rho>).
```
It is zero on tau, and remains nonnegative outside tau for all sufficiently small epsilon, by the finite strict-slack margin. Therefore the perturbed slice is nonempty, as required. Rationality is needed only to apply the stable-base criterion to a multiple; a nonempty rational polytope contains a rational point. This completes the conditional direct repair, retaining the historical attribution while avoiding the restricted-volume implication.

The same proof gives an alternative criterion: Q_tau contains a point with strict slack on every ray outside tau iff O(tau) avoids B_+. This is stronger than checking the dimension of Q_tau alone. No assertion that all Q_tau are faces of the expected dimension for a nonample divisor.

Affected dependents: the immediate Example 21.13.82 (lines 1684–1691) remains correct; the union criterion, rather than the false iff, justifies membership of its smaller strata. No global downstream search was completed, so other dependents remain open.

## Scope and interfaces

New direct selected reading: §21.13 lines 1396–1754; earlier setup lines 7–165 reread. For 21.13.75 (tag 0BA5B8CFD15F, lines 1436–1612), checked the affine-coordinate restriction, translation and projection identities at 1551–1611 conditional on the cited Okounkov/trace premises. For 21.13.79 (tag 86EC82D6C082, lines 1617–1660), the face-of-Minkowski-sum calculation follows because slacks on both summands are nonnegative; compact convex Hausdorff convergence implies the displayed volume limit, conditional on the stated trace limit. For 21.13.84 (tag 38F3E4DFCD04, lines 1696–1754), checked the additivity-to-polynomial coefficient step: equality at all strictly positive integer tuples determines the polynomials (induct on the number of variables); coefficient of C_1...C_n is n! times the corresponding symmetric mixed term, on both sides. No need to evaluate an undefined Newton body of the zero current. These interface checks do not certify analytic upstream inputs.

Selected dependencies: §21.11.47 (tag 53E69530968E, lines 564–585 of `docs/sections/convex-functions-and-convex-bodies/index.html`, blob `2a123a863642a5a75caa173f0f73aff439a02ea4`), statement of §19.5.34 (lines 475–481 of `docs/sections/the-theory-of-okounkov-bodies--transcendental-partial-okounkov-bodies/index.html`, blob `a53c6b2f80c3775e9d646f57808425823ec4a4ac`), §20.2.17 lines 327–338 and §20.2.34 lines 747–758 of `docs/sections/the-trace-operator/index.html` (blob `1f3a3e4f0317a308b43bd3df53dda84c5f3fa50a`). The proof of the analytic Newton/Okounkov comparison 21.13.39, analytic trace and extension inputs and the user-excluded regularization programme were not reopened. No new transitive certification. An exploratory read of §11.49 lines 8–66 did not lead to an audit finding or certification and was not pursued.

TOC `docs/index.html` blob `68e66f6b30cdaaee887dc3c91580cdd0a38d8801`: 747 distinct reader section coordinates, matching all 747 unique rows in the existing matrix before update. Historical first-visit status not asserted. No tests, build, CI, production or registry changes. Exclusions remain deferred-by-user.
