# Linear blowups: exact fixed divisors, section counts and explicit simultaneous orders

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit only.

## Direct review and anchors

- Whole integrated §12.25, `docs/sections/a-gauduchon-variational-volume--orders-of-degeneration-at-the-nef-boundary--integer-orders-in-fixed-projective-cones/index.html`, blob 82790640609d3d58b131873295a827e8d7869d85, physical mathematical lines 7–256. Lines 10–60 were selected in the November 25 report and are not counted as new coverage. New lines 61–256: incidence charts and the Poincaré–Lelong identity (12.25.5, source 3235A63C / permanent 00C606303647); 12.25.8 (ED40454C / 3F58257FA940, 108–130); 12.25.11 (54FFD86E / 57BC641DA62E, 145–175); 12.25.13 (FE5537BA / 5DAA9B186CEE, 187–204); 12.25.14 (5163B815 / F79036F002E1, 206–234); and 12.25.15 (6ED4750F / EB3698E8A068, 239–253). The blowup chart, rank, divisor sign, pullback potential defined by the pulled-back nonzero section, effective cone inequalities, and endpoint rank jump are consistent. In 12.25.11 the pullback rank may drop, but positivity of the top nonzero mixed intersection on the biholomorphic locus is sufficient. The closed nef formula is a conditional input, not certified transitively.
- Whole integrated §12.33, `docs/sections/a-gauduchon-variational-volume--orders-of-degeneration-at-the-nef-boundary--cotangent-extensions-with-zero-ruling-component/index.html`, blob 67f63edb723e3cfd5ddb9723cc6061190e473feb, lines 7–104; new coverage 7–74 and 98–104, previous selected 76–95 retained. Lemma 12.33.1 (B24582F3 / C3F367EB396E), Proposition 12.33.2 (18B5C1BC / A78CB65BF75E), Proposition 12.33.3 (B736897D / 0414E2D53266), and Problem 12.33.4 (6C3C81CF / AD465D07A4C1). Checked chart signs, homogeneous degree bounds, unique weight blocks by Laurent embedding, the change H=h+(K/q_0)w (q_0 nonzero), multiplication compatibility and the compact rational curves. The problem remains open as printed; no general solution inferred.
- Repeat internal dependency §12.11.1, `docs/sections/a-gauduchon-variational-volume--nef-limits-and-nonattainment/index.html`, blob 086d12a65c46cfb68c7d6fe952266515ca04623b, lines 10–38 (F03E2CAC / 9ECB2B21B601). Infima commute, not an exchange with a minimizing metric. Closed formula depends on the smooth equation input through 12.2.3; not re-proved.
- §12.33.2 dependencies: `docs/tag/2604E6F7AC76/index.html` (12.31.1, EA1E9CBB, statement and initial chart lines 6–24); `docs/tag/711AF6E8C0D8/index.html` (12.31.2, 4B3CCF12, lines 6–55); `docs/tag/37D7893F0652/index.html` (12.32.3, 20BD713D, statement and proof lines 6–24). The latter invokes coherent GAGA for algebraicity, and 12.31.2 uses Serre duality and Riemann–Roch; these remain dependencies, not newly certified. The new calculations below need none of these three.

All §12.25/12.33 source labels above are from non-kahler-pluripotential-theory. Historical attribution and permanent tags retained.

## POME-LINEAR-BLOWUP-EXACT-FIXED-DIVISOR-001

Severity low; verified deduction, not a printed error. Optional corollary of the incidence description and Lemma 12.25.13. Affected dependents: effective divisor subtraction 12.25.14 and examples 12.25.15; no original statement refuted.

For Z=Bl_{P^ell} P^m as in 12.25.4, let r=m-ell-1>=1, H=p^*O(1), Q=q^*O(1) (here using the same letters for the line bundles), E the exceptional divisor. For integers a,b, let L=aH+bQ in additive notation. Then H^0(Z,L)=0 if a<0 or a+b<0. Otherwise the dimension is exactly

    sum_{j=max(0,-b)}^a binom(a-j+ell,ell) binom(b+j+r,r).

Every nonzero section is divisible by the canonical section of E to power max(0,-b), and the *fixed divisor of the complete linear system* is precisely max(0,-b) E; after removal the residual system is basepoint free. This is stronger than just membership of (a,b) in the effective coefficient cone.

Proof: q has fibers P^{ell+1}, and H restricts to O(1), Q to the trivial bundle. Negative a gives zero on every fiber. For a>=0, on a q-chart with t_j=1 write w=lambda t. A section on a fiber is uniquely a homogeneous polynomial of degree a in z_0,...,z_ell,lambda. The coefficients are holomorphic on the base chart: in a local trivialization they can be recovered by evaluating at finitely many fixed fiber points whose evaluation matrix on degree-a polynomials is invertible. Under rescaling a representative t by c, lambda scales by c^{-1}. The coefficient of lambda^j z^alpha therefore transforms as a section of O_{P^r}(b+j). Conversely such coefficients glue the polynomials, so the coefficient description is a direct sum of binom(a-j+ell,ell) copies of H^0(P^r,O(b+j)) for each 0<=j<=a. The elementary homogeneous-polynomial description of these latter sections gives the formula, with a negative degree contributing zero. This also proves the claimed existence criterion without invoking the effective cone lemma.

In the incidence model E is lambda=0 on these charts, a reduced smooth divisor. Thus the minimum possible j is the claimed forced vanishing order. If b>=0 then both pullbacks H,Q are globally generated and so is aH+bQ. If b<0 and a+b>=0, division by s_E^{-b} is holomorphic by the coefficient argument and gives the residual line bundle (a+b)H, since E=H-Q. Conversely multiplication by that canonical power maps all sections of the residual system to sections of L. The residual is globally generated, even when a+b=0, so there are no additional base points or fixed divisors. In particular for b<0 the dimension also simplifies to binom(a+b+m,m), since q-polynomial counting at b=0 counts all degree-(a+b) polynomials in the m+1 homogeneous coordinates z,w (or directly by the Vandermonde identity). The equality of the two formulas can be seen by grouping homogeneous polynomials by w-degree.

For each effective rational/integral ray the same computation at all integral multiples gives the exact asymptotic fixed coefficient max(0,-b), not merely a lower bound. For the *closed* real class aH+bQ, nefness is exactly a>=0 and b>=0: the q-fiber line tests a and a line in E=P^ell x P^r with first coordinate fixed tests b; the latter has H-degree zero, Q-degree one. Nef classes have nonnegative curve degrees by their defining smooth approximate positivity, and the converse follows from the smooth semipositive generators. This characterization does not assert a criterion for arbitrary nonclosed residual backgrounds. The integer section statement concerns complete systems, not individual sections (which can vanish to higher order).

## POME-LINEAR-BLOWUP-EXPLICIT-SIMULTANEOUS-ORDER-001

Severity low; verified conditional deduction on the closed nef volume identity. Optional explicit specialization of the general weighted-intersection comparison already recorded on 2026-11-25; the abstract comparison is NOT counted as new. Anchors 12.25.6–9 (215E8981 / DE6D982F2E21, 7A3B14C3 / EFE1F66045F4, ED40454C / 3F58257FA940) and 12.25.14–15. New content is evaluation of all the relevant intersection numbers and reduction to a closed-form exponent, with simultaneous approach to the residual parameter faces.

For a blown-up factor Z, normalized H,Q satisfy

    integral_Z H^{m-j} Q^j = 1  (0<=j<=r),
    integral_Z H^{m-j} Q^j = 0  (r<j<=m).

Indeed Q^{r+1}=0 as a pulled-back form. For j<=r, fix a linear P^{r-j} in the target of q by j independent hyperplanes. Its inverse image is the incidence model for the restriction of p over the linear P^{m-j} cut out by the corresponding j equations in the w coordinates. It is a smooth codimension-j submanifold, and p maps it biholomorphically away from the center onto the complement of the center in P^{m-j}. The latter complement has full smooth volume. Integration of the pulled-back H^{m-j} is therefore one; the remaining exceptional subset has measure zero. The equality with the mixed integral follows from the hyperplane Poincaré–Lelong formula and Stokes on the successive smooth inverse images; no product of arbitrary singular currents is used. The case j=0 is the same degree-one change of variables.

For fixed coefficients in (12.25.6) write A_i=a_i+b_i, C_i=c_i+d_i (omit C_i on plain factors). Choose Omega=sum kappa_i as in the proof of 12.25.8. Since the fixed coefficient functions are bounded above and below by positive constants, and h is comparable with Omega, the volume of theta+epsilon h is bounded above and below by fixed positive multiples of

    n!/(product_i m_i!) times product_i P_i,

where on a plain factor P_i=(A_i+epsilon)^{m_i}, and on a blown-up factor, with x_i=A_i+epsilon, y_i=C_i+epsilon,

    P_i=sum_{j=0}^{r_i} binom(m_i,j) x_i^{m_i-j} y_i^j.

This is an equality for theta=sum A_i H_i+C_i Q_i and h=Omega, by the closed formula. The constants in comparison are independent of all nonnegative coefficients and epsilon>0. For completeness the pointwise bound by multiples of the corresponding closed form is termwise, and every Gauduchon test quotient preserves that order. The closed form has the displayed integral by the product multinomial formula and the just-proved intersections. No uniform solution estimates or limit interchanges are needed.

The last finite polynomial is uniformly comparable, for x,y>0, to x^{m-r}(x+y)^r: their coefficient lists have the same support j=0,...,r and all coefficients are strictly positive. In particular if A_i is comparable to epsilon^{p_i}, C_i to epsilon^{q_i} (bounded positive ratio; allow p_i=+infinity for identically zero, likewise q_i), the exact simultaneous logarithmic order is

    sum_plain m_i min(p_i,1)
      + sum_blown [(m_i-r_i) min(p_i,1) + r_i min(p_i,q_i,1)].

Exponents may be any finite real numbers; for zero coefficients use the above convention. This follows because x_i is comparable to epsilon^{min(p_i,1)}, and x_i+y_i to epsilon^{min(p_i,q_i,1)}, for 0<epsilon<=1. Constants stay bounded for bounded multiplicative ratios, so logarithmic error is O(1/|log epsilon|). Fixed active coefficients recover n-R(theta), but a path approaching a face need not have that fixed-active-rank order. The earlier general Newton-polytope minimum did not evaluate the specific factor intersections or give this explicit formula.

For example in 12.25.15, fix t>0 and the positive function g, and permit s=s(epsilon)<=t with t-s comparable to epsilon^p for p>=0 (or t-s=0). Then beta_s=(t-s)H+(g+s)Q has simultaneous order (ell+1)min(p,1) under a perturbation epsilon h. The comparison remains uniform because g+s stays bounded above and away from zero. This interpolates between the two fixed-background orders at the endpoint, without asserting an actual fractional order for any one fixed beta_s.

## Disposition and limits

Both original statements checked here remain correct conditional on their inputs. Two new deductions, zero new false theorems, zero demonstrated proof gaps and zero fully certified upstream proof chains. The §12.33.4 geometric problem is not solved; its general nonclosed cases and non-Kähler modifications remain outside these deductions. The proof of 12.33.2 uses the nonzero degree and extension convention of its preceding sections; the cited Riemann–Roch, Serre duality and GAGA inputs have not been independently eliminated. All Demailly approximation/regularization and dedicated Bergman/L2/OT/multiscale/positivity-loss programmes remain deferred-by-user. In particular §11.49 was fetched only to classify its dedicated dual-energy content as excluded, not audited. No builds, tests, CI, production patches, tag changes or publication.
