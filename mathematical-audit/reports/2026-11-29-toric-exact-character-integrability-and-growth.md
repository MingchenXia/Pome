# Exact toric character integrability and finite-degree growth (2026-11-29)

Reviewed production main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit only; no production edits.

## POME-TORIC-CHARACTER-STRICT-FAN-CRITERION-001

Severity low; status **verified conditional deduction and proposed independent proof replacement**, not a false printed theorem. Theorem 21.12.31, source sgpt:59CD0BEC, permanent E109952155FB, clauses DB04A0B2F10F and CD5C29228E06, equation C40469D9226B. Integrated path `docs/sections/toric-pluripotential-theory-on-ample-line-bundles/index.html`, blob 56a1a55dfc8185aee0e6d495a6a93d8a2313d76b, lines 597–694; chart computation 655–672. Related Corollary 21.12.35, sgpt:7B8DBCB8, permanent 05A4124B7E31, lines 699–813. Preserve Yao attribution.

### Exact criterion

Use the printed smooth complete fan, ample lattice polytope P, tropicalization log|z|² and smooth positive reference volume. Let F=F_phi be the finite convex toric potential, G=F*, and D=closure(dom G) subset P its nonempty compact Newton body. Set h_D(v)=max_{x in D}<x,v>. In each maximal cone sigma with primitive basis u_1,...,u_n define

    b_sigma(m)=max_{t_i>=0, sum t_i=1} [<m,-sum t_i u_i>-h_D(-sum t_i u_i)].

For every positive integer k and m in kP intersect M, the exact criterion is

    chi^m in H^0(X,L^k tensor I(k phi))
       iff b_sigma^(k)(m)<1 for EVERY maximal cone sigma,

where b_sigma^(k) uses kD instead of D. Equality at any direction is nonintegrable, not merely the strict >1 case in the printed sufficient obstruction. Zero coordinates of t are allowed: equivalently the direction belongs to the relative interior of the corresponding face, as in the printed quantifiers. A character outside kP is not a holomorphic global section regardless of this integrability test.

Proof, given the integrated toric dictionary, Fenchel duality and the ordinary character chart description. We give it at k=1; replace F by kF and D by kD in general. Fenchel's representation and G(x)>=-F(0) imply

    F(v)<=h_D(v)+F(0).

For every epsilon>0 there exist finitely many x_j in dom G forming an epsilon-net of D (density and compactness). Hence, for any fixed Euclidean norm and its dual,

    F(v)>=max_j(<x_j,v>-G(x_j))
         >=h_D(v)-epsilon |v|-C_epsilon,

with C_epsilon=max_j G(x_j) finite. These inequalities require neither bounded difference from h_D nor any regularization/model-envelope result.

On the maximal affine chart with local frame chi^a at the vertex a, the squared norm of chi^m is exp(<m,v>-F(v)), v=sum log|z_i|² u_i. On the closed unit polydisc the smooth volume is comparable to Euclidean volume, and polar coordinates t_i=-log|z_i|² reduce integrability to

    integral_{R_+^n} exp(<m,-sum t_i u_i>
                    -F(-sum t_i u_i)-sum t_i) dt.

If b_sigma(m)<1, compactness gives a positive margin delta=1-b_sigma(m). Choose epsilon with epsilon max_i |u_i|<delta/2. The lower bound on F makes the integrand at most exp(C_epsilon) exp(-delta sum t_i/2), which is integrable. The same argument holds on every fixed larger polydisc by translating t_i by a constant and applying the Lipschitz estimate for h_D and the linear pairing; equivalently exhaust the affine chart by such polydiscs. The finitely many unit polydiscs already cover X: every point on the dense torus lies in one of them because the negative of its tropical coordinate lies in a maximal cone, and their union is closed in X. Thus chart integrability implies global integrability.

Conversely if b_sigma(m)>=1 choose a maximizing normalized direction c, reorder so c_1>0, and integrate over t_1=c_1 s, t_i=c_i s+y_i for i>=2, s>1, 0<y_i<1. The Jacobian c_1 is positive. Since the support of a compact body is Lipschitz, the upper bound on F yields an exponent bounded below by s(b_sigma(m)-1)-C uniformly on this tube. Its integral is infinite even at equality. This includes directions lying on a proper face and the n=1 case (no y variables). This proves the claimed equivalence.

Consequences: the original Yao parts 1 and 2 follow immediately (m in D gives b<=0), without invoking the proof's replacement by the model envelope at line 623, Proposition 16.6.18, or bounded model support from 21.12.29. The former is an existing dependency interface only, not certified here; the new independent proof does not reopen approximation. The smooth chart, character decomposition (line 631, 21.9.5), convex duality and toric dictionary remain inputs; no transitive certificate. Example 21.12.36 (lines 818–830) has strict margin 1/2 in the positive tropical direction and is consistent. At the boundary on P^1, D={0} and m=1 yield a divergent integral, since the positive direction has gap exactly 1. This is a sharp threshold example, not a counterexample to the printed weaker statement.

## POME-TORIC-CHARACTER-NEWTON-TUBE-GROWTH-001

Severity low; **verified conditional deduction**; no theorem error. Same Corollary 21.12.35 and paths. Let d=dim D. In a fixed Euclidean norm there is a constant C depending only on the fan and the norm such that every admitted m lies within C of kD, independently of k and phi. Indeed for a point outside kD the unit separating normal from its nearest point realizes the distance as <m,v>-h_{kD}(v). Write -v=sum a_i u_i in a maximal cone, a_i>=0, sum a_i>0. The sums of coefficients for unit v are bounded by a uniform C, because there are finitely many bases. The strict criterion implies the distance is less than that coefficient sum. This sharpens the proof's strict-exclusion argument at 756–786 but uses its same geometry.

For the dimension, distinct characters are linearly independent and each admissible weight space is one-dimensional (line 631). The admissible lattice points lie in the fixed-radius tube around kD. Unit lattice cubes centered there have disjoint interiors and are contained in the tube with radius increased by sqrt(n)/2 in lattice coordinates. Splitting into the affine span of kD and its orthogonal complement, this enlarged tube is contained in a product of a d-ball of radius k diam(D)+O(1) and an (n-d)-ball of fixed radius. Thus

    h^0(X,L^k tensor I(k phi)) = O(k^d),

including d=0 and irrational affine spans. No positive lower bound, periodicity, or limit after k^{-d} is asserted for d<n.

If d=n, the stronger error estimate holds:

    h^0(X,L^k tensor I(k phi)) = k^n vol(D)+O(k^{n-1}).

Here vol is lattice-normalized. For clarity, the estimate follows directly from a cube argument, not a new claim of the earlier generic lattice discrepancy result. Fix a ball B(x_0,r) inside D, r>0, and a radius R greater than the tube radius plus the cube circumradius. After translating by kx_0, the enlarged set kD+B(0,R) is contained in (1+R/(kr))kD; likewise (1-R/(kr))kD is contained in the inner R-erosion of kD for sufficiently large k, by convexity and the inball. The admitted cube union is inside the enlarged set and contains the inner erosion: each point of the latter lies in a cube centered at a lattice point of kD, hence admitted by the first finding. Volumes of the two homothetic bodies differ from k^n vol(D) by O(k^{n-1}). This gives the asserted error. Constants here can depend on D; no uniform relative error over degenerating bodies is claimed. The normalization n! in 21.12.35 is retained. Downstream volume and toric energy comparisons remain valid conditional on their premises.

## Other direct reading and scope

- §21.12 lines 7–116 (setup and convention); lines 564–1029 (selected model, character, volume, energy and distance statements). The model-envelope proof at 564–593 is conditional on the named order/roof/net dictionary; not a regularization certification. In Proposition 21.12.39 (75730375E037, lines 894–982), the derivative sandwich has correct signs; the weak limit at line 945 is against bounded continuous h because all F_t have the full slope body P and identical total mass n!vol(P). This is exactly the compact-cutoff upgrade permitted by Theorem 21.11.55 (2DC9BC6F295A, lines 674–682 of `docs/sections/convex-functions-and-convex-bodies/index.html`); Lemma 21.11.57 (8DE662F4EFE6, line 706 onward) carries the n! factor. Truncation in Step 2 uses a nonnegative monotone conjugate difference. No new theorem error claimed, no full upstream verification. Other parts of §21.12 not freshly reviewed here.
- §25.8, `docs/sections/history--energy-and-geodesics/index.html`, blob 4e76610ff85fb4521ece4f159986a5d39ec16720, lines 6–9: complete direct expository reading. The distinctions between Perron envelope and metric-geodesic properties, full-mass/finite-energy requirements, and Hermitian torsion are appropriately qualified. No historical attribution removed or independently bibliographically certified.
- Current TOC `docs/chapters/index.html`: all 747 section coordinates compared with 747 unique existing matrix coordinates, no missing or extra coordinates. Legacy coverage not recast as first-ever visits.
- Demailly regularization and its dedicated Bergman, weighted L2, OT, multiscale and positivity-loss programme remain deferred-by-user. §16.17's regularization/positivity-loss programme was not audited. No build, tests, CI, website publication, source edits, or complete upstream-chain certificate. Two conditional deductions, zero confirmed false theorems, zero newly demonstrated gaps; one selected mathematical section and one whole expository section.
