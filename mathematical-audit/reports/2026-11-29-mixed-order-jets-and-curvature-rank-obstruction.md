# Mixed-order jet interpolation and pointwise curvature-rank obstruction

Date: 2026-11-29. Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`.
Audit parent: `dda993a144e69b54d676179f9fedae4b3d016f6e`.

## Scope and immutable anchors

- `docs/sections/jets-integral-curvature-and-projective-embeddings--compact-jet-interpolation-and-positive-line-bundles/index.html`, blob `c517f4c61b6498b988826cc428fdd260e355d5ad`. Whole direct mathematical text, physical lines 7–163. Theorem 10.39.1 (source `73141B3D`, permanent `1EAA4FEF8A05`), lines 17–85; Theorem 10.39.5 (source `FB77BBBE`, permanent `F55376F6016B`), lines 90–158; Remark 10.39.6, permanent `5A9516E200B8`, line 163.
- `docs/sections/vector-bundles-connections-and-extensions--vector-bundle-curvature-and-compact-dolbeault-estimates/index.html`, blob `99198f7b7c618ddefbf4cb21e0c5a0ef8a9c083c`. Whole direct mathematical text, lines 7–210. Proposition 10.33.6 (source `A392CC89`, permanent `DAA549FD5760`), lines 87–116, especially equation (10.33.8), permanent `64227AA6EECF`, line 95, and equation (10.33.9), permanent `7D37E558834B`, line 100. Theorem 10.33.2 permanent `836B94BFF74C`, lines 30–67; Theorem 10.33.10 source `EF1CA782`, permanent `9B323DF3F730`, lines 130–182; Corollaries 10.33.14–15 lines 187–210.
- `docs/sections/jets-integral-curvature-and-projective-embeddings/index.html`, blob `dd0421ce051f8f9862dfae4a6e4ab80716c860e8`: heading/TOC-only, no theorem body.
- Both direct reviews are conditional on their quoted analytic inputs. No historical first-visit claim: the previous matrix rows were legacy-unreconciled. No Demailly regularization, Bergman approximation, weighted extension or dedicated L2 proof-completion programme was reopened. In particular the complete-Hermitian L2 section 11.49 was not audited in this increment.

## POME-MIXED-ORDER-VERY-AMPLE-JET-THRESHOLD-001

Severity low; status **verified conditional deduction** (elementary proof from the very-ampleness hypothesis, not a printed-theorem error). Proposed independent supplement to 10.39.1 and 10.39.5. No change to their statements is required.

**Proposition.** Let H be a very ample line bundle on a compact complex manifold X, and let x_1,...,x_N be distinct points, with nonnegative integer jet orders m_i. Set S=sum_i(m_i+1). For every integer k>=S-1, the simultaneous map
`H^0(X,H^k) -> direct_sum_i J^{m_i}_{x_i}(H^k)`
is surjective. This uniform threshold is sharp on projective space of every positive dimension, even for distinct collinear points.

**Proof.** First consider one point x. Choose a section h_0 nonzero there. Since the complete linear system embeds X, the differentials of its affine coordinate ratios span the cotangent space at x. Linear combinations give sections h_1,...,h_n vanishing at x whose ratios t_i=h_i/h_0 are local holomorphic coordinates. In the frame h_0^d for H^d the global sections
`h_0^(d-|alpha|) product_i h_i^alpha_i`
represent all coordinate monomials of degree <=m whenever d>=m. Thus they span the jet quotient, without any normal-generation assumption.

For each fixed j and each i!=j choose a section a_ij of H vanishing at x_i and nonzero at x_j: very ampleness separates these two points. Put
`A_j=product_(i!=j) a_ij^(m_i+1)`.
This section of H^(S-m_j-1) vanishes to the required orders at all other points and is invertible in the local jet algebra at x_j, after choosing a frame. Set d_j=k-(S-m_j-1)>=m_j. By the one-point argument, any prescribed j-th jet divided by the local unit A_j is represented by a section of H^d_j. Multiplication by A_j gives the desired jet at x_j and zero jets elsewhere. Summing the N sections proves the proposition. The case k=0, S=1 is ordinary constant evaluation.

For sharpness take H=O(1) on P^n and points on one projective line C. Projection of the ambient jet algebra to the jet algebra on C is onto (use a coordinate along C and set transverse coordinates to zero). Surjectivity of the ambient simultaneous map would imply surjectivity onto the direct sum of curve jets, a space of dimension S. But every restricted section is in H^0(C,O(k)), of dimension k+1 for k>=0. If k<S-1 this is impossible. This proves sharpness of the uniform bound, not necessity for arbitrary point configurations on arbitrary X.

**Uniform consequence for positive L.** Given 10.39.5, choose r>=1 such that L^r is very ample and k0>=1 such that L^b is globally generated for every b>=k0. Then for arbitrary distinct points and arbitrary mixed jet orders, the same simultaneous evaluation for L^k is surjective whenever
`k>= r(S-1)+k0`.
Indeed b=k-r(S-1)>=k0. Among global sections of L^b one can choose a section nonzero at all finitely many x_i, because each vanishing constraint is a proper linear subspace and finitely many proper complex linear subspaces do not cover a vector space. Multiplication by this section is invertible on every jet quotient. Apply the preceding proposition with H=L^r and exponent S-1, then multiply. No uniform bound for interpolation norms is claimed. The positive-metric-to-very-ample implication is an explicitly conditional upstream input; the interpolation proof for very ample H is independent of it.

**Direct proof review of 10.39.** In the printed proof the curvature threshold k>=b+(n+m)B+1 is implied by k>=(b+1+nB)(m+1), since n>=1 and b,B>=0. The cutoff logarithms have the weight exponent n+m; radial integration of a leading Taylor term of degree ell gives t^(2ell-2m-1), with logarithmic divergence at equality ell=m. The map I_q places the holomorphic top form on the right and hence commutes with bar-partial without a sign, and the canonical tensor metrics cancel its norm. The removal argument uses unweighted local square integrability from Psi<=0, then the stronger weighted norm forces the jet vanishing only after extension. The uniform pair argument correctly uses additive lower Hessian bounds even for overlapping pole cutoffs; the smooth data sections may use smaller disjoint balls, and no uniform bound on their error norm is necessary for existence. Evaluation and first-jet surjectivity yield global injectivity and local holomorphic embeddings; compactness supplies the topology of the image. The positive root metric in the reverse implication has curvature (1/r)Phi^*omega_FS. The finite disconnected-component remark preserves the separate zero-dimensional case. The weighted point extension, complete-metric L2 solvability and analytic removal inputs are not independently certified here. They are not used in the new very-ample interpolation proof.

## POME-DOLBEAULT-RANK-POSITIVITY-POINTWISE-OBSTRUCTION-001

Severity low; status **verified conditional deduction**, sharp in degree q=1 only. Proposed optional explanatory example after Proposition 10.33.6; no alteration of the existing sufficient bound or global vanishing corollaries.

Use the curvature convention and quadratic identity (10.33.8). Fix n,r,q, with 1<=q<=n, let s=min(n-q+1,r), and choose 1<=m<=s. On C^n tensor C^r put
`w=s^(-1/2) sum_(i=1)^s e_i tensor f_i,`
where both frames are orthonormal. Define the Hermitian curvature quadratic form
`R(xi,xi)=|xi|^2 - t |<xi,w>|^2`.
If rank(xi)<=m, its E-image lies in a subspace W of dimension <=m. Orthogonal projection of w to C^n tensor W has squared norm
`(1/s) sum_(i=1)^s |P_W f_i|^2 <= m/s`.
Cauchy–Schwarz therefore gives R(xi,xi)>=(1-t m/s)|xi|^2, for t>=0. The bound on the overlap is attained by the normalized sum of the first m terms of w. In particular R is strictly m-positive for t<s/m.

Choose a set S0 of q-1 indices disjoint from {1,...,s}; this is possible by the definition of s. In the notation of 10.33.6 take the (n,q)-form with antiholomorphic factor
`v=s^(-1/2) sum_(i=1)^s f_i bar_theta_i wedge bar_theta_{S0}`
and the unit holomorphic top form. Its norm is one. The identity part of R contributes q, by the q-fold contraction count in (10.33.8). For the rank-one negative part, the contraction array indexed by S0 is precisely w (the alternating signs agree with the written wedge ordering); every other nonzero array has its only possible nonzero row among S0, hence is orthogonal to w. The total negative contribution is t. Thus
`<Bv,v>=q-t`.
Whenever qm<s, choose q<t<s/m. Strict m-positivity then coexists with a strictly negative direction of B. In degree q=1 this covers every m<min(n,r); the sufficient rank threshold in 10.33.6 is consequently sharp as a universal pointwise implication in that degree. For q>1 this is only a partial obstruction; no claim is made in the remaining range qm>=s. The same construction at t=q=s/m gives a semipositive-rank endpoint with a zero quadratic direction, not a strict-positive example.

These are genuine local curvature models: write R in blocks R_{j bar k} as in the printed Hermitian convention, with R_{j bar k}^*=R_{k bar j}; the matrix metric
`H(z)=I-sum_(j,k) R_{j bar k} z_j bar_z_k`
is Hermitian positive on a sufficiently small ball and has H(0)=I, dH(0)=0. The printed normal-frame curvature formula R_{j bar k}=-partial_j partial_bar_k H gives the prescribed tensor. Strict rank-m positivity persists on a smaller ball by compactness of the unit rank-at-most-m tensors. No global compact example or cohomology nonvanishing follows from this local obstruction.

**Direct proof review of 10.33.** The frame transformation and Maurer–Cartan relation give (D')^2=(D'')^2=0. In the Chern-normal frame the exterior/contraction anticommutators give the signs of the two Kähler commutators; graded Jacobi with the odd operators gives Delta''=Delta'+[iTheta,Lambda]. The explicit four-operator commutator has the two positive occupation terms and the negative scalar term (line 110); in holomorphic top degree the holomorphic contribution cancels the scalar, leaving exactly the contraction expression used above. The strict m-positivity argument in lines 97–115 uses arrays with q-1 zero rows, so the sufficient rank bound and multiplicity q are correct. In 10.33.10 the joint graph extension, coercivity, elliptic regularity and smooth minimal-norm identification are conditional on the cited analytic primitives. The closedness of the distributional domains and the orthogonality of delta''v to ker D'' are consistent with the Hilbert-complex argument. The q=0 case has no lower-degree adjoint, and the energy inequality directly kills closed forms. In 10.33.14 compactness of the unit rank-bounded locus gives the strict uniform constant; in 10.33.15 the line curvature normalizations give exactly ±2pi(p+q-n). No dedicated weighted L2 chain was reopened; these analytic dependencies remain conditional rather than independently certified.

## Ledger and coverage disposition

Two new mathematical deductions, zero newly confirmed printed errors, zero demonstrated proof gaps, zero completed upstream-chain certifications. Whole direct conditional sections 10.33 and 10.39; heading-only 10.38. Existing source statements and permanent tags remain intact. The proposed supplements affect only interpretation of 10.39.1/5 and 10.33.6/14; no dependent theorem is refuted. All 747 existing matrix coordinates are unique; all 109 coordinates of current main chapter 10 match the matrix (actual chapter index checked). Historical coverage remains unreconciled where indicated.

Audit-only: no builds, tests, CI, source/body/registry edits or publication. Excluded programmes remain deferred-by-user, not resolved or certified.
