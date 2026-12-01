# Remmert–Stein: exact finite-fiber closure and continuous multiplicities

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: a1066a002908651340a09024c307e889f50f3a07.
Finding: **POME-REMMERT-STEIN-FINITE-FIBER-CYCLE-CLOSURE-001** — low / verified conditional deduction; proposed proof simplification, not a false printed theorem.

## Source and actual coverage

Integrated reading edition: [§9.7](../../docs/sections/complex-spaces-and-modifications--proper-images-and-relative-principalization/index.html), blob b44fe157b8c01363da7799990b8ef6ed82525553 on the reviewed main (all line numbers below are physical lines on main, not audit branch). Theorem 9.7.1 (Remmert–Stein), source 0F946B01, permanent B1493CF698A6, line 11; Theorem 9.7.2 (Remmert), source 7AC95C77, permanent 0FC675348681, line 16; shared proof lines 21–69. New direct conditional reading lines 7–85, with particular attention to projection choice (28–32), compactness at the vertical boundary (34), good base and bounded extension (36–48), and polynomial equations and closure (50–60). Lines 62–66 (proper mapping induction) and 71–85 (composition and adapted definition) directly read. The prior §9.7.5 relative principalization finding remains as recorded; lines 89–127 not re-audited here. No historical first-visit or whole-section/transitive certificate asserted.

## Exact closure without the second shrinking

The original proof constructs a ball B' in C^s, a ball B'' in C^d (d=N-s), and a dense connected open good locus G in B'. It establishes that the pure s-dimensional Z has a q-sheeted covering over G, q>=1 (line 48), that the part over G is dense in Z in the cylinder (line 46), and that (Z union A) avoids the vertical boundary over the closed base ball (line 34). Shrink the initial balls inside the original coordinate neighborhood as in that proof. For each linear functional lambda in (C^d)* the monic degree-q polynomial
\[
P_\lambda(b,T)=\prod_{z\in Z_b}(T-\lambda(z)),\qquad b\in G,
\]
extends coefficientwise to B' (lines 50–56, using 9.2.9). The coefficients are also polynomial in lambda. Let W be the common zero set of P_lambda(b,lambda(z)) for every lambda, as already constructed at line 56.

**Claim.** W is precisely the closure of Z in the *original* open cylinder B' x B''. No second shrink, decomposition of W into irreducible components by dimension, or application of the finite-map openness lemma 9.5.5 is needed to identify this closure. Moreover W is proper over B' with finite fibers, and its fibers carry a uniquely determined continuous unordered q-tuple counting multiplicities.

Proof. Fix b in B'. Choose b_j in G tending to b (ordinary sequences are legitimate in these finite-dimensional metric spaces). For each j order the q points of the fiber arbitrarily as z_{j,1},...,z_{j,q}. By compactness of the finite product of the closed vertical ball, a subsequence converges coordinatewise to w_1,...,w_q. Each (b,w_l) is a limit of Z. Since Z union A is closed in the coordinate neighborhood and avoids the vertical boundary, all w_l belong to the open vertical ball. Taking coefficients to the limit gives, simultaneously for every lambda,
\[
 P_\lambda(b,T)=\prod_{l=1}^q(T-\lambda(w_l)).
\]
No diagonal extraction in lambda is used: convergence of the same finite tuple implies this identity for every fixed lambda.

Each (b,w_l) lies in W. If z is different from every w_l, choose lambda outside the finite union of proper hyperplanes {lambda: lambda(z-w_l)=0}. Then P_lambda(b,lambda(z)) is nonzero. Thus W_b is precisely the support of the tuple. All its points are limits of points of Z over G. Conversely, the analyticity (hence relative closedness) of W and its equality with Z over G, together with the density established at line 46, imply that the entire closure of Z is contained in W. The two inclusions prove the claim in the original cylinder. Properness follows by the same compact inverse-image argument as line 34, now applied to the closure; there are no boundary points and every fiber has at most q points.

If a second convergent choice of tuples produces w'_1,...,w'_q, choose a single lambda injective on the finite union of their supports. Equality of the monic polynomials implies equality of the multiplicities at every point of that union. Hence the unordered tuple is canonical, independently of the sequence, subsequence or ordering. The tuple map B' -> Sym^q(B'') is continuous: locally its values are contained in Sym^q(K) for a compact K inside B'' by the boundary avoidance and compactness argument. For any convergent base net, every cluster tuple in this compact Hausdorff symmetric product gives the polynomial of the limiting base point, hence is the unique tuple already identified there. Compactness and uniqueness imply convergence; no sequential compactness of an abstract net-indexed space is assumed. Equivalently one may use the quotient metric of the finite permutation group on the finite product and check sequences.

If d=0 the vertical space is a single point, q=1 on the nonempty good base, and the assertion is immediate.

## Fixed finite collection of equations

For d>=1, take distinct complex numbers t_1,...,t_M with M=q(d-1)+1, and set
\[
 \lambda_t(z)=z_1+t z_2+\cdots+t^{d-1}z_d.
\]
At each base point b, the expression P_{lambda_t}(b,lambda_t(z)) equals the polynomial in t
\[
 \prod_{l=1}^{q}\lambda_t(z-w_l)
\]
of degree at most q(d-1). Its vanishing at all M prescribed values is equivalent to its identical vanishing, hence to at least one factor vanishing identically, i.e. z=w_l for some l. Consequently W is defined set-theoretically by these M holomorphic equations, uniformly on the original cylinder. This is not a claim about generators of the nonreduced scheme ideal or a minimal number of equations.

## Holomorphic traces and multiplicities

For any holomorphic function h on B' x B'', define
\[
 {\cal T}h(b)=\sum_{l=1}^{q} h(b,w_l(b)).
\]
This is single-valued and continuous by the unordered-tuple result. It is holomorphic on G by the local graph decomposition of line 48. On relatively compact neighborhoods in B', the points in the fibers stay in a compact subset of the open vertical ball, so the trace is locally bounded. The identical successive bounded-extension argument of lines 38–44 (9.2.9 applied in reverse order to the exceptional sets) proves that it is holomorphic throughout B', with the continuous trace as its unique extension. The same applies to elementary symmetric functions of the h-values. For example the measures q^{-1} sum_l delta_(w_l(b)) converge weakly when the base converges, with collisions counted by their multiplicities. The unweighted set of distinct points does not give this continuity: the model w^2=b has two distinct points off zero and a double point over zero.

## Proof and dependency assessment

The projection's countable avoidance of proper linear subspaces (28–32), properness and finite fibers (34), successive removal of the exceptional sets (36–44), density (46), finite covering (48), and symmetric coefficients (50–56) are logically consistent conditional on their stated internal inputs. The original lines 58–60 are not refuted; the argument above replaces them by elementary finite-product compactness and polynomial separation, strengthens the closure identification, and makes the multiplicities explicit. It avoids the 9.5.5 finite-map openness dependency for this particular closure step, but does not replace that lemma elsewhere.

The joint induction at lines 22,62–66 uses P_(m-1) before R_m, then R_m and P_(m-1) for P_m. The critical image dimension bound follows from rank at most r-1 on the successive smooth strata and 9.3.15; properness of the constant-rank restriction and compactness of each fiber allow a finite union of local image submanifolds. In the nontrivial case the dense complement of the analytic inverse image of the critical image recovers the whole proper image. The reduction via resolution at line 62 uses the permitted Hironaka input 9.6.6 and the bimeromorphic nowhere-density lemma. Corollary 9.7.3 uses the proper image theorem and 9.4.1; its composition argument is consistent under those premises.

Selected dependency interfaces reread on main:
- 9.2.9 (19C933BE / AA4164301998), docs/sections/complex-spaces-and-modifications--division-and-finite-analytic-modules/index.html, lines 169–176, bounded holomorphic extension and connected complement.
- 9.3.13 (9BBFD320 / F1291FB3DBB9), 9.3.15 (A2E7BB66 / A814C831E915), docs/sections/complex-spaces-and-modifications--analytic-sets-and-their-local-branches/index.html, statement lines 322ff and 377ff, stratification and dimension estimates.
- 9.4.1 (83FB704D / F56FCBEF9522), docs/sections/complex-spaces-and-modifications--reduced-spaces-and-normalization/index.html, lines 22–29, bimeromorphic inverse images of nowhere dense analytic sets.
- 9.5.3 (EE2F6014 / F7B8B4ADF874), 9.5.5 (CB1EA559 / 776A532CD79E), docs/sections/complex-spaces-and-modifications--analytic-curves-and-finite-maps/index.html, lines 54–61 and 83–90, compact analytic fibers and finite-map openness (the latter bypassed here).

These are interface checks, not complete independent proofs of all inputs. Direct dependents: the Remmert part of the simultaneous induction and the proper bimeromorphic composition Corollary 9.7.3 (source 19CFADE0 / permanent 390229269CD2), and indirectly all later applications to proper images; no statement, convention, source attribution, or tag need change. Proposed patch: replace the closure paragraph at lines 58–60 with the finite-tuple argument; optionally append the finite-equation and trace observations. Keep historical attribution.

One new conditional deduction/proof simplification; no newly confirmed false theorem, demonstrated proof gap, whole-section increment or complete upstream certification. Demailly approximation and all specified Bergman/L2/OT/multiscale/positivity-loss programmes remain deferred-by-user. No tests, builds, CI or publication. Production source, permanent tags, registry and main remain unchanged.
