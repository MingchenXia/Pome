# Invariant Hessian geometry and mixed-mass rank collapse

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Integrated reading edition: docs/sections/a-gauduchon-variational-volume--the-hessian-metric-and-its-completion/index.html, blob 23a7f2a1dab791569c39a0ff5f056f52bfc200fe.
New direct reading: physical lines 227–609 (continuation between the earlier 7–226 and 610–1062 visits). Prior history retained. No complete transitive certification; no source edits or builds/tests/CI.

## POME-HESSIAN-LINEAR-CONE-JORDAN-CRITERION-001

Low / verified conditional deduction, not an error in the printed theorem. Anchors: Lemma 12.6.9 (016ADD09/81EECB4E9700, lines 230–273), equation 12.6.11 (C5579362/3C044D127EF7), Theorem 12.6.12 (0545D460/B01FA2265C81, lines 283–355), proper-subspace example immediately preceding 12.6.18 (lines 359–367).

Assume W is a real linear subspace of Herm(n) containing a positive definite matrix, S_W={A in W:A>0,H det A=1}, H>0. Use the printed invariant determinant Hessian metric g_A(U,V)=tr(A^{-1}UA^{-1}V)/n. Fix A_* in S_W and set J=A_*^{-1/2} W A_*^{-1/2}. Then I belongs to J. The following conditions are equivalent:
- J is closed under the Jordan product U o V=(UV+VU)/2.
- Every ambient fixed-determinant geodesic between points of S_W stays in S_W.
- For every A,B in S_W the intrinsic distance equals the ambient distance in 12.6.10.

Proof. Congruence by A_*^{-1/2} is an isometry and makes the determinant level 1. If J is Jordan closed, it contains every polynomial in each of its elements (including constants times I). For a positive element A, interpolation on its finitely many distinct eigenvalues gives A^s in J for every real s. The identity ABA=2 A o (A o B)-A^2 o B shows that all congruences by elements of J preserve J. Thus A^{-1/2} B A^{-1/2}, its real powers, and A^{1/2}(A^{-1/2} B A^{-1/2})^t A^{1/2} lie in J; the determinant formula from 12.6.11 keeps them at level 1. This proves the second condition and hence the third.

Conversely, suppose the third condition. By properness in 12.6.12 the intrinsic length space is geodesic: take constant-speed, uniformly Lipschitz nearly minimizing paths in a compact ball, extract a uniformly convergent subsequence by Arzela–Ascoli, and use lower semicontinuity of length (supremum of partition sums). Its minimizer is also ambient minimizing. For endpoints I,C>0, the logarithm contraction proved in 12.6.9 bounds the Euclidean length of the logarithm path by sqrt(n) times its ambient length (the differential bound extends to locally Lipschitz paths). Equality of length with ||log C||_F forces that logarithm path to traverse the straight segment from 0 to log C: at every intermediate point equality in the Euclidean triangle inequality is necessary. Thus its image contains the entire exponential segment. Applying congruence reduces arbitrary endpoints to this case. The second condition follows.

Now take U in J and small real t, so I+tU>0. Its determinant-normalization C_t=(det(I+tU))^{-1/n}(I+tU) belongs to J. The second condition implies C_t^{1/2} in J, hence (I+tU)^{1/2} in J by scalar multiplication. The Taylor expansion at t=0 gives I+tU/2-t^2 U^2/8+O(t^3); the finite-dimensional closedness of J gives U^2 in J. Polarizing squares proves Jordan closure. No classification theorem for Jordan algebras is needed.

A complementary quantitative estimate valid without Jordan closure: for A,B in S_W let l_i=log eig_i(A^{-1/2}BA^{-1/2}), L=max l_i-min l_i. Then
L/sqrt(2n) <= d_full(A,B) <= d_W(A,B) <= L/2.
For the lower bound use (max l_i-min l_i)^2 <= 2 sum l_i^2. For the upper bound use the normalized linear path N(t)=((1-t)A+tB)/lambda((1-t)A+tB) already in the printed proof. After congruence and diagonalization the eigenvalues of its logarithmic velocity before trace removal are k_i(t)=(e^{l_i}-1)/(1-t+t e^{l_i}). The squared speed is their variance under uniform weights. This is at most (max k_i-min k_i)^2/4, since variance is at most mean squared deviation from the midpoint of their range. The k_i are ordered like l_i and integrate to l_i on [0,1], so integration gives L/2. In particular d_W <= sqrt(n/2) d_full for n>=2; for n=1 S_W is a singleton. Also sum l_i=0 implies |l_i| <= sqrt((n-1)/n)||l||_2 <= sqrt(n-1)d_W. Thus the order bound 12.6.17 improves from exp(sqrt(n)d_W) to exp(sqrt(n-1)d_W), with the same improvement in 12.6.15 for the invariant minimizing forms. The latter coefficient is optimal over all W: take full Herm(n), relative logs ((n-1)t,-t,...,-t) with t>0 and use the exact ambient distance. No optimality of the general d_W/d_full upper bound is asserted.

The printed distance/properness theorem is correct; proposed optional proof expansion after its proper-subspace example. Applies also to the background Hessian distances of 12.6.26 (3842469D/7AA419EEDABE, lines 497–584), but not a claim of pointwise control of nonconstant minimizing metrics. Dependencies: the determinant formula and the invariant metric identification in 12.6.5–7 are premises, not newly recertified.

## POME-INVARIANT-THREEFOLD-MIXED-RANK-COLLAPSE-001

Low / verified conditional deduction, not a false printed result. Anchors: Proposition 12.6.22 (D2B09014/7294934ED49C, lines 432–456), Corollary 12.6.25 (7F261537/9BB432CC1FE6, lines 458–482). Under the exact compact complex Lie-group quotient and invariant coframe hypotheses of these statements, let A>=0 have rank r (0<=r<=3), positive eigenvalues a_1,...,a_r, and let u be bounded theta_A-psh. Set T=theta_A+dd^c u and h_0=theta_I. Then
T^k wedge h_0^{3-k}=0 as a positive measure for every r<k<=3, and
binom(3,r) integral T^r wedge h_0^{3-r} <= H product_{i=1}^r a_i.
Here T^0=1 and the empty product is 1.

Proof. For every epsilon>0, u is theta_{A+epsilon I}-psh. The positive-background upper-mass identity 12.6.22 and the bounded multilinear product used in 12.6.25 give
sum_{k=0}^3 binom(3,k) epsilon^{3-k} integral T^k wedge h_0^{3-k}
<= H det(A+epsilon I)=H epsilon^{3-r} product_i(a_i+epsilon).
Each term on the left is nonnegative. Isolate term k, divide by epsilon^{3-k} and let epsilon decrease to zero. For k>r the right side tends to zero; for k=r it tends to the displayed upper bound. A positive measure of zero mass vanishes. The r-th bound is sharp for u=0, by comparison of the coefficient of epsilon^{3-r} in the invariant determinant identity. The same inequalities hold for non-pluripolar powers of arbitrary theta_A-psh u, using bounded truncations max(u,-j) after subtracting a constant and restricting to {u>-j}, exactly as in 12.6.25, with h_0 a smooth positive test factor. This does not assert that arbitrary mixed products of different potentials vanish or that classical products of unbounded potentials are defined.

Proposed expansion of 12.6.25; it gives more than top-degree vanishing, including the sharp leading-order bound at rank r. Conditional on 12.6.22 and the bounded mixed-product construction 5.28.2 (890BD62D/3EDAB69A7289); the cited 12.15.4 proof's deferred regularization input is not reopened. No external proof chain newly certified.

## Coverage and status

New direct selected 12.6 lines 227–609: matrix log derivative, normalized affine path, properness, Iwasawa quotient and volume normalization, positive background mass and semipositive rank, fiber-invariant densities and Schur complement proof. Earlier 7–226 and 610–1062 records preserved, no whole-section increment or historical first-visit claim. Also read the algebraic-setting passage of 22.1 lines 1365–1518 (blob 8448d710690ebe1cc28040f9611d05c9d008a961), separating the GAGA gluing argument and previously reviewed rotation splitting from the uniform multiplier-ideal generation and approximation inputs: those are dependency-only, not certified or expanded. No new NA finding claimed. All specified excluded programmes remain deferred-by-user. Two new conditional deductions, zero confirmed false statements or demonstrated proof gaps, zero full transitive certificates.
