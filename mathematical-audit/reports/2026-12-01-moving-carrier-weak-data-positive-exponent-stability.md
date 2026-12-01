# Moving bounded carriers: positive-exponent stability under weak data convergence

Reviewed 2026-12-01; main b6933b772f41b45918f7e25ed1afbbb1fd892272. This is an audit note, not an edit to the reading edition.

## POME-RELATIVE-MA-MOVING-CARRIER-WEAK-DATA-001

Severity: low. Status: verified conditional deduction, not a false printed statement. Proposed addition after Theorem 15.37.26 and alternative stability argument for the positive-exponent portion of the proof of 15.37.4.

### Exact anchors and scope

* docs/sections/relative-equations-under-positive-lower-mass/index.html, blob 75535cb099b754589883aa9f9fa4867fabd89d86. Newly recorded direct review of lines 422–638, 665–813 (excluding the smoothing construction at 659–663; 644–658 context). 15.37.21 source 72DF5346 / permanent 69ED083168C9, lines 428–509; 15.37.24 C3730A6E / D3170E7413EC, 514–521; 15.37.26 3AC74931 / C73D2354DDB2, 530–562; 15.37.28 8F75325F / D23EB7EFA5E3, 571–638; 15.37.32 51776ACC / 74BE83BA167D, 749–777; 15.37.34 65CDBDEA / 13248E1C4143, 789–812. Previously recorded setup and comparison interfaces: 8–81, 248–263, 345–386, 395–419. The proof of 15.37.4 (9B4F60A8 / C568B2958DB9) invokes 5.32.1 at 659; deferred-by-user, not certified.
* docs/sections/plurisubharmonic-functions-and-singularities--hermitian-capacity/index.html, blob 77a9098e9bb922425d11c5b04d8927a3997ad44e: 5.29.2 (5CEF121C5391), 36–44, and 5.29.16 (F56E1BEB2997), 316–329, statement and scaling interface.
* docs/sections/plurisubharmonic-functions-and-singularities--integration-against-non-pluripolar-measures/index.html, blob 15c449ab02d6f8df98edfa07f5286af7ac8e72d1: 5.44.2, 15–31, and 5.44.7, 96–159, relevant moving-carrier integration interface. The local Cegrell result and the bounded-current integration-by-parts calculus remain premises. Do not reopen the smooth approximation alternative mentioned at line 157.
* docs/sections/non-pluripolar-monge-ampere-measures/index.html, blob 5d0f652ffaaaef81cf74d1786082e429f71b3b89: locality at lines 52,77,181–187,207. docs/sections/plurisubharmonic-functions-and-singularities--normalized-compactness/index.html, blob d7ff8eafea43197c77de4bfd335bed0764ab4f69: Theorem 5.25.2 at line 32. These are dependency interfaces, not whole-section reviews.

### Claim

Keep the exact setup of 15.37: connected compact X, semipositive big smooth theta with v_-(theta)>0, model reference phi satisfying the smaller-background condition (16.28.67), Hermitian omega>=theta, and relative envelope class E_phi. Write mu_u for extended MA. Suppose

* psi_j are omega-psh, uniformly bounded and converge in capacity to bounded omega-psh psi;
* nu_j=omega_psi_j^n, nu=omega_psi^n;
* 0<=sigma_j<=A nu_j, and sigma_j converges weakly to a nonzero finite measure sigma;
* lambda_j -> lambda>0;
* u_j in E_phi satisfy mu_{u_j}=exp(lambda_j u_j) sigma_j.

Then u_j converge in L1 and capacity to the unique u in E_phi solving mu_u=exp(lambda u) sigma, and their extended MA measures converge weakly. In particular, no lower density bound, convergence of densities in L1, common lower envelope assumption, or bounded-mass property v_+(theta)<infinity is required. Existence of u_j can be taken from 15.37.4 conditionally; the stability proof needs only the given solutions. The limit is established directly.

### Proof

After dropping finitely many indices choose 0<a<=lambda_j<=b. The bounded-product capacity estimate 5.29.16 gives a uniform bound sigma_j(E)<=D Cap_omega(E) and uniformly bounded masses. Weak convergence and compactness give sigma_j(X)>=m>0. Bounded product continuity gives nu_j -> nu weakly, hence sigma<=A nu by testing nonnegative continuous functions. In particular sigma is non-pluripolar.

Set M_j=sup_X u_j and v_j=u_j-M_j. Then v_j is theta-psh, hence omega-psh, with supremum zero. For T>2,
sigma_j({v_j<=-T}) <= D Cap_omega({v_j<-T/2}) <= 2DC/T
by 5.29.2. Fix T so this is at most m/2. Thus sigma_j({v_j>-T})>=m/2. Since theta>=0, the bounded truncation w_j=max(v_j,-T) is theta-psh with -T<=w_j<=0. On the strict superlevel set, plurifine locality of the extended product identifies mu_{u_j}=mu_{v_j}=MA_theta(w_j). By theta<=omega and 5.29.16, the total mass of this bounded truncation is at most a fixed finite K_T. Consequently

    K_T >= mu_{u_j}({v_j>-T})
        >= (m/2) exp(lambda_j (M_j-T)).

Thus M_j <= T + log(2K_T/m)/lambda_j, uniformly bounded above (K_T>0 by the displayed inequality). This is a *shallow* mass estimate, not an estimate of v_+(theta). Conversely the uniform relative lower mass bound kappa from line 81 yields

    kappa <= mu_{u_j}(X) <= exp(lambda_j M_j) sigma_j(X).

Together with the upper bound on sigma_j(X) and a<=lambda_j<=b, this bounds M_j below. By (15.37.2), u_j<=phi+C with common C. Supremum bounds and 5.25.2 give relative L1 compactness with nontrivial limits.

Choose a fixed B>=0 with u_j<=B, and put z_j=u_j-B<=0. Then translation invariance of the class and measure, and a<=lambda_j<=b, imply

    mu_{z_j} <= A exp(bB) exp(a z_j) nu_j.

Apply 15.37.21 with the single exponent a, common upper relative bound and uniformly bounded psi_j. Its positive-lower-mass alternative gives h' in E_phi below all z_j. Hence h=h'+B is a common lower envelope for u_j. In addition mu_{u_j}<=A exp(bB) nu_j. Along any L1-convergent subsequence, 15.37.26 now gives membership of the limit in E_phi, capacity convergence and weak convergence of mu_{u_j} to mu_u.

To identify the limiting equation, the functions exp(lambda_j x) converge uniformly to exp(lambda x) on (-infinity,B] (including the value zero at minus infinity), by a uniform derivative bound for the exponent parameter, since a>0. The fixed-exponent exponential is Lipschitz on that half-line. Thus the bounded weights exp(lambda_j u_j) converge in capacity to exp(lambda u). Their difference integrates to zero against sigma_j by the uniform capacity bound. The fixed weight exp(lambda u) is bounded quasi-continuous. Given epsilon>0, remove an open set of capacity <epsilon outside which it is continuous, extend continuously with the same bounds, and control both sigma_j and sigma there by their common capacity domination (sigma<=A nu). The same applies after multiplication by a continuous test function. Weak convergence of sigma_j now identifies mu_u=exp(lambda u)sigma.

Corollary 15.37.11 applied in both directions gives uniqueness. The subsequence criterion and relative compactness yield the conclusions for the original sequence. There is no claim that every sequence of approximating potentials converges in the sup norm or that the limiting positive exponent can be replaced by zero.

### Sharp boundary: total variation need not converge

Even on a flat elliptic curve X=C/(Z+iZ), choose a normalized flat Kähler form omega and 0<d<1. Let x be the real coordinate modulo 1. Choose the real smooth potential psi_j proportional to j^{-2} cos(2 pi j x), with coefficient chosen so that dd^c psi_j=d cos(2 pi j x) omega; this is possible by the flat Laplacian formula. Then psi_j ->0 uniformly, nu_j=(1+d cos(2 pi j x))omega ->omega weakly, but ||nu_j-omega||_TV=2d/pi for every j (total variation norm of the signed measure). Take theta=omega, phi=0, lambda_j=lambda=1, u_j=psi_j and sigma_j=exp(-psi_j)nu_j. All u_j are bounded and in E_0; sigma_j<=A nu_j for one A and sigma_j ->omega weakly. The exact equation holds. The unique limiting solution is zero, yet mu_{u_j}=nu_j do not converge in TV. This example verifies that weak data convergence in the moving-carrier statement cannot be silently promoted to TV convergence of solution measures.

### Audit assessment and dependents

The common-envelope mechanism in 15.37.21 and the continuity argument of 15.37.26 are consistent with their stated premises. The shallow-mass estimate supplies the uniform upper normalization for arbitrary bounded moving densities, not merely the strictly positive continuous densities used in Step 1 at lines 665–681. It can be used as an optional stability corollary; it does not change the statement of 15.37.4. The lower-mass hypothesis, positive limiting exponent and capacity convergence of the carrier potentials are retained. The zero-exponent existence proof at 611–638 and 717–739 uses fixed-measure domination and only cluster solutions; no uniqueness of normalized potentials is asserted, consistently with 15.37.34. The prior fixed-carrier asymptotic-defect theorem and prescribed ordinary-type scalar monotonicity are not recounted as new findings.

New direct selected ranges above; earlier 8–419 coverage preserved. No historical first-visit claim, no newly confirmed false printed theorem or demonstrated proof gap, zero complete upstream-chain certifications. All excluded regularization, dedicated Bergman/L2/Ohsawa–Takegoshi and positivity-loss proof programmes remain deferred-by-user. No tests, build, CI, source changes, website publication or main changes.
