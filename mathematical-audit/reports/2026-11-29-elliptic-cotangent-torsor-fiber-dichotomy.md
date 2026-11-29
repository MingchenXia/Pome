# Elliptic cotangent torsors: exact regular-fiber dichotomy and holomorphic convexity

Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit parent: 21a2842dd3e7dac872d48ea94cbbdd6085777b45. Date: 2026-11-29.
No production changes. Both findings are new deductions rather than printed theorem errors.

## Scope and anchors

* Whole direct conditional review of §12.30, mathematical lines 7–181, `docs/sections/a-gauduchon-variational-volume--orders-of-degeneration-at-the-nef-boundary--cotangent-torsors-on-split-elliptic-ruled-surfaces/index.html`, blob `2a3e0f45924a48f701cf8de0526f0945824c0574`. Earlier selected lines 147–153 and 170–180 retained as overlap. Lemmas 12.30.1–3 (permanent D4DAF3EEB0E9, 68FEC9C7A0BC, 1F38B2F1E2A7); Theorem 12.30.4 (source E67E3A05, permanent E1118C06F481), lines 122–181.
* Selected repeat dependency §12.29, lines 20–45 and 107–175, `docs/sections/a-gauduchon-variational-volume--orders-of-degeneration-at-the-nef-boundary--punctured-line-bundles-and-elliptic-quotients/index.html`, blob `4fa612ad6d54f1beac99dc3e02392a20e7a272ed`. Lemma 12.29.1 (source F5606599, permanent 2BAAA2E519DE); Proposition 12.29.3 (source 8F085386, permanent 01B10D72D8CF).
* Statement-only dependency §9.29.1, line 8, `docs/sections/separation-strict-exhaustions-and-coverings--discrete-holomorphic-jets-and-the-stein-criterion/index.html`, blob `05395f62951e3f992ef7b105424a5f1fe22d4947`, source 24E0701D, permanent 17CC905E00B7. No reopening of its weighted analytic proof or excluded programme.
* Whole historical exposition §25.9, lines 6–12, `docs/sections/history--sections-convexity-and-non-archimedean-geometry/index.html`, blob `5b186b1cb452407218e73d4a733652d22ac63bf2`. Attribution and the distinctions between the lattice normalization, boundary mass and NA hypotheses retained. Real analytic principalization remains an explicitly identified geometric input, not a proof certified in this run.

## POME-ELLIPTIC-TORSOR-REGULAR-FIBER-DICHOTOMY-001

Severity low; verified conditional deduction (Stein assertion conditional on the already stated internal jet criterion). Anchors: 12.29.3 lines 117–145 and 12.30.4 lines 122–126, 144–178. Neither printed statement is false.

Use precisely the quotient in 12.29.3: E=C/(Z+Z tau), A a line bundle of positive degree, kappa nonzero, K complex, Q the complement of the diagonal in P1 x P1, sigma=x1 w0/Delta. On a regular fiber sigma=a, a not in {0,-1}, Q_a=C^* with coordinate t, y=a/t. Write L=K+kappa a. The fiber F_a of the quotient is

    (C_z x C_u x C_t^*) / Lambda,
    (z,u,t) -> (z+m tau+n, u+m L, b_lambda(z)t).

If L=0 this is C x A^times. It is not holomorphically convex by 12.29.1 (the closed slice u=0 suffices). If L is nonzero, put

    S_L=(C_z x C_u)/Lambda,
    (z,u) -> (z+m tau+n,u+m L).

The invertible complex-linear coordinates (z-tau u/L,u/L) send the lattice to Z^2, so exponentiating both coordinates by exp(2 pi i .) gives a biholomorphism S_L=(C^*)^2. Let p:S_L->E be induced by z. Then F_a is the punctured total space of p^*A: the bundle transition is precisely b_lambda(z), and the local trivializations of the quotient identify the fibers without making any choice of a global logarithm.

For clarity the strict exhaustion can be proved directly rather than assuming a bundle-trivialization theorem over a Stein base. Choose on S_L the smooth strictly psh proper function psi=sum_j(|w_j|^2+|w_j|^(-2)), and a smooth Hermitian metric on p^*A. On the punctured line bundle let ell=log |t|_h^2. Its complex Hessian is the pullback of a smooth real (1,1)-form C on S_L. There is a smooth increasing convex chi on [0,infinity), with chi' >= 1, such that chi'(psi) dd^c psi dominates |C| in the sense that chi'(psi)dd^c psi +/- C are strictly positive. Indeed on each compact integer sublevel of psi the largest absolute relative eigenvalue of C is bounded; take a smooth nondecreasing majorant of these increasing bounds plus one, allowing one extra sublevel, and integrate. Define

    H = chi(psi) + sqrt(1+ell^2).

For f(s)=sqrt(1+s^2), |f'|<=1 and f''>0. Thus dd^c H is a strictly positive horizontal form plus the nonnegative chi'' term and a positive multiple of i partial ell wedge barpartial ell. On a nonzero vertical tangent, partial ell is nonzero (in a fiber chart it is dt/t), so H is strictly psh everywhere. A bounded H-sublevel has base in a compact psi-sublevel and fiber norm bounded both above and away from zero. It is closed in a compact annulus bundle, hence compact. Therefore H is an exhaustion.

The internal 9.29.1 jet criterion supplies separation of any two points and local holomorphic coordinates (first-order jets). It also gives holomorphic convexity: a noncompact closed hull of a compact set contains a sequence escaping every compact sublevel of H, a closed discrete set on which the theorem gives a global function with unbounded values, a contradiction. Hence F_a is Stein. Only the statement of 9.29.1 is used; its upstream proof is not certified here.

Consequently for a not in {0,-1}, F_a is Stein exactly when K+kappa a is nonzero. In particular when K is 0 or kappa every regular fiber is Stein, even though the full Z is not (as strengthened below). For other K there is precisely one non-Stein regular fiber. This is a fiberwise assertion, not a claim that a morphism with Stein fibers is Stein, and no claim is made about smoothness or Steinness of the reducible exceptional fibers outside the indicated cases.

Proposed addition beside 12.29.3; transfers to 12.30.4 by kappa=2 pi i d rho. No change to either theorem or tags.

## POME-ELLIPTIC-TORSOR-ALL-PARAMETER-NONCONVEXITY-001

Severity low; verified conditional deduction. Anchors: 12.29.3 lines 133–147, 169–175; 12.30.4 lines 175–180. The existing exceptional-parameter argument proves nonseparability; we strengthen it to failure of holomorphic convexity for all parameters.

For K not in {0,kappa}, the existing regular resonant fiber supplies a closed copy of A^times (12.29.1). For K=0 take the closed subset of Q defined by w=[0:1], so x=[1:t] and t ranges over C; sigma=0 identically. The lattice action on z,u,t is (z+lambda,u,b_lambda(z)t). Thus its image with u=0 is a closed copy of the full positive line bundle A. For K=kappa take x=[0:1], w=[1:y_infty], where y_infty ranges over C. Then sigma=-1 and y_infty transforms as b_lambda(z)y_infty. The same argument gives a closed copy of A. The subsets upstairs are closed and invariant; their quotient images are closed by the definition of quotient topology, and the displayed coordinate charts identify their complex structure.

Every holomorphic function on the total space of A is constant. Indeed its Taylor coefficients along the zero section are sections of A^(-j) for j>=0; for j>0 these bundles have negative degree, hence have no nonzero holomorphic section. The constant coefficient is constant on the compact connected base. The fiberwise entire expansion proves the assertion on all of A. Hence every global holomorphic function on Z is constant on this closed noncompact copy of A; the hull in Z of any point of it contains the whole copy and is noncompact. This proves non-holomorphic-convexity of Z for every K, not merely failure of Steinness or separability. The same holds for the corresponding cotangent torsor in 12.30.4.

The positive-degree hypothesis is essential to the Taylor argument; no assertion for degree-zero line bundles is made. In the exceptional cases the closed copy of A may contain many compact graphs of sections; no claim that the zero section is the only compact curve is intended. No dependence on Demailly approximation is used.

## Direct audit of the remaining §12.30 steps

* 12.30.1 lines 20–45: with z_i-z_j=m_ij tau+n_ij, transport of the zero lift from chart j to chart i shifts by m_ij, giving the displayed cocycle. If a lift existed, its derivative would be entire lattice-periodic and constant; period 1 forces that derivative to vanish, contradicting the tau increment. The spanning statement uses Serre duality for the compact curve.
* 12.30.2 lines 50–66: the factor logarithmic derivative is -2 pi i d m. The flat degree-zero twist construction is conditional on the scalar Poisson solvability on the torus and the Chern-connection identities; no new proof of those upstream statements is asserted.
* 12.30.3 lines 80–117: the relative Laurent calculation leaves dt/t as the unique cohomology generator; base-dependent scaling does not alter the relative residue. The displayed Leray and long exact sequences give the two-dimensional group, with the nonzero fiber class represented by -dt/t. Leray, curve cohomological dimension and the local direct-image calculation are used as stated.
* 12.30.4 lines 132–170: gluing y_infty=-t^2 y-rho t sends the first zero to y_infty=-rho t, so the second zero minus it is rho t dv=rho dv/v. In the infinity chart v y_infty=-ty-rho gives the printed sign in the u increment. On base overlaps v_j/v_i=b_ij, so the logarithmic cocycle has exactly the displayed plus sign. Mixed overlaps follow by addition. The maps in lines 172–178 agree by substitution and have determinant nonzero. The final normalization of a functional on the distinguished O_M yields the affine torsor using the stated quotient projectivization convention; changing the sign of the dual class does not affect nonzero fiber restriction.

No newly confirmed false printed theorem or demonstrated proof gap. Two new deductions, one whole direct conditional mathematical section (§12.30), one selected repeat (§12.29), one dependency statement (§9.29.1), one whole historical exposition (§25.9). No historical first-visit or complete transitive-chain claim. No tests, builds, CI, publication, main/registry/source/permanent-tag changes. The excluded regularization/Bergman/L2/OT/multiscale/positivity-loss programmes remain deferred-by-user.
