# Compactified depth defects and intermediate-current rates — 2026-12-01

Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Reading-edition path: docs/sections/weighted-monge-ampere-measures/index.html, blob 37d9ae29e4861e1f280be6450b2c842b5ce452a3. Source: non-kahler-pluripotential-theory. Direct newly recorded lines 268–552; prerequisite interface lines 81–98, 168–210 re-read. Existing 7–267 coverage retained, not recounted. Line 60's regularization input is deferred-by-user; its proof was not opened. No whole upstream chain certified.

## POME-NPP-COMPACTIFIED-DEPTH-DEFECT-001

Low / verified conditional deduction and proposed proof expansion, not a false printed statement. Anchors: Theorem 13.15.13 (source 312860F2 / permanent 8B2A9680933C, lines 284–305), Corollary 13.15.14 (DBE9BD49 / 7312F05A4396, lines 319–335), Proposition 13.15.15 (D5A8725F / ACA3FA133A3B, lines 340–359), Corollary 13.15.18 (7E0DACC0 / 5804300415EA, lines 397–437), Theorem 13.15.23 (F68A89DA / 18CDC482A9DD, lines 529–552).

Let X and omega be as in 13.15.13, or fix theta as in 13.15.23. Write mu_i for the extended MA measure of nonpositive u_i and mu for that of u. Let u_i -> u in capacity, possibly along a net, and assume mu_i(X) <= C on a final tail. Then mu(X) <= C. Define s_i=-u_i, s=-u, and the graph measures G_i=(id,s_i)_*mu_i, G=(id,s)_*mu on the compact metrizable space X x [0,infinity]. Depth infinity is included in the range, but G and each G_i give it zero mass (the MA measures discard their own pole sets).

**Claim.** If mu_i converges weakly to a finite measure nu, then the entire graph net converges weakly to

    G + (id,infinity)_*(nu-mu),

where nu >= mu. Conversely graph convergence implies base convergence by projection. The same statement applies to every weakly convergent subnet of base measures; bounded mass ensures existence of subnets, not a countable cofinal sequence. Thus all possible loss of mass is a positive measure on the infinite-depth face; it is not in general supported on the pole set of the limiting u.

**Proof.** Fix a continuous compactly supported function a on finite depth [0,infinity), and f in C(X). Take L larger than its support and v_i=max(u_i,-L). The locality identity (13.15.10, lines 202–209), with the function a(-t) zero at -L, gives

    a(s_i) mu_i = a(-v_i) MA_omega(v_i).

For theta use the same equality with its local signed-product expansion as in 13.15.23, with all v_i bounded and Omega-psh for fixed Omega >= theta. The bounded weighted capacity-continuity premise is the one already used in 13.15.9: truncations converge in capacity, a(-v_i) are uniformly bounded quasi-continuous coefficients converging in capacity, and the local products with fixed smooth factors converge. Hence integral f(x)a(s_i(x)) dmu_i -> integral f(x)a(s(x)) dmu. For nets this scalar assertion follows also from the sequential premise by a failure-sequence argument: if the scalar limit fails, for each m choose an offending index beyond a stage where the capacity distance is <1/m, obtaining a contradictory capacity-convergent sequence. No cofinality assertion. The selected 5.27 lines 134 and 13.15.9 lines 202–209 are the stated continuity inputs; their full proof chains are not certified here.

Taking f=1 and nonnegative increasing cutoffs a tending to 1 at all finite depths gives mu(X)<=C by monotone convergence. If mu_i -> nu, taking f>=0 and the same cutoffs shows nu>=mu. For any continuous a on compactified depth, a(s)-a(infinity) vanishes at infinity and can be approximated uniformly by compactly supported continuous functions. Uniform mass bound permits passing these approximations through the integrals. Therefore

    integral f(x)a(t) dG_i ->
    integral f(x)a(t) dG + a(infinity) integral f d(nu-mu).

Finite sums of continuous separated functions approximate every continuous function on the compact product uniformly (alternatively use partitions of unity in the two compact factors and uniform continuity). This proves the claimed full graph convergence. Projection gives its converse. Weak compactness for bounded positive measures on the compact base yields the subnet statement. The finite-depth graph need not be closed; the argument never assumes it is.

**Mass-only criterion.** Under the same boundedness premise the following are equivalent:

1. mu_i(X) -> mu(X);
2. mu_i -> mu weakly;
3. G_i -> G weakly;
4. lim_{T->infinity} limsup_i mu_i({s_i>T}) = 0.

For (1) => (4), choose a continuous nonincreasing cutoff eta_T as in 13.15.9, one up to T and zero at 2T. Since 1_{s_i>2T} <= 1-eta_T(s_i), the limsup of that tail is at most mu(X)-integral eta_T(s)dmu, tending to zero. For (4) => (2), insert eta_T in any test integral, use finite-depth convergence and estimate the discarded parts by ||f|| times the tail; no bound uniform over all indices is needed. (2) => (1) tests against 1. The graph claim gives (2) <=> (3). For sequences of finite measures the asymptotic condition (4) is equivalent to the uniform-in-all-indices condition of 13.15.13: after choosing a tail index for any tolerance, each of the finitely many earlier measures has vanishing deep tails because it does not charge its own pole set. For general nets this finite-prefix argument is unavailable; use (4), not a supremum over the entire directed family.

**Defect recovery at depth.** If mu_i -> nu and T>0 is such that mu({s=T})=0, then for every continuous f the integral of f on {s_i>T} converges to integral_{s>T} f dmu + integral f d(nu-mu). This follows from graph convergence by continuous upper/lower approximations to the depth indicator, since the boundary X x {T} has zero limiting graph mass. There are at most countably many exceptional finite depths. Letting such T tend to infinity recovers exactly nu-mu; no claim is made about a depth with positive level mass. In Example 13.15.17, G_j tends to delta_(0,infinity) although G=0. In Corollary 13.15.18, the limit u=0 has no pole at all, yet the graph defect has mass b-V_omega on X x {infinity}; this confirms the distinction between infinite *approximating* depth and a pole of the limit. The existence construction of 13.14.23 is only a cited premise; no excluded regularization reopened.

Suggested use: add the graph statement after 13.15.13 or as a common supplement to 13.15.13 and 13.15.23. It strengthens the tail criterion and organizes the concentration examples without changing their statements. Corollary 13.15.14 and Proposition 13.15.15 were directly checked: the cutoff times chi is compactly supported; the sum of rho_k is locally finite, and Tonelli is applicable to nonnegative summands.

## POME-NPP-INTERMEDIATE-TOP-MASS-RATE-001

Low / verified conditional deduction, not a printed error. Proposition 13.15.20 (C412D265 / 708664A6CF93, lines 461–517; equation 13.15.21, permanent 13C111AE3D65). Use exactly its smooth shrinking sequence hypotheses on connected compact Y with Hermitian form h, s_j>0 tending to zero, v_j=s_j u_j, H_j=dd^c v_j+s_j h>=0, fixed top mass b. Let M_{r,j}=integral h^{n-r} wedge H_j^r, M_{0,j}=integral h^n. The positive binomial expansion at line 483 bounds every M_{r,j} uniformly. The Stokes identity at lines 502–514 gives for every k and every fixed smooth complementary real eta with d eta=0 or dd^c eta=0,

    integral eta wedge H_j^k = -sum_{r=0}^{k-1} binom(k,r)(-s_j)^{k-r}
                                     integral eta wedge h^{k-r} wedge H_j^r.

In particular, the printed O(s_j) pairing bound holds, including for indefinite eta: the absolute integrals are bounded by trace domination of the positive powers. For k=n and eta=1 this yields the **exact first-order top-mass asymptotic**:

    M_{n,j}/s_j = n M_{n-1,j} + O(s_j)       (n>=2),

where the constant uses the uniform bounds on M_{r,j} for r<=n-2; the sign of the leading term is positive. In n=1 the exact formula is M_{1,j}/s_j=M_{0,j}. Along the common subsequence in the proposition,

    lim M_{n,j}/s_j = n integral h wedge K_{n-1}  (n>=2).

If K_{n-1}=0, then M_{n,j}=o(s_j) on that subsequence; conversely positivity and strict positivity of h imply that o(s_j) forces K_{n-1}=0. For n=2 the Gauduchon trace estimate M_{1,j}=O(s_j) gives the stronger uniform bound M_{2,j}=O(s_j^2), not just o(s_j). These are total mass assertions, not local distributional identities for H_j^n/s_j. The exact signed Stokes identity only tests complementary closed forms, and does not justify a measure-level limit against arbitrary functions.

More generally, if a smooth complementary eta is dd^c-closed (or d-closed) and nonnegative on the strongly positive k-vectors globally, and strictly positive there on an open U, the same O(s_j) estimate bounds integral over each compact L in U of h^{n-k} wedge H_j^k by O_L(s_j): positivity gives domination by eta on L and no cancellation outside L. This strengthens the support consequence at line 516 to a local quantitative vanishing estimate; eta need not be a power of one globally closed semipositive (1,1)-form. No claim of existence of such an eta on a general manifold. If eta is globally strictly positive, K_k=0 on every cluster subnet.

The original proof of 13.15.20 was checked directly: weak coefficient compactness follows from positive matrix trace bounds; dH_j=s_j dh and the preceding-power trace bound imply closed limits; the Stokes calculation gives K_n=0, and the Gauduchon trace gives K_1=0. In the support argument strict positivity is used only on the indicated open region. Suggested supplement after equation 13.15.21; applies to the intermediate-current interfaces in 23.1 without asserting realizability of a prescribed defect.

## Scope and status

Two new conditional deductions; zero newly confirmed false printed statements or demonstrated proof gaps. Newly direct §13.15 physical lines 268–552; prior lines 7–267 retained, with line 60 regularization dependency still deferred-by-user. Selected premise interfaces: §5.27 local products line 134 (blob ddb2ac8d9de27a22152872e07e5e787d138a790e), §5.29 capacity (blob 77a9098e9bb922425d11c5b04d8927a3997ad44e), §13.14 weighted lower semicontinuity and fixed-background construction interface (blob 5d0f652ffaaaef81cf74d1786082e429f71b3b89). No transitive proof certificate. No change to mathematical body, registry, tags, production or website. No tests, builds or CI run. All excluded Demailly/Bergman/L2/extension/atlas/positivity-loss programmes remain deferred-by-user, not resolved.
