# Geodesic energy defect and exact one-sided slopes

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272. Audit base: 4b9fbd8d4b07c74c519aaa346deab7ab77bf2442.

## Scope

Integrated reading edition: [docs/sections/geodesic-rays-in-the-space-of-potentials/index.html](https://github.com/MingchenXia/Pome/blob/b6933b772f41b45918f7e25ed1afbbb1fd892272/docs/sections/geodesic-rays-in-the-space-of-potentials/index.html), blob 52bf9e459a0dfb1c8afe79556db037450be06bb3. New direct recorded mathematical ranges 411–645 and 1316–1549; rechecked 385–410, 646–692 and metric interfaces 701–757. Earlier direct reports for the other ranges are retained, not recounted as new work. No whole upstream-chain certification. The current TOC's 747 unique section coordinates exactly match the existing matrix. Historical first-visit status is not asserted.

Selected dependency statements in docs/sections/the-envelope-operators--p-envelopes--relative-full-mass-classes/index.html: 16.5.14 at line 186, 16.5.37 at 643, 16.5.49 at 963, 16.5.52 at 1079, 16.5.54 at 1117. No change to the underlying text or permanent tags.

## POME-GEODESIC-SIGNED-SUP-ALL-SUBSEGMENTS-001

Severity: low. Status: verified conditional deduction and proof simplification; no false printed theorem.

Anchors: Proposition 17.10.24 (SGPT 74EB2527, permanent 8AB36536E36D, lines 403–541); Lemma 17.10.28 (EFEDFCE7, 8A0F90757653); Proposition 17.10.29 (DA98E9AA, DE479E2BD255, equation 17.10.30, lines 565–644); Proposition 17.10.37 (72CF4A43, 9335B48D7458, lines 645–651). Downstream: 17.10.39, permanent FD1B5378AA06, lines 664–690.

Retain exactly the relative full-mass hypotheses of 17.10.29, with u_1 preceq u_0. Write u_t for the Perron geodesic and C = sup(u_1-u_0) on the common finite locus. This is finite real: upper finiteness follows from singularity comparison and lower finiteness from existence of a point where both potentials are finite. The printed 5.15.21 and 5.14.6 comparison interfaces identify this supremum with the least real constant in u_1 <= u_0+C everywhere. Equivalently, one can use the essential supremum for a smooth positive volume, because almost-everywhere inequalities of theta-psh functions extend everywhere. Using the common finite locus is legitimate even when the pole sets differ.

For each 0 <= a < b <= 1 the exact formula is

    ess sup_X (u_b-u_a) = (b-a) C.

Here no lower uniform bound on u_1-u_0 is assumed. For proof, let w_t=u_t-tC. By affine invariance (17.10.23) it is a geodesic, and by 17.10.24 it extends as a subgeodesic on [0,1]. Since w_1<=w_0, 17.10.28 gives w_b<=w_a for every a<b. Thus u_b<=u_a+(b-a)C globally. If the least upper constant for the pair (a,b) were strictly less than (b-a)C, chaining this stricter inequality with u_a<=u_0+aC and u_1<=u_b+(1-b)C would give u_1<=u_0+C-epsilon for some epsilon>0, contradicting the definition of C. This proves the exact signed formula, including all subintervals, without differentiating the convex time curves, choosing endpoint limits outside a pluripolar set, or exchanging supremum and derivative.

It recovers 17.10.30 directly. Under the two-sided bounded-type hypotheses of 17.10.37, reverse time and apply the same argument to obtain

    ess inf_X (u_b-u_a) = (b-a) ess inf_X (u_1-u_0).

The almost-everywhere and common-finite-locus formulations agree as above. The proof also supplies a direct replacement for the "almost identical proof" reference in 17.10.37. Unlike the previously recorded asymmetric Perron slope *inequality* for equivalent endpoints in 17.16, the new statement is the equality of the one-sided signed supremum for every subsegment under just one-sided comparison, with a short proof. The printed first-segment equality is not itself counted as a new theorem.

## POME-GEODESIC-EXACT-D1-ENERGY-DEFECT-001

Severity: low. Status: verified conditional deduction; no false printed theorem.

Anchors: Proposition 17.10.65 (SGPT 8F8682C7, permanent 0C8741A27906, lines 1319–1547), particularly the product energy identity 17.10.74 (0F481A9AC521, lines 1457–1462); Definition 17.10.41 (08EFAEA550B1), ordered formula 17.10.42 and metric Lemma 17.10.45 (488B7E9EA42C). This is a consequence, not an assertion of independent certification of the preceding plurifine or integration-by-parts inputs.

Let v_t be any subgeodesic on [0,1] with all slices in E^1(X,theta;phi), and endpoints u_0,u_1. Let g_t be the Perron geodesic between those endpoints; it belongs to the same class by 17.10.24. Use Pome's unnormalized relative energy E=E_theta^phi and its d_1, with no division by the reference mass. Define L(t)=(1-t)E(u_0)+t E(u_1). Then exactly, for every t,

    D(t):= d_1(v_t,g_t) = L(t)-E(v_t) >= 0.

Indeed v_t<=g_t by the Perron definition, so the rooftop of the two is v_t. Substituting this into the definition of d_1 gives E(g_t)-E(v_t); 17.10.65 identifies E(g_t)=L(t). In particular a subgeodesic is the geodesic if and only if it has affine energy on the full interval.

There is also an interior one-slice rigidity and quantitative version: D is concave on (0,1), and for any fixed s in (0,1),

    sup_{0<=t<=1} d_1(v_t,g_t) <= D(s)/min(s,1-s).

To verify concavity, first consider a subgeodesic uniformly of bounded relative type, |v_t-phi|<=C on the common finite locus. In 17.10.65 Step 1 (lines 1330–1462), the compact product extension, local truncation sandwich and nonnegative measure calculation use only the p_1^*theta-psh complexification and this uniform relative bound, not Perron maximality. In particular identity 17.10.74 holds for this subgeodesic: dd^c_z E(v_{-log|z|}) is the pushforward of the positive local nonpluripolar (n+1)-fold measure divided by n+1. The representative is continuous on compact interior annuli by the uniform convex time-function bounds and energy monotonicity and constant-shift law, exactly as at line 1410. Thus radial subharmonicity gives convexity of t -> E(v_t) in the interior. Maximality enters only in Step 2, which we do not use for v.

For general finite-energy v, the convex endpoint upper barrier gives v_t<=phi+C uniformly (the endpoints are each bounded above by phi plus a constant). The functions v_t^(k)=max(v_t,phi-k) have joint psh complexification by maximum, are uniformly bounded relative to phi for each k, and decrease slice by slice to v_t. Their energies are convex on (0,1) by the previous argument; the finite pointwise decreasing limit is E(v_t) by 16.5.37. A pointwise finite limit of convex functions is convex, hence D=L-E(v_t) is concave. No endpoint energy continuity for the arbitrary subgeodesic is needed. In particular D is nonnegative by the exact ordered metric formula and D(0)=D(1)=0.

For t>s, apply concavity to s between r and t, where 0<r<s, and use D(r)>=0 to obtain D(s)>=(s-r)/(t-r) D(t). Let r decrease to zero: D(t)<=t D(s)/s<=D(s)/s. For t<s, similarly use an interior r increasing to one to get D(t)<=(1-t)D(s)/(1-s)<=D(s)/(1-s). The endpoints have zero defect by definition. Thus the displayed uniform estimate holds. In particular, if E(v_s)=L(s) at even a single interior time then D vanishes on the entire interval, and metric separation (17.10.45) implies v_t=g_t for every t. No geometric sharpness of the coefficient is asserted.

The same argument identifies the distributional energy defect curvature for uniformly bounded relative type: -dd^c_z D(-log|z|) is exactly the positive pushforward in 17.10.74, because L(-log|z|) is harmonic on the annulus. For arbitrary E^1 paths we only claim convexity and the metric estimate, not a general product-measure identity without further proof.

Potential downstream use: a single-time energy test for identifying a candidate subgeodesic, and a quantitative uniform d_1 estimate without assuming the candidate itself is a metric geodesic. This does not assert uniqueness of all d_1 metric geodesics.

## Dependencies and disposition

The local nonpluripolar truncation comparison in lines 1419–1442, the cancellation of the vertical smooth background in lines 1445–1462, and the monotone-limit endpoint passage in lines 1507–1543 were checked directly. The binomial coefficient n+1 and the 1/(n+1) energy normalization cancel as printed. The external integration-by-parts input Xia19b (line 1397) and EKF plurifine maximality inputs (line 1484) remain external dependencies, not independently certified by this report. The latter are needed for the geodesic affine energy theorem, not for the convexity of the arbitrary subgeodesic derived from Step 1. Historical attribution remains intact.

No new confirmed false theorem, proof gap, or whole upstream certificate. No source, registry, permanent tag, main or website edits. No tests, build, or CI performed. All user-excluded Demailly approximation/regularization and dedicated Bergman, L2, Ohsawa–Takegoshi, multiscale and positivity-loss programmes remain deferred-by-user and were not reopened.
