# Gauduchon limiting-cone Liouville theorem with a uniform modulus

Date: 2026-12-01. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.

## Scope and classification

Directly read the integrated edition:
- [14.15](https://github.com/MingchenXia/Pome/blob/b6933b772f41b45918f7e25ed1afbbb1fd892272/docs/sections/smooth-monge-ampere-equations--a-liouville-theorem-for-the-limiting-cone/index.html#L7-L158), blob 2a5f42ad68db1f5091a0c2e0c5a29e2c3887cdec, all mathematical lines 7–158. Lemma 14.15.1 (6E3495B1A225), Theorem 14.15.2 (AC61FE141521; source non-kahler-pluripotential-theory:7A4BB576), equations 14.15.3–5 (B2C22D2540A1, C26DE70CAF39, 89711B0B590A).
- [14.16](https://github.com/MingchenXia/Pome/blob/b6933b772f41b45918f7e25ed1afbbb1fd892272/docs/sections/smooth-monge-ampere-equations--the-gradient-bound-by-rescaling/index.html#L7-L69), blob 4081db05fb0a989451c4e536f8e285501c399e81, all mathematical lines 7–69. Proposition 14.16.1 (EFE7268223F4), equations 14.16.2–3 (977E6E7B264D, 3DCC81BE4D1E).

The previous matrix records historic full reviews for both; this is a fresh full direct review, not a first-ever visit. The 2026-11-04 counterexample to removing maximality is not recounted. The published proof's annulus estimate, two-case exhaustion, dimensional reduction and comparison are valid. The rescaling proof uses only complex Hessian bounds to obtain a Laplacian bound, followed by interior W^{2,p} estimates; it does not silently infer a pointwise real Hessian bound. The exact determinant is evaluated in unitary frames, and local lower-test stability does not need convergence of determinants of weakly convergent Hessians. These external elliptic estimates and the prior PDE bounds are not independently certified here.

## POME-GAUD-LIOUVILLE-UNIFORM-MODULUS-001

Low / verified conditional deduction; not a false printed statement. The global Lipschitz hypothesis of Theorem 14.15.2 may be replaced by global uniform continuity, with the same distributional admissibility and viscosity maximality. In particular, every bounded globally Hölder-continuous maximal function is constant. The key is to replace the unweighted energy condition (14.15.4–5) by an *unnormalized weighted* energy. The original statement is unchanged unless the owner chooses to adopt the strengthening.

### Proof

Write d=2n and P_n(H)=((tr H)I-H)/(n-1). Assume v is bounded, uniformly continuous, admissible and maximal as in §14.15. For n=2 the cone is the PSH cone, so boundedness implies constancy (5.24.5). Induct for n>=3. The linear block identity at lines 60–66 reduces maximality and admissibility for a function independent of one complex coordinate to the corresponding conditions in dimension n-1; uniform continuity is inherited.

If v is nonconstant, normalize inf v=0, sup v=1. Use the same smooth radial nonnegative probability kernel eta as the section, strictly positive on the open unit ball. Denote convolution at radius r by [f]_r, and v_e=[v]_e. Then v_e tends uniformly to v on the entire space by its global modulus. The functions v and v^2 are subharmonic: the latter follows by the same square identity for v_e, then the uniform limit. Their radial averages increase with r and converge to 1 at every fixed point (the translation estimate and submean argument at lines 76–86 use boundedness, not Lipschitz continuity).

For a unit complex direction xi define
\[
 W(e,r,x,\xi)=\int_{\mathbb C^n}\eta((y-x)/r)|\partial_\xi v_e(y)|^2\,dy.
\]
In particular this is NOT the probability-normalized energy: it is r^d times that energy. Fix rho>0 and call (r,x) eligible when [v^2]_r(x)+[v]_rho(x)-2v(x)>=4/3.

If for some rho there exist e_k->0, r_k->infinity, eligible x_k and unit xi_k with W(e_k,r_k,x_k,xi_k)->0, translate x_k to 0 and rotate xi_k to the last complex direction. The translated/rotated functions share the original global modulus and boundedness. Arzela–Ascoli and a diagonal extraction give a locally uniform limit a, still uniformly continuous with that modulus and maximal/admissible by Lemma 14.15.1. Their mollifications share the same local limit, because the global uniform approximation error tends to zero. On every fixed ball B(0,R), for sufficiently large k the unnormalized weight eta(z/r_k) is bounded below by a fixed positive constant (continuity and eta(0)>0). Hence the last directional derivatives of these mollifications tend to zero in L^2 on B(0,R). Distributionally the last complex derivative of a is zero. Since a is real, both real derivatives vanish, so a is independent of that complex coordinate. Induction gives a=c in [0,1]. The first term of the eligibility inequality is at most one, while the fixed-radius average and the value at the origin tend to c. This gives 4/3<=1-c<=1, impossible.

Thus for every rho there exists C_rho>=1 such that e<1/C_rho, r>C_rho and eligibility imply W(e,r,x,xi)>=1/C_rho for every unit xi. Otherwise choose a violating quadruple with C_rho=k, producing the forbidden sequences. This step imposes no derivative bound on the mollifications.

Translate so v(0)<1/12. Choose rho with [v]_rho(0)>3/4, and then r>C_rho with [v^2]_r(0)>3/4. The open set D={2v<[v^2]_r+[v]_rho-4/3} contains 0. Fix this r. The Hessian of [v_e^2]_r is A_e+B_e where
\[
 A_e=[2v_e H(v_e)]_r,\qquad
 B_e=[2(\partial_i v_e\overline{\partial_j v_e})_{ij}]_r .
\]
On all space P_n(A_e)>=0 by positivity, since v_e>=0 and convolution preserves the cone. On D, for all sufficiently small e, the weighted-energy bound gives directly
\[
 B_e\geq 2r^{-d} C_\rho^{-1}I.
\]
No estimate of the gradient in a boundary annulus is needed. Choose a fixed c>0 at most 2r^{-d}C_rho^{-1}. Since P_n preserves positive semidefinite matrices, P_n(H([v_e^2]_r)-cI)>=0 on D. Uniform convergence v_e^2->v^2 yields convergence of every derivative after convolution at the fixed scale r, by integrability of the derivatives of eta_r. Thus [v^2]_r-c|z|^2 is smooth admissible on D.

The smooth function h=([v^2]_r-c|z|^2+[v]_rho-4/3)/2 is admissible on D. The open set D'={v<h} contains 0, is bounded (the averages are bounded and c>0), lies in D, and has v=h on its boundary. The comparison part of Lemma 14.15.1 applied to D' contradicts v<h there. This proves the induction.

### Limits, dependencies and proposal

The only compactness extraction is for sequences of translates on Euclidean balls; a common modulus provides equicontinuity. The scaling factor r^d in the energy is essential: with the probability-normalized energy alone, its convergence to zero would not control derivatives on any fixed ball as r tends to infinity. Conversely a lower bound for the unnormalized energy at a *fixed* radius is sufficient for the required strict cone inequality. No claim is made for bounded merely continuous functions without a uniform modulus. Smooth mollification here is elementary Euclidean convolution for a constant-coefficient linear cone; it is unrelated to the excluded Demailly approximation/regularization proof programme.

Proposed replacement: retain all stable tags, replace the global Lipschitz assumption in 14.15.2 by global uniform continuity and replace lines 89–145 with the argument above, updating line 158 accordingly. The original Proposition 14.16.1 remains valid with its existing proof, which already provides a Lipschitz limit; no improvement to its gradient hypothesis is asserted. Its downstream existence application is not certified by this deduction. Conditional on the printed comparison lemma (directly checked), the elementary subharmonic/PSH Liouville and compactness facts; no new external geometric input. No source changes, tests, build, CI or website publication. All excluded programmes remain deferred-by-user.
