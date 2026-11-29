# Smooth-center Lelong coefficients and the endpoint exponential damping moment

Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Audit parent: `11935806cc35875747d2b15ab3a416bbc1a23d89`. Date: 2026-11-29. This is an audit-only note, not a change to the reading edition.

## Scope and anchors

- `docs/sections/lelong-numbers-and-multiplier-ideals--analytic-lelong-level-sets-and-generic-values/index.html` (blob 065f6d9e1c1a81950ac83247f6f370c39c3796ef): line 7, statements and nonexcluded arguments at lines 60–157. In particular Example 6.9.4 (64–72), Siu Theorem 6.9.5 (source 3559E128, permanent 946909269108, 77–103), Proposition 6.9.7 (source 9074075E, permanent 3E1F53764C07, 108–131), Proposition 6.9.8 (source D2789A78, permanent B720E73C2654, 136–157). The multiplier-ideal order lemma 6.9.1 and its extension/coherence proof, and the dependent integrability argument 6.9.3, are not reopened or certified. The order estimate is an opaque premise for the remaining Siu argument.
- `docs/sections/complex-spaces-and-modifications--blowups-and-resolution/index.html` (blob f452f4b1abe5cdfe348ae11fcd934febcfdd570b), 9.6.3, permanent 865FE5EC97E6, lines 50–73: checked chart formula, smooth divisor, projective fibers, and Jacobian. Other resolution arguments not recertified.
- `docs/sections/equations-with-prescribed-singularities--local-holder-continuity-in-a-big-background/index.html` (blob dac69f16acb822663bd2262d36976cf17bdcc9ad): 15.17.1 (source CFD39760, permanent D662421F3436, 11–19 statement; 37–74 conditional estimate algebra only), 15.17.3 (source 779CEE41, permanent D11439C1393F, 76–114), 15.17.4 (source B67C1123, permanent 64893D9DABFE, 119–132). Regularization input 5.42.10 and the smoothing/gradient estimates remain deferred-by-user; no claim of reproof.
- `docs/sections/equations-with-prescribed-singularities--stability-above-a-strict-barrier/index.html` (blob 2a884ceafcc821213e77ad5d9e70d69fe35475bb), 15.15.3, permanent 131F17206F6A, lines 76–100: common reference, uniform compactness, weak density convergence. `docs/sections/equations-with-prescribed-singularities--minimal-singularities-in-an-arbitrary-big-background/index.html` (blob 4805502723e87defe8ae12616a3d2d550fb8dd75), 15.16.5, permanent DA20F7BB0188, lines 146–168, and 15.16.7 statement at 192: normalization and scalar uniqueness interface. No upstream-chain certification.
- `docs/sections/multiplier-ideal-envelopes-and-goodness--the-kahler-characterization/index.html` (blob b24886056e3f78ae5322ccb763a0e4dc8c2272eb), §18.3, lines 7–16: entire introductory exposition read; it explicitly assumes positive mass and closed big background, distinguishes multiplier-ideal volume from ordinary-type Hermitian upper/lower volume. The equivalence of 18.1.2 is only cited, not re-certified.

## POME-SMOOTH-CENTER-LELONG-EXCEPTIONAL-COEFFICIENT-001

Severity: low. Status: verified conditional deduction, not an error in 6.9.8. Proposed addition: immediately following the point-blowup assertion in 6.9.8, allow any connected closed smooth center of positive codimension. Affected interfaces: divisorial valuation definitions in 6.9.7 and the blowup chart proposition 9.6.3. No change to permanent tags.

Let X be a complex manifold, C a nonempty connected closed complex submanifold of codimension r>=1, and phi a weight as in 6.9.8. Let pi:Y=Bl_C X -> X, E=pi^{-1}(C), using E=C and pi=id when r=1. Then
```tex
\inf_{q\in E}\nu(\varphi\circ\pi,q)
=\inf_{x\in C}\nu(\varphi,x).
```
Both infima are the generic values under 6.9.7. The equality itself only needs the local growth characterization and the smooth blowup charts; it does not need an approximation theorem.

Proof. Write a for the right infimum and b for the left. The first half of 6.9.8 (the uniform-ball estimate at lines 145–146) gives phi(z,w)<=a log|w|^2+O(1) near every point of C in adapted coordinates C={w=0}. In pivot i of the blowup, w=t(1,v) after permuting components, and |w|^2=|t|^2(1+|v|^2). The pulled-back weight is therefore <=a log|t|^2+O(1) near every q in E. Since |t| is bounded above by the coordinate distance to q, the ordinary growth characterization gives nu(phi∘pi,q)>=a. Thus b>=a.

The divisor E is connected: it is a locally trivial projective-space bundle over connected C (use the charts of 9.6.3); it is smooth and closed. Apply the same uniform-ball estimate on Y to E: near every q in E, phi∘pi<=b log|t|^2+O(1) off E. Fix any x in C. The compact fiber pi^{-1}(x) is covered by finitely many such pivot-chart neighborhoods (chosen with bounded v), and the inequality becomes phi∘pi<=b log|w∘pi|^2+O(1), uniformly on their union off E. Properness gives a neighborhood of x whose full inverse image is inside this union: the image of the closed complement is closed and misses x. The map is an isomorphism off C, so phi<=b log|w|^2+O(1) near x off C. As |w|<=|(z,w)-(z(x),0)|, the growth characterization gives nu(phi,x)>=b (the exceptional excluded set C is null; equivalently the inequality extends to the canonical PSH representative after a local bounded correction). This holds for every x, hence a>=b. This only uses compactness of each fiber, not compactness of C. For r=1 equality is immediate.

The argument is for generic coefficients, not the assertion that the pullback Lelong number is constant along E or along individual fibers. For instance on C^3 with C={z1=z2=0}, phi=log(|z1|^2+|z2|^4), generic value 1, the pivot z2=t, z1=tv gives phi∘pi=log|t|^2+log(|v|^2+|t|^2); the Lelong number at t=v=0 is 2 rather than 1. At v≠0 it is 1. All computations use the reading edition's log|z|^2 normalization.

Additional direct checks: the analytic intersection proof of 6.9.5 correctly removes the dependence of germ neighborhoods on the index by irreducible components and the identity theorem, not by intersecting infinitely many open neighborhoods. This gives a finite subintersection near each point of the intersection; outside it one excluded analytic set suffices locally. Consequently on a compact subset a finite subintersection suffices on a neighborhood of that compact set, by a finite cover and union of the selected indices. This is a general analytic-set fact, conditional on the analytic premises, not a new regularization result. 6.9.7's countable exceptional sets are null on regular charts, and the common-model comparison only uses the open sets where the modifications are isomorphisms. The explicit 6.9.4 integral diverges logarithmically as printed. No newly demonstrated false statement or proof gap in these reviewed steps.

## POME-EXPONENTIAL-DAMPING-ENDPOINT-MOMENT-001

Severity: low. Status: verified conditional deduction, not a printed error. Proposed addition to 15.17.3 following the strong L^p density convergence, distinguishing the exponential factor from the normalization scalar. Affected interface: 15.17.4 and subsequent zero-exponent limit statements; no assertion about differentiability of c_lambda.

Under exactly the uniform bounds of 15.16.5, write V=V_theta<=0, V-B<=v_lambda<=V, f>=0 in L^p, 0<lambda<=1. All values on the pole set of V can be disregarded in L^p. Set
```tex
Q_\lambda=f\frac{1-e^{\lambda v_\lambda}}{\lambda}.
```
Then
```tex
\sup_{0<\lambda\le1}\|Q_\lambda\|_p<\infty
\quad\Longleftrightarrow\quad f|V|\in L^p.
```
If the moment is infinite, the norm tends to infinity as lambda decreases to zero, not merely along a subsequence. If the moment is finite and v_{lambda_j}->v almost everywhere along any cluster subsequence, then Q_{lambda_j}->-fv strongly in L^p. In particular the damping factor alone has an exact first-order L^p expansion along that subsequence; if the full normalized family converges almost everywhere, the expansion holds for the full family.

Proof. For s>=0 put h_lambda(s)=(1-exp(-lambda s))/lambda. It is increasing in s, bounded above by s, and increases to s as lambda decreases to zero (write it as integral_0^s exp(-lambda t)dt). The common interval yields
```tex
f h_\lambda(|V|)\le Q_\lambda\le f(|V|+B).
```
The upper bound proves sufficiency. The lower bound and monotone convergence applied to f^p h_lambda(|V|)^p prove necessity and divergence to infinity when the moment is infinite. Along an almost-everywhere convergent cluster subsequence the pointwise quotient tends to -fv by h_lambda(s)->s uniformly for bounded s (and each point has the fixed finite upper bound |V|+B). The integrable p-th power majorant f^p(|V|+B)^p gives strong convergence by dominated convergence. The same proof applies to any finite exponent r>=1 if f is in L^r and the corresponding moment is finite. No interchange of a supremum and an unproved limit is used.

The endpoint moment condition is not implied by the abstract assumptions f in L^p and logarithmic V alone: on a disk, V=log|z|^2 and f=|z|^{-2/p}(log(1/|z|))^{-2/p} for 0<|z|<e^{-1}, zero elsewhere. Then f^p integrates as a constant times integral_1^infty t^{-2}dt, while f^p|V|^p integrates as integral_1^infty t^{p-2}dt, divergent for p>1. This is a local example for the scalar damping estimate, not a claim that these data give a solution of the printed global equation. It shows why ordinary strong L^p convergence of the damping factor does not itself yield a linear rate. The normalization scalar c_lambda may have separate asymptotics, not proved here.

Other §15.17 checks: the exponent optimization in lines 63–69 gives alpha/(1+alpha), alpha approaching 2(p-1)/(np+p-1), hence the stated strict endpoint. This is conditional on the deferred smoothing estimates. The compactness corollary 15.15.3 applies to the common interval and common L^p bound for all 0<lambda<=1, not just parameters tending to zero; the proof of density convergence at zero uses the common pointwise bound and dominated convergence. Uniform convergence on a slightly larger coordinate neighborhood plus the displayed Hölder interpolation gives all smaller exponents without separate extraction. Symmetry uses fixed-map L^1 continuity and canonical representatives; it does not require preservation of the chosen barrier. The final selection theorem 11.44.2 remains an unverified upstream input for this run.

## Coverage and restrictions

Two new conditional deductions; zero newly confirmed false statements, demonstrated proof gaps, or complete upstream certificates. §6.9 and §15.17 selected nonexcluded arguments, §18.3 entire introductory exposition, and selected §9.6, §15.15, §15.16 premises. Historical first visits not asserted; legacy records preserved. Demailly approximation/regularization and its dedicated Bergman, L2, Ohsawa–Takegoshi, multiscale-atlas and positivity-loss proof-completion programmes remain deferred-by-user, not resolved. No build, tests, CI, publication, source, registry, permanent tag, or main edits.
