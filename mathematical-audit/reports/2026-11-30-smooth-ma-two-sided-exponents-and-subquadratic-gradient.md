# Smooth Hermitian MA: two-sided exponent bounds and the sharp subquadratic gradient threshold

Date: 2026-11-30. Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Starting audit head: ba4b59e6b3a546f521876794ce05d61898264f6d.

## Scope and anchors

Integrated reading edition: docs/sections/smooth-monge-ampere-equations--second-derivatives-and-ellipticity/index.html, blob fe3df283b6431886676aa704c588a7dc88aade37, physical lines 7–256. Earlier matrix records selected lines 7–34; the new direct review is 35–256, with 7–34 reread. Section permanent tag CBFCDA7183ED.
The chapter setup (14.1) in docs/sections/smooth-monge-ampere-equations/index.html, blob e35eb98bdc1c62c4938155964945f4d6495b4ee4, lines 7–23, was read as a premise, not counted as a new section.
Assume the compact boundaryless Hermitian manifold setting of the smooth equation, with the printed normalization dd^c=i/(2pi) partial bar-partial. No connectedness is needed for these oscillation-based estimates. The fixed-metric elliptic estimates, Morrey, Evans–Krylov and Schauder are inputs, not certified here. No Demailly regularization, weighted extension or excluded approximation proofs were reopened.

## POME-SMOOTH-MA-TWO-SIDED-EXPONENT-TRACE-001

Severity low; status verified conditional deduction and explicit proof expansion, not a false printed theorem. Anchors: Lemma 14.5.1 source FE968158 / permanent BC4847C0CD7D, eq. 14.5.2 source 9337ECFA / permanent CAD281B47B5A, lines 26–120; Theorem 14.5.5 source 49C333BE / permanent A61645907A4D, lines 126–187; Corollary 14.5.8 source AC24B5B7 / permanent 36B42C74EE0B, lines 235–256.

First check the printed square: in a g-unitary frame diagonalizing h, the norm at lines 49–52 has weights lambda_k^{-1}lambda_j^{-1}. The antisymmetrization of the Chern derivative of h follows from commuting the ordinary third derivatives of u and subtracting the two connection coefficients. The conjugate switch and holomorphic switch in lines 62–80 have derivative terms with sign minus T_ik; reversing i,k gives the plus cross term with D=T h. The h-part of the T-bar-T term is exactly the weighted norm of D; the g-part and differentiated torsion and curvature terms belong to E. In that frame the latter are bounded by C_g(1+S)B. With H_ikbarj=h_ibarj S_k/S, its norm is |partial S|_h^2/S and the mixed contraction with A+D is (partial S+tau) paired with partial S, divided by S. Thus the sign and coefficient of the drift in (14.5.2) agree with the expansion. The proof of 14.5.5 then uses a genuine maximum of Q on the compact X; the small-S branch is controlled by oscillation and the large-S branch by the positive inverse-trace coefficient.

New deduction: in Theorem 14.5.5 replace the hypothesis Delta_g G >= -K by
\[
\Delta_g G\ge -K_0-K_1 S,\qquad S=\operatorname{tr}_g h,
\]
where K_0,K_1 are fixed nonnegative constants; retain osc u <= D and |G| <= K. The same uniform equivalence holds with constants depending also on K_0,K_1. In particular, the final nonnegative-a restriction in lines 250–256 is unnecessary for the **a priori estimates**: every bounded real interval of a is allowed.

Proof. At a maximum x of Q=log S-Au+s^{-1}, s=u-inf u+1, if S<1 then the original oscillation argument applies. Otherwise the determinant and trace inequalities give
\[
SB\ge n^2,\qquad
B=\sum_i\lambda_i^{-1}\ge n e^{-K/n},\qquad
\frac{\Delta_g G}{S}\ge
-\left(K_0/n^2+K_1e^{K/n}/n\right)B.
\]
Thus every step in lines 147–187 is unchanged with K/n^2 replaced by the bracketed coefficient. In detail, at x the derivative condition is S_k/S=(A+s^{-2})u_k. Young's inequality bounds the drift below by
\[
-s^{-3}|\partial u|_h^2-
C_g(A+1)^2s^3 S^{-2}B.
\]
If S^2 <= (A+1)^2(D+1)^3, S is already bounded; otherwise the last coefficient is bounded by C_g. In the latter case the exact Laplacian of Q gives
\[
0\ge (A-C_g-K_0/n^2-K_1e^{K/n}/n)B-n(A+1)
\]
after enlarging C_g independently of A. Choose A making the coefficient at least one. The upper determinant bound gives S <= n e^K B^{n-1} for n>=2 (and S=e^G for n=1). Comparison of Q at x and y gives S(y)<=S(x)e^{AD+1}. The lower determinant bound yields the smallest eigenvalue bound as in the printed proof.

For G=a u+F, |a|<=L, |u|<=M, we have |G|<=LM+||F||_infty and
\[
\Delta_g G=a(S-n)+\Delta_g F
\ge -L S-Ln-\|\Delta_g F\|_\infty.
\]
The generalized trace estimate applies. This also works for negative a with no preliminary gradient estimate. The fixed-operator W^{2,p} estimate then yields a uniform C^{1,alpha} norm for u, hence a uniform Hölder bound for G. The conditional higher estimates follow by the same standard Evans–Krylov and Schauder inputs. This does NOT assert existence, uniqueness, or an invertible linearization for negative a.

Explicit extension interface for line 245: in a relatively compact holomorphic coordinate chart, the Euclidean Hermitian matrices h lie in a fixed compact convex set \(\mathcal K=\{H:mI\le H\le MI\}\) with m>0, by equivalence with the fixed smooth g. Denote the real-to-complex Hessian projection (including the fixed coordinate normalization) by P. The real operator
\[
\mathcal F(x,N)=\inf_{H\in\mathcal K}
\{\log\det H+\operatorname{tr}[H^{-1}(g(x)+P N-H)]\}
-\log\det g(x)
\]
is concave in N. At N=D^2u all supporting affine functions dominate log det h, and H=h attains equality. For positive real increments R the slopes are uniformly comparable to tr R, since P preserves positivity and has trace a fixed positive multiple of the real trace. The x-modulus is uniformly bounded by C|g(x)-g(y)| (including log det g), independently of N. Thus the required uniformly elliptic concave extension and its coefficient regularity are explicit; the named local regularity theorem itself is not reproved. Higher regularity uses differentiated uniformly elliptic equations with Hölder coefficients as printed.

Proposed correction/extension: retain 14.5.5 as stated or add the generalized lower bound, and replace the last paragraph's nonnegative interval by a bounded real interval for estimates only. Affected interface: 14.5.8 and the continuity-method a priori estimates, not negative-exponent solvability. Retain the classical elliptic external inputs.

## POME-FIXED-ELLIPTIC-SUBQUADRATIC-GRADIENT-001

Severity low; status verified conditional deduction, not a printed error. Lemma 14.5.7 source 09F214FC / permanent E5E1B9237922, lines 195–230, and motivation line 191. The printed linear-growth argument is correct: on the fixed compact atlas the local W^{2,p} estimate and Morrey give the displayed bound; the coordinate difference quotient and small fixed t absorb the linear term.

New deduction: the same conclusion holds if the linear-growth hypothesis is replaced by
\[
L_v:=\|\Delta_g v\|_\infty\le A(1+K_v^b),\qquad K_v:=\|dv\|_{\infty,g},
\qquad 0<b<2,\quad \operatorname{osc}v\le M.
\]
The threshold 2 is optimal for this abstract hypothesis, even on a flat complex torus.

Proof: the local linear elliptic estimates already used in the printed proof give a scale-sensitive interpolation inequality. Choose finitely many relatively compact coordinate charts with inner subcharts covering X, with a common coordinate radius r_0>0 around every point in an inner subchart. For 0<r<=r_0, rescale v(x+r y)-v(x) to the unit real ball. The rescaled coefficient matrices of the fixed operator are uniformly elliptic with uniform smooth coefficient bounds (the scaled derivatives have factors r); the rescaled right-hand side is r^2 Delta_g v. Interior W^{2,p} on the half ball, p>2n, and Sobolev embedding give the center gradient estimate
\[
r|dv(x)|_g\le C_g(M+r^2 L_v).
\]
No global inverse or mean-zero normalization is needed. The constants are uniform in x and r by the finite atlas and rescaled coefficient bounds. Taking a supremum and minimizing in r gives
\[
K_v\le C_g'(M+\sqrt{M L_v})
\]
with r_0 absorbed into the fixed constant: if M=0 then v is constant; for M>0 take r=min(r_0,sqrt(M/L_v)) when L_v>0 and r=r_0 when L_v=0. Therefore
\[
K_v\le C_g'(M+\sqrt{MA}(1+K_v^{b/2})).
\]
Since b/2<1, the right-hand side is strictly sublinear in K_v apart from the fixed constant, and gives a uniform bound; the assumed inequality then bounds L_v. Explicitly, if K_v>2C_g'(M+sqrt(MA)), then K_v^{1-b/2}<=2C_g'sqrt(MA). The degenerate cases A=0 and M=0 follow directly from the same estimate.

Sharpness: on the fixed flat complex torus (C/(2pi Z+2pi i Z))^n with constant Hermitian metric, take v_k(z)=sin(k Re z_1), k positive integer. It has oscillation 2, K_v=c_1 k and L_v=c_2 k^2 with fixed positive constants from the metric convention. For every b>=2, L_v<=A(1+K_v^b) with a fixed sufficiently large A, but K_v and L_v diverge. This is a counterexample only to the hypothetical exponent >=2 extension under the stated abstract assumptions, not to Lemma 14.5.7 or a geometric PDE with additional structure.

Proposed extension: add the scale-sensitive proof and sharpness after 14.5.7. Any dependent trace-gradient closure with growth exponent strictly below two can use it; no application requiring exponent two is certified. Keep GT01 attribution and external linear elliptic inputs, including uniform interior W^{2,p} and Sobolev/Morrey.

## Coverage, residual status

One whole direct conditional review of the current 14.5 mathematical text (new 35–256, prior 7–34 reread); one selected chapter-setup interface. The new results are two conditional deductions, not new confirmed errors or demonstrated proof gaps. No complete upstream chain certified. The previous connectedness findings for normalization/uniqueness are unchanged; these estimates use global oscillation and do not resolve those findings. Excluded regularization/approximation/Bergman/L2/extension programmes remain deferred-by-user, not resolved. No builds, software tests, CI, publication, production-source or permanent-tag edits.
