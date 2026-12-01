# Bott–Chern Cartier realizations detected by point blowups

Reviewed 2026-12-01; main b6933b772f41b45918f7e25ed1afbbb1fd892272. This is an audit note, not a change to the integrated theorem or a proof-expansion registry entry. No build, tests, CI or publication. The Demailly approximation/regularization, Bergman, L2, OT, multiscale and positivity-loss programmes remain deferred-by-user.

## POME-BDIV-BC-CARTIER-ZERO-LELONG-RESIDUAL-001

Severity low; status **verified conditional deduction**, not a false printed theorem. This extends the earlier 2026-11-30 analytic-ideal point-detection result to arbitrary closed positive (1,1)-currents and to the actual cohomological Cartier condition. No assumption of analytic singularities, bounded residual potentials, Kählerness of the base, or finite divisorial support.

### Reading-edition anchors

- `docs/sections/divisorial-currents-on-compact-modifications/index.html`, blob `79d6e21f9d3784bf3761846f77f90ad075253644`: Definition 20.4.11, source DDEBA3E8 / permanent 6EC6FB71DCF4, lines 208–212; Gauduchon pairing 186–192; definition of the self-divisorial and residual current 252–263; Theorem 20.4.15, source 29CD462A / permanent 25F4A4E3755D, lines 289–310. The self-trace identification 20.4.14 (8A6E9683 / 691315D9AA1C, 267–284) invokes the excluded Bergman-based estimate and is NOT re-proved or certified. The deduction below does not require that identification.
- Theorem 20.4.18, source BA4B812E / permanent 0AD88DBD3706, lines 340–360, gives a sufficient condition with nefness. Its bounded-potential smoothing input 20.4.17 remains deferred, and no nefness conclusion is added here.
- Theorem 20.4.26, source 4D5BC429 / permanent 400A4F39FD56, lines 489–538: general trace exceptional correction is a useful comparison, but the argument below is independent of its approximation estimates.
- `docs/sections/plurisubharmonic-functions-and-singularities--lelong-numbers-and-divisorial-estimates/index.html`, blob `483b94209054b7a076757be189afb887fc37c7cf`, lines 7–10: Siu divisorial subtraction, used as an existing input. Infinite pullback of a summable divisorial series is the conclusion of 20.4.24 (AC7947F570DB, lines 469–480 of the first file); it follows from 20.4.22 and is used conditionally, not certified transitively.
- `docs/sections/lelong-numbers-and-multiplier-ideals/index.html`, blob `4da528eba15449e622c6459d970935c4b92d4f6d`, lines 7–10, explicitly records the Skoda-type implication: zero Lelong number at x implies local integrability of exp(-t v) at x for every t>0. This is a stated input, whose proof is not expanded (it is connected to the deferred programme).
- Alternative on Kähler models only: Proposition 6.52.1 (3948CB675433), `docs/sections/blowups-and-restricted-lelong-numbers/index.html`, blob `9f495608f9c3fe1000ecfa5bbcd06693058e852f`, lines 21–46; Theorem 9.65.8 (9CA80A318258), `docs/sections/projective-models-and-kahler-modifications/index.html`, blob `93218ce36b6e7b33cbe899e60ecff632a8c09964`, lines 153–154, explicitly quoted elimination for a Kähler source. Neither a general strong factorization nor an arbitrary non-Kähler-source version of 9.65.8 is inferred.

### Statement

Let Y be a connected compact complex manifold, dim Y >= 1, T a closed positive (1,1)-current, and pi:Z -> Y a smooth compact modification. Write N_Z for the sum of all divisorial Lelong components of pi^*T and R_Z=pi^*T-N_Z >= 0. Use the precise Bott–Chern Cartier convention of 20.4.11. The following are equivalent, with the indicated existing inputs:

1. Z is a Cartier realization of D(T) (with class necessarily {R_Z}_BC).
2. For every smooth compact modification g:Z' -> Z, the current equality R_Z'=g^*R_Z holds.
3. For every such g, the divisorial part of g^*R_Z is zero.
4. nu(R_Z,x)=0 for every x in Z.
5. For every point blowup b:Bl_x Z -> Z (in dimension at least two), D(T)_Bl_x Z=b^*D(T)_Z.

Equivalence of 1–3, implication 3=>4=>5 and 5=>4 use no exponential integrability. The implication 4=>3 uses the recorded local zero-Lelong exponential integrability theorem (alternatively, on Kähler Z, the quoted elimination premise and 6.52.1). In dimension one, 4 is automatic after subtracting all point atoms and modifications are isomorphisms; the empty point-blowup test is interpreted accordingly. The statement asserts no nefness of {R_Z}, no positivity of the total mass of any non-pluripolar product, and no boundedness of residual potentials.

### Proof

For any g, the pullback of N_Z is purely divisorial. Indeed, write N_Z as the increasing sum of its finite subsums (there are at most countably many nonzero terms by positive trace mass). The pullbacks of these finite subsums are divisorial, and 20.4.24 identifies their sum with g^*N_Z. The generic coefficients of a summable positive divisorial series are exactly the coefficients of its prime divisors: distinct prime divisors carry mutually singular trace measures, and the coefficient restriction statement in 5.38 gives the result. Thus divisorial subtraction and additivity give

    N_Z' = g^*N_Z + N(g^*R_Z),
    R_Z' = g^*R_Z - N(g^*R_Z).

Here N(U) means the divisorial part of the closed positive current U. Since R_Z has zero generic divisorial coefficients on Z, N(g^*R_Z) is supported on the finitely many exceptional prime divisors of g. It is effective. This derivation uses only closed positive current calculus and summable pullback, not a regularization of T.

Take Bott–Chern classes. If Z realizes D(T), the effective exceptional current N(g^*R_Z) has zero class. Pair it with a Gauduchon metric on Z': the pairing is zero by integration by parts, yet strictly positive for a nonzero positive current. It follows that the correction is zero as a current. This proves 1=>3 without requiring independence of the exceptional divisor classes, and the displayed identity proves 3=>2=>1. It also proves the equivalence for any individual g.

For a point x in a manifold of dimension >=2, let b be its blowup and F the exceptional divisor. In fact the coefficient of N(b^*R_Z) along F equals nu(R_Z,x). Here is a local proof with the squared-log convention. Let v be a local psh potential around x=0. For every c<nu(v,0), the logarithmic growth bound v(z)<=c log|z|^2+O(1) pulls back in a blowup chart z=(s,s w) (after a coordinate permutation) to a bound by c log|s|^2+O(1) on relatively compact subcharts, giving nu(v circ b,F)>=c. Conversely, if a=nu(v circ b,F), divisorial subtraction makes v circ b-a log|s|^2 locally psh, hence locally bounded above. A finite family of relatively compact blowup subcharts covers the compact exceptional projective space; in these charts |z|^2=|s|^2(1+|w|^2) and the latter factor is uniformly bounded above and below. Pushing the local upper bounds down on a punctured ball gives v(z)<=a log|z|^2+C. Thus nu(v,0)>=a. This proves the exact formula

    D(T)_Bl_x Z = b^*D(T)_Z - nu(R_Z,x) {[F]}_BC.

The equality is a class identity, with a corresponding equality of residual currents. Its exceptional class cannot vanish if the coefficient is positive (Gauduchon pairing). This proves 5=>4; 4=>5 is immediate. It also proves 3=>4. This is a generalization of the earlier analytic residual-ideal computation c ord_x(J_res), not a re-count of that special case.

To prove 4=>3 for arbitrary modifications, take any exceptional prime F on Z' and let a=nu(g^*R_Z,F). Choose a smooth generic point of F where the Jacobian of g equals s^k times a nowhere-zero holomorphic factor, k a nonnegative integer, and let v be a local psh potential of R_Z near the image of that point. By hypothesis nu(v, image)=0, so exp(-t v) is locally integrable for every t>0 by the stated input. On a sufficiently small coordinate polydisc upstairs, the degree-one change of variables, away from analytic null sets, gives

    integral exp(-t v circ g) |Jac g|^2 < infinity.

If a>0, Siu subtraction yields v circ g<=a log|s|^2+C on a smaller polydisc. Consequently the integral is bounded below by a positive multiple of the integral of |s|^(2k-2ta) against area in the normal variable and Lebesgue measure in the other variables. This diverges whenever ta>=k+1, a contradiction. Hence every exceptional coefficient vanishes. Nonexceptional coefficients were already zero. No uniform discrepancy bound, sequential compactness, or interchange of an infinite set of modifications with a limiting procedure was used.

For Kähler Z an alternative proof avoids the exponential-integrability input: apply 9.65.8 to the inverse meromorphic map Z dashrightarrow Z', giving a finite smooth-center blowup tower from Z dominating Z'. By 6.52.1 zero point Lelong numbers persist along that tower. A nonzero divisorial coefficient on Z' would persist on its strict transform upstairs (the dominating modification is biholomorphic at a generic point of that divisor), a contradiction. The external elimination premise is retained, not proved here.

### Nonanalytic example: Cartier even with unbounded residual potentials

On P^2 let sigma be the Fubini–Study form in the book normalization and let H be a hyperplane. Put g=log(|s_H|^2_h)<=0 for the standard Hermitian metric, so sigma+dd^c g=[H]. For 0<alpha<1 set chi(t)=-(1-t)^alpha on t<=0 and v=chi(g), with the natural -infinity value on H. The derivative satisfies 0<chi'<=alpha<1 and chi''>0. Off H the chain rule gives sigma+dd^c v >= (1-chi')sigma. Equivalently apply convex composition locally to max(g,-j), then pass to the decreasing limit; each approximant is sigma-psh by the convex increasing derivative bound, and the limit is not identically -infinity. Thus T=sigma+dd^c v is closed positive.

On any smooth modification, locally g circ pi is a finite nonnegative sum of squared logarithms of local divisor equations plus a smooth term (pullback of the section). Along a generic point of any prime divisor the growth is at most a finite logarithmic order, so chi(g circ pi) has zero logarithmic slope there. In particular N_Z(T)=0 for every Z, D(T)_Z={pi^*sigma}_BC, and Y itself is a Cartier realization. Yet v is unbounded below and has a pole along H, with zero Lelong number at each point (directly from its slower-than-logarithmic growth in a normal direction). It cannot have analytic singularities: a nontrivial analytic ideal vanishing at a point has strictly positive logarithmic order there. This directly separates the Cartier condition from the analytic-singularity and bounded-potential sufficient conditions; the example does not depend on the exponential-integrability proof or the omitted approximation programme.

### Independent proof simplification for 20.4.15

Its printed proof uses the self-trace identification 20.4.14 and Theorem 20.4.5 to prove pushforward compatibility of N_Z(T). That use can be bypassed: every prime divisor on Z' is strict transform or exceptional; the strict-transform generic Lelong numbers coincide with those on Z, and exceptional integration currents push to zero by codimension. Since the finite-mass divisorial sums converge as currents, proper pushforward commutes with their limits. Thus g_*N_Z'=N_Z directly, and g_*g^*pi^*T=pi^*T as in the printed proof. This supplies an independent conditional proof of the compatibility part of 20.4.15, leaving 20.4.14 and its deferred proof untouched. Additivity and identification on Kähler models are unchanged. No new printed theorem error or proof gap is asserted.

## Coverage and disposition

New direct nonexcluded review: 20.4 lines 252–263 and 289–310, with 267–284 as dependency-only (excluded proof not reopened); lines 158–242, 469–480, 489–553 revisited as premises, 340–360 and 554–613 compared to the previous analytic-only result. Selected 6.52.1, 9.65.8, 5.38 lines 7–10 and 6.6 lines 7–10 as interfaces only. Historical first visits not asserted. No whole-section increment or complete transitive certificate; one new conditional deduction and proposed proof simplification. The prior analytic-ideal point test and coefficient TV identity are not re-counted. Proposed placement: after 20.4.15 or 20.4.18, with exact premises identified; no source, permanent tags or published files changed.
