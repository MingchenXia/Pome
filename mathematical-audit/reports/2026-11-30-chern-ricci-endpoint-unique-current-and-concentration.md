# Chern–Ricci endpoint: uniqueness of the annihilating current and sharp concentration

Date: 2026-11-30. Reviewed main: `b6933b772f41b45918f7e25ed1afbbb1fd892272`. Audit branch only.

## POME-CHERN-RICCI-ENDPOINT-UNIQUE-ANNIHILATOR-001

Severity: low. Status: verified conditional deduction (not a false printed theorem). The proof uses the explicitly printed smooth product model and the coefficient convention, not any regularization theorem or flow existence result.

**Anchors.** `docs/sections/a-gauduchon-variational-volume--current-tests-for-smooth-positivity/index.html`, blob `4cf9e352c0d94c34ccaed0e41948a095fcfa8213`. Proposition 12.34.12, source label `233B5FB5`, permanent tag `83512AFDC859`, lines 287–308; concluding paragraph 318 expressly leaves uniqueness unasserted. Theorem 12.34.10, source `E7934A47`, permanent `AFAF4566FE5D`, lines 230–282. Model definition in `docs/sections/a-gauduchon-variational-volume--positive-volume-without-bigness/index.html`, blob `4e892ab379abdfa3b6520671db344e94bbc7a51a`, lines 10–19. Coefficient convention in `docs/sections/a-gauduchon-variational-volume--a-compact-dual-problem-over-gauduchon-currents/index.html`, blob `1c0f7efb92914b8a55754bd5039d7319392fb03b`, lines 13–26.

**Statement.** Let B=P^m, Y=P^1, m>=2, n=m+1, and let omega and w denote the normalized Fubini–Study forms on B and Y. Set t=(m-1)/m, x=sum_{j>=1}|Z_j|^2/sum_{j>=0}|Z_j|^2, a=x/t, p=[1:0:...:0], Z={p}xY, theta=omega+a w and h=omega_0=(n+1)omega+(a+2)w. The endpoint background alpha differs from theta by dd^c of the smooth function log(a+2). Let G_h be the positive dd^c-closed (n-1,n-1) currents R with h-trace mass one. Then the face {R in G_h : integral alpha wedge R=0} is the singleton {[Z]/2}; its trace probability is exactly the pushforward of w from Y.

**Proof.** By Stokes the pairing with alpha equals the pairing with theta. Proposition 12.34.12 proves that any annihilator is supported on Z and that P_R=n Pi_vert relative to h, with trace probability sigma=h wedge R. For any smooth real (1,1) test beta, write its vertical restriction as beta|_{Z}=b w, where b is smooth on Y. Since h|_Z=2w, the coefficient formula gives R(beta)= (1/2) integral_Y b dmu, where mu is the probability obtained by identifying sigma with a measure on Y. Taking beta=dd^c of the pullback of a smooth real f on Y gives integral_Y (dd^c f/w) dmu=0. Thus mu is a distributional harmonic measure on Y relative to w. To identify it, for any smooth g with integral_Y g w=0 solve dd^c f=g w (the scalar Poisson equation on the connected compact curve, equivalently the mean-zero Laplace inverse). Then integral_Y g dmu=0. Constants have the same integrals for mu and w. Density of smooth functions in continuous functions gives mu=w. Hence R(beta)=(1/2) integral_Z beta, so R=[Z]/2 as a current. The converse already follows from restriction and Stokes. The Poisson inverse is the standard compact scalar elliptic input; the above argument can also be obtained from distributional Weyl regularity and the maximum principle. It is not a new proof of the general elliptic theory.

**Proposed addition.** After 12.34.12, insert the above two-paragraph argument. Amend the last sentence at line 318 to retain the caveat on metric collapse and convergence, but state that the trace probability is in fact unique. The printed proposition itself is correct. Affected interface: 12.34.7 and the model's trace identity at lines 312–318; no alteration of their statements is needed.

## POME-CHERN-RICCI-ENDPOINT-SHARP-WEAK-CONCENTRATION-001

Severity: low. Status: verified conditional deduction. Same model, hypotheses and anchors, particularly 12.34.12 lines 301–307. This extends the exact zero-defect statement to approximate annihilators without assuming any weak limit or metric evolution.

For R in G_h put delta=integral theta wedge R=integral alpha wedge R. Let sigma=h wedge R, H=tr(P_R Pi_horiz)/n and q=1-H. Write r=a/(a+2)=x/(x+2t). Then 0<=H,q<=1, 0<=delta<=1, and the exact identity is

    delta = integral (H/(n+1)+r q) d sigma.

Since 1/(n+1)>=x/(n+1) and r>=x/(1+2t)>=x/(n+1), it follows that

    integral H d sigma <= (n+1)delta,
    integral x d sigma <= (n+1)delta.

In particular sigma{x>=s} <= (n+1)delta/s for s>0. This also controls the horizontal trace component. These estimates require no continuity of P_R.

There is an exact fiber marginal even for positive defect. Define the finite positive measure on Y

    eta = (pr_Y)_*(q/(a+2) sigma).

For smooth f on Y, the vertical coefficient of dd^c pr_Y^* f relative to h is (dd^c f/w)/(a+2), and its other blocks vanish. Since dd^c R=0, eta annihilates dd^c f/w, so the same compact Poisson argument gives eta=c w, where c=eta(Y). The identity 1/(a+2)=(1-r)/2 yields

    0 <= 1/2-c = (1/2) integral (H+r q) d sigma <= (n+1)delta/2.

Now let beta be a smooth real (1,1) test and write its vertical restriction along each fiber as b(z,y)w. Its vertical contribution to R(beta) is integral b(z,y) q/(a+2) d sigma. The smooth function b satisfies |b(z,y)-b(p,y)|<=C_beta sqrt(x(z)): in a fixed affine chart around p, x=|z|^2/(1+|z|^2), and on the compact complement sqrt(x) is bounded below. Cauchy–Schwarz and the preceding estimate control the replacement of b(z,y) by b(p,y) by C_beta sqrt(delta). The exact marginal then replaces this contribution by c integral_Y b(p,y)w. Replacing c by 1/2 costs O_beta(delta).

To bound the nonvertical blocks, use the h-orthogonal product splitting and positivity of P_R. The horizontal contribution is bounded in absolute value by ||B_beta||_infty integral H d sigma, where B_beta is the matrix of beta relative to h. In a unitary frame, the squared norm of the mixed column of P_R is at most its vertical diagonal entry times the sum of the horizontal diagonal entries, by the positive 2x2 minors. Thus the mixed contribution is bounded by 2||B_beta||_infty integral sqrt(H q) d sigma <= 2||B_beta||_infty sqrt((n+1)delta). Combining these bounds, and delta<=1, proves

    |R(beta) - (1/2)[Z](beta)| <= C_beta sqrt(delta).

Consequently every net of normalized currents with delta tending to zero converges weakly to [Z]/2, not just along a subsequence. No total variation convergence is implied.

**Sharpness.** For z near p let Z_z={z}xY and R_z=[Z_z]/(a(z)+2). These are closed positive normalized currents; their defects are delta_z=a(z)/(a(z)+2). In the affine coordinate choose z=(s,0,...,0) with s real tending to zero through positive values. Take a smooth test beta=b_0(z)w, where b_0 agrees with Re z_1 near p (use a smooth compactly supported chart cutoff). Then [Z](beta)=0 and R_z(beta)=s/(a(z)+2). Since delta_z is asymptotic to s^2/(2t), no exponent greater than 1/2 works uniformly for this fixed test. For z!=p the supports are disjoint, so trace probabilities need not converge in total variation.

**Proposed addition and dependents.** Add this quantitative variant after 12.34.12, with the exact marginal and the sharp exponent. It clarifies which weak collapse of dual currents is provable; it says nothing about local smooth convergence or diameter of the evolving primal metric. No source/tag/canonicalization changes made.

## Direct review scope and other dependencies

- Section 12.34, lines 67–348: newly recorded direct reading of flow normalization, scalar equation, continuation estimate structure, lifetime formula, explicit endpoint and twisted flat examples. Lines 7–65 reread (previous audit already selected them). Direct proof checks are conditional on the printed trace estimate, classical parabolic short-time existence, parabolic Evans–Krylov and Schauder estimates (12.34.4 lines 112, 138–151 and 173–175). These analytical inputs are not supplied or transitively certified here; the new current results are independent of the parabolic inputs. The scalar equation uses the factor 2 pi consistently, and the affine test current pairing gives the stated finite maximal time conditional on continuation. The flat-torus example is a valid diameter obstruction.
- Line 7 says “largest a” for a strict positivity condition; 12.34.1 lines 20–39 correctly use the supremum and prove the strict interval (-infinity,m_h(theta)). Suggest replacing “largest” by “supremum” in this exposition. This is a wording clarification, not a false theorem.
- Selected interfaces: 12.14 lines 10–19 (model), 12.7 lines 13–26 (matrix and determinant convention). Prior audit history preserved. No full upstream proof-chain certificate, no claimed first historical visit. Demailly approximation, dedicated Bergman/L2/OT/multiscale/positivity-loss work remains deferred-by-user; not reopened.
- Current main TOC `docs/chapters/index.html` blob `c0c07abf4d8f7575b54cff2ec694fcf987f51cf8`: all 747 section coordinates match the 747 distinct matrix rows. No tests, builds, CI, production edits or publication.
