# Uniform numerical twists of ordinary Okounkov bodies (2026-12-01)

Main reviewed: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit branch starting head eabcd19cd3c0a66db59f51df1891e1fdf837ba83. No production changes.

## POME-OKO-UNIFORM-NUMERICAL-TWIST-SANDWICH-001

Severity low; verified conditional deduction and proposed internal proof expansion for the citation-only Proposition 19.4.9 (not a false theorem). Also strengthens Proposition 19.4.12, which is correct as printed. Exact source: docs/sections/the-theory-of-okounkov-bodies--algebraic-partial-okounkov-bodies/index.html, blob c661e264cab0995a2a344453039940028feff8e0, lines 121–122 (sgpt:54A6D63A, permanent 572B003B2680), 175–209 (sgpt:ADB3B184, permanent 1ED4AF0D9A23); setup 7–22, 49–53; 19.4.7 at 59–108 (sgpt:32BC1D4A, permanent 632B1323B741).

Let X be connected smooth projective, L big, nu a fixed normalized full-rank flag valuation, T any fixed line bundle. Write P for an arbitrary numerically trivial line bundle, not necessarily in Pic^0, and write Delta_{k,T tensor P}(L) for the normalized convex hull of the values of H^0(X,L^k tensor T tensor P) excluding zero.

**Claim.** There exist a positive integer a and a fixed vector b in Z^n, independent of P and k, such that for every sufficiently large k,

$$
(k-a)\Delta_{k-a}(L)+b
\subset k\Delta_{k,T\otimes P}(L)
\subset (k+a)\Delta_{k+a}(L)-b.
$$

In particular all these spaces are nonzero for all sufficiently large k, uniformly in P, and

$$
\sup_{P\equiv 0}d_H(\Delta_{k,T\otimes P}(L),\Delta_\nu(L))\longrightarrow0,\qquad
\sup_{P\equiv0}\left|k^{-n}h^0(X,L^k\otimes T\otimes P)-\operatorname{vol}\Delta_\nu(L)\right|\longrightarrow0.
$$

The result holds on a fixed smooth projective flag model for an arbitrary full-rank valuation equivalent to a flag valuation, using that model's section convention (19.3.1–3), pullback of line bundles and sections, and a fixed integral triangular change of coordinates. This reduction is conditional on the cited flag-realization theorem CFKLRS17 and existence of the model; no claim to have proved that external input. No assertion about arbitrary degree-dependent twists of nonzero numerical class or a universal O(1/k) rate.

### Proof

1. Numerically trivial twists admit smooth zero-curvature metrics. For clarity this includes torsion in the integral Chern class. Use an ample Kähler representative omega and any curvature representative alpha of c1(P). By numerical triviality, the intersections alpha omega^{n-1} and (for n>=2) alpha^2 omega^{n-2} have zero integral. The latter is the degree of P on the one-cycle represented by P times n-2 ample divisors; write P as a difference of two very ample divisors and take generic complete intersections to justify the cycle computation. This uses the usual compatibility of Chern-form and algebraic divisor intersections as a premise, not a newly certified theorem. For n=1 only the first integral is needed. The scalar trace equation (Lemma 10.2.5 and Lemma 10.2.12) gives a smooth real f for which beta=alpha-dd^c f has zero trace with respect to omega, since the trace has mean zero. At each point diagonalize beta in an omega-unitary basis with real eigenvalues lambda_i. For n>=2, beta^2 omega^{n-2}/omega^n=((sum lambda_i)^2-sum lambda_i^2)/(n(n-1))=-sum lambda_i^2/(n(n-1)). Its integral is zero by Stokes, so beta=0. For n=1 trace zero already gives beta=0. Changing the metric weight by -f gives a zero-curvature Hermitian metric. This argument does not identify numerical triviality with Pic^0.

2. Let x be the terminal point of the flag. A single sufficiently positive line bundle H can be chosen so that for every P as above, both H tensor T tensor P and H tensor T^{-1} tensor P^{-1} have a holomorphic section nonzero at x. Here is a proof using the already printed smooth-point blowup argument, not an analytic multiplier-ideal generation theorem. Fix a positive bundle A with metric and put H=A^N. On the blowup pi:Z->X at x with inverse-image divisor E, choose the fixed curvature eta_0 of O(-E) with eta_0+C_0 pi^*omega_A>0 as in Proposition 10.41.1. For B=A^N tensor T^{+/-1} tensor P^{+/-1}, the bundle K_Z^{-1} tensor O(-E) tensor pi^*B has curvature
$$
n(\eta_0+C_0\pi^*\omega_A)+\pi^*((N-nC_0)\omega_A-\mathrm i\Theta(K_X)\mathbin{\pm}\mathrm i\Theta(T)).
$$
Use unscaled curvatures as in that proposition. The P term is zero. For N large the second summand is semipositive for either sign, while the first is positive. Corollary 10.33.14 and the canonical-bundle/Dolbeault identification give H^1(Z,O(-E) tensor pi^*B)=0. The exact restriction sequence to E implies that sections of pi^*B surject onto H^0(E,pi^*B|_E)=B_x. For n=1 the blowup is the identity and E is the point. Proper modification and normality identify H^0(Z,pi^*B) with H^0(X,B). Hence there are sections h_+(P), h_-(P) respectively of H T P and H T^{-1} P^{-1}, both with valuation zero. The same fixed N works for all P. If X is a point, everything is immediate.

3. Bigness gives a nonzero section s of L^a tensor H^{-1} for some fixed positive a. Set b=nu(s). The products s h_+(P) and s h_-(P) have exactly this fixed valuation and belong respectively to L^a T P and L^a T^{-1} P^{-1}. Multiplication gives two injections
$$
H^0(X,L^{k-a})\longrightarrow H^0(X,L^k T P)\longrightarrow H^0(X,L^{k+a}).
$$
The multiplicative valuation identity gives the claimed two inclusions, before taking convex hulls as well as after taking them. All multiplication maps are injective because the variety is integral and the multiplier is nonzero. By 19.4.7 and Theorem 19.2.5 the outer normalized bodies converge to the same compact convex body, after the factors (k +/- a)/k and translations +/- b/k. If A_k subset B_{k,P} subset C_k and both outer compact sets converge in Hausdorff distance to D, then d_H(B_{k,P},D)<=max(d_H(A_k,D),d_H(C_k,D)), independently of P. This proves the first convergence. The same injections bound h^0 between the two ordinary section dimensions. One-dimensional leaves and Theorem 19.2.5 give the normalized limits of those dimensions, proving the second convergence.

4. For L' numerically equivalent to L, put T=O and P_k=(L' tensor L^{-1})^k. Then the middle body is exactly Delta_k(L'); taking limits proves Proposition 19.4.9. This supplies a proposed internal argument retaining the historical LM09 attribution, not a claim that LM09 or the other premises have been independently proved. No sequential compactness of Pic^0, no exchange of a supremum and limit, no regularization, no Bergman estimates.

### Dependencies and proposed integration

- 19.3.1–3, integrated docs/sections/the-theory-of-okounkov-bodies--flags-and-valuations/index.html, blob 9190d2ae0d3e51ca0ca965000cb9b5b2ec965c85, lines 8–43: normalized flag and zero value of a local unit; CFKLRS17 external flag realization.
- 10.2.5, 10.2.12 and 10.2.15, docs/sections/global-potentials-and-positive-cohomology-classes--the-trace-equation-and-global-potentials/index.html, blob 8db0aa2960dfb97251c55cb95fc4c78d5771fa02, lines 169–175, 330–376 (selected interfaces); trace solvability and mean-zero normalization.
- 10.41.1, docs/sections/jets-integral-curvature-and-projective-embeddings--blowup-vanishing-and-small-projective-embeddings/index.html, blob b73726f6a164aff26a488453d5cd10db6153948f, lines 10–65: smooth point blowup curvature and vanishing; 10.33.14, docs/sections/vector-bundles-connections-and-extensions--vector-bundle-curvature-and-compact-dolbeault-estimates/index.html, blob 99198f7b7c618ddefbf4cb21e0c5a0ef8a9c083c, lines 187–191: smooth positive-bundle vanishing. These are conditional internal interfaces, not certified upstream chains.
- 19.2.5 canonical page docs/tag/37D86D761E81/index.html, blob 068d540daf703ae139f606915de7cb8a3bcdb9d1, lines 6–24, source sgpt:289292E3: Hausdorff and counting theorem; earlier conductor and lattice-index repairs remain audit proposals, not asserted integrated.
- Standard algebraic big-bundle fixed-twist nonemptiness, Chern/intersection compatibility, and normal proper birational descent of sections are used as premises. Preserve all existing references and tags. The ordinary numerical-invariance result is the direct target; ordinary fixed-twist asymptotics and any later use of the numerical class of an ordinary Okounkov body benefit, but partial bodies with changing singular metrics are not certified by this argument.

### Coverage and status

Selected direct re-review of 19.4 lines 7–245 (ordinary sections and analytic-divisor statements only; the existing 19.4.11 ceiling/lattice proof repair and 19.4.7 pole-clearing result were found in the ledger and are not new findings). In particular the previous curve-only uniform Pic^0 bound (2026-11-15) is not recounted; the new deduction concerns arbitrary dimension and all numerically trivial twists and gives the finite-degree sandwich. The 19.4.16 proof, its quasi-equisingular approximation, multiplier-ideal generation programmes and associated analytic reductions were not reopened; the later 19.4.43 integrality gap remains unchanged. 19.4.10 has the unnumbered-tag legacy printed locator 10.38 at line 128; this is a presentation observation only, do not rename or create tags in an audit branch. No new mathematical false statement asserted, no new demonstrated proof error, one new conditional proof expansion/strengthening, zero complete upstream certificates. The earlier selected whole-section history is retained; no first-visit or whole-section increment is claimed.

Freshly read main, AGENTS.md, documentation/proof-expansions.md, and branch LATEST.md and README.md. Compared 747 actual section locators from main docs/index.html with 747 unique matrix coordinates, no missing or extra. Excluded Demailly/regularization/Bergman/L2/Ohsawa–Takegoshi/multiscale/positivity-loss programme deferred-by-user, not resolved. In particular 16.17's introduction identifies a geodesic-jet joint-Hessian smoothing/positivity-loss programme and is not reviewed here. No tests, builds, CI, website publication or production edits.
