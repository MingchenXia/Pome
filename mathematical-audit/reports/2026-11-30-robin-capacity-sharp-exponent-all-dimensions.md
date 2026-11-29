# Sharp Robin/fixed-ball capacity exponent in every dimension

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Starting audit head: ad9ac57d7d0e380c7d2e734e018c13d9c9ce367f.

## POME-ROBIN-CAPACITY-SHARP-EXPONENT-ALL-DIMENSIONS-001

Low / verified conditional deduction; not a false printed theorem. Theorem 16.37.3 (source DAE157DD / permanent 27353237EC80, physical lines 79–111) gives alpha(K) <= c(K) <= C_n alpha(K)^(1/n) for compact K in the closed unit ball. Proposition 16.37.8 (source E85DE744 / permanent 30AAD778A456, lines 251–289) rules out exponents b>1/2 in every dimension n>=2, and explicitly establishes sharpness for n=2. The following triangular polynomial polyhedra extend sharpness to every n>=2, conditional only on the printed polynomial covariance formula in 16.32.2. No claim of literature priority; no changes to attribution.

Fix n>=2 and b>1/n. Choose an integer d>=1 so large that n b d > d+n-1. Set d_i=d+i-1 for i=1,...,n. Fix 0<r<1/sqrt(n) and 0<kappa<min_{2<=i<=n} r^(d_i), independently of A. For a real A>1 tending to infinity set B=kappa A and define

    f_1(z)=A z_1^d,
    f_i(z)=A z_i^(d_i)+B f_(i-1)(z), i=2,...,n,
    K_A={z: |f_i(z)|<=1 for all i}.

The degree of f_i is exactly d_i, since the preceding polynomial has smaller degree. Its highest homogeneous part is A z_i^(d_i). These n highest parts have no common nonzero zero. Each K_A contains a neighborhood of zero by continuity. Moreover for z in K_A,

    |z_1|^d<=1/A,
    |z_i|^(d_i)<=1/A+kappa (2<=i<=n).

For sufficiently large A all coordinates have modulus <r. The set is closed, bounded, compact, nonpluripolar, and contained strictly in the unit Euclidean ball. In particular its capacities are positive and the uniform upper-bound question is meaningful on this family.

By Proposition 16.32.2 (source 4F9058E3 / permanent 94014DB9102B, lines 39–53 in docs/sections/maps-and-regularity-of-global-extremals/index.html, blob b20154011d37d46a4d0cc7751863207e5debf183),

    V_KA=V_KA^*=max_i (1/d_i) log^+ |f_i|.

The formula is applicable to unequal degrees: the printed proof replaces f_i by f_i^(D/d_i) with D a common multiple. The new map has degree D and highest parts A^(D/d_i) z_i^D, still with only the common zero 0; thus 16.32.1 and the maximum-norm ball formula 16.30.1 apply. This checks the exact hypotheses rather than applying equal-degree covariance to the original unequal-degree map.

For each fixed A and z=R xi with |xi|=1, the normalized polynomial R^(-d_i) f_i(R xi) converges uniformly on the unit sphere to A xi_i^(d_i). Uniformity follows from the finite lower-degree terms, with constants permitted to depend on A. Consequently

    exp(V_KA(R xi)-log R)
      = max(1/R, max_i |R^(-d_i) f_i(R xi)|^(1/d_i))
      -> max_i A^(1/d_i) |xi_i|

uniformly on the unit sphere. The maximum of the limiting expression is A^(1/d), attained at xi=e_1; it is bounded away from zero on the sphere. Thus gamma(K_A)=(log A)/d and c(K_A)=A^(-1/d) exactly. No simultaneous R,A limit is taken.

On the other hand f_1(e_1)=A and f_i(e_1)=B f_(i-1)(e_1), so f_n(e_1)=A B^(n-1)=kappa^(n-1) A^n. For large A this is >1. Since e_1 lies on the closed unit sphere,

    sup_{|z|<=1} V_KA(z) >= [n log A+(n-1)log kappa]/(d+n-1),
    alpha(K_A) <= kappa^(-(n-1)/(d+n-1)) A^(-n/(d+n-1)).

Hence

    c(K_A)/alpha(K_A)^b
      >= kappa^(b(n-1)/(d+n-1)) A^(nb/(d+n-1)-1/d) -> infinity,

since the chosen d makes the exponent strictly positive. This disproves every proposed uniform power bound with b>1/n, including 1/n<b<=1/2 when n>=3, while preserving the printed result. For n=1 the exact translated-disk sharp coefficient is already documented separately in POME-ROBIN-PLANAR-UPPER-CONSTANT-TWO-001; the present construction is not a repeat of that finding. The family does not determine the optimal multiplicative constant C_n for n>=2.

Proposed addition: retain 16.37.8 and its original attribution and example, append this unequal-degree polyhedron argument (or replace the statement by the stronger all-dimensional exponent claim after review). Affected dependents: the sharpness interpretation of 16.37.3 and 16.37.8 only; no downstream proof needs a weaker hypothesis, no canonicalization or source tag change.

## Other directly reviewed mathematics

Read the integrated section docs/sections/robin-capacity-and-its-quantitative-comparison/index.html, blob 525f388094d0efb6b9ef9f8701d8ac459fd22814, mathematical lines 7–289, including 16.37.1's scalar Sard induction, 16.37.2's compact projective energy identity and sign of B_eta, 16.37.3's fixed-ball comparison, 16.37.4's good-sphere fraction, and 16.37.5's decreasing-compact capacity proof. In 16.37.5 the thickening contains a ball at each point, compactness gives the sandwich, the truncation flux has outside mass plus boundary mass, and the term r_k eta_k is controlled by the specified inverse logarithmic radius. The limiting integrals use fixed weights and the mixed boundary test vanishes on the boundary; no exchange of varying unbounded weights is needed. These are direct conditional checks, not a certificate of the upstream weighted BT and comparison results. Ordinary local radial convolution appearing in these classical arguments is not the excluded Demailly regularization programme; no work on the latter was performed.

Read docs/sections/polynomial-descriptions-of-logarithmic-envelopes/index.html, blob 15d7e0207da1d72653382a1512ca380311b5d5e3, mathematical lines 7–144 (previous selected coverage 11–49 retained; new direct portion 54–144). Checked the homogeneous polynomial representation and dehomogenization, Baire bound and common growth majorant, exact degree handling for constant slice polynomials, product filtration and power trick, and the M=1 Bernstein–Walsh equivalence. The domain-of-existence and discrete interpolation assertions at lines 67 and 73 are required mathematical inputs, not merely historical references; their upstream proof chains were not reopened. No newly demonstrated error in these printed results.

Read 16.32.1–2, mathematical lines 11–53, as selected dependency interfaces. Proper-map finiteness/open/surjectivity and the PSH fiber maximum are upstream inputs; not independently recertified. The explicit triangular model itself has finite fibers and is surjective by successive polynomial root solving.

Read the whole historical exposition docs/sections/history--singular-spaces-and-locally-conformal-geometry/index.html, blob fbd3a956ce38ca0c26520a5781ab2561ddc07637, lines 5–12. Retain history and the explicit external elimination theorem distinction; no proof certification from historical attribution.

Current TOC from docs/index.html contains 747 numbered sections; all 747 distinct matrix coordinates matched, with no missing coordinates. Historical first-visit status remains unreconciled. One new conditional sharpness deduction, zero newly confirmed false printed statements, zero newly demonstrated proof gaps, zero fully certified upstream proof chains. No tests, builds, CI or production changes. All excluded Demailly approximation/regularization, dedicated Bergman, L2, Ohsawa–Takegoshi, multiscale-atlas and positivity-loss programmes remain deferred-by-user.
