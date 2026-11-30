# 2026-11-30 — Logarithmic kernel finite part and noninvariant volume

Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Integrated reading edition: docs/sections/partial-kernels-and-quotient-equilibrium--a-logarithmic-kernel-scale-in-two-dimensions/index.html, blob 2890d8bb6ed8680474da6c440696d52fe62fe55f.
Coverage: whole mathematical exposition of §18.43, physical lines 7–117. The section's stable source tag is 20BFE716, permanent tag 9C0BFE5CB0FF. No historical first-visit claim; the previous section matrix had legacy-unreconciled status. Section 18.42 was consulted for context only, not certified. No weighted L2, approximation or positivity-loss programme was pursued; the explicit fixed-metric integral calculation here is independent of those excluded programmes.

## POME-LOG-KERNEL-LAPLACE-FINITE-PART-001

Severity low; status verified conditional deduction (strengthening, not an erroneous printed theorem).
Lemma 18.43.1, source 7BFEF65A, permanent 99A4F9F834BF, lines 11–51. The hypothesis is exactly W(a,b)=ab+a^3+b^3 on the positive quadrant, t→∞.

The printed leading logarithm and the first-moment estimate are correct. The three-region proof at lines 20–50 gives the stated error, with the factor 6 coming from the third moment of an exponential random variable. We obtain the more precise result

\[
J(t)=\frac{\log t+\gamma}{3t}+O(t^{-3/2}),
\qquad
\gamma=-\int_0^\infty e^{-u}\log u\,du.
\]

Proof: use the positive-variable change u=tab, x=ta^3, so da db=du dx/(3tx) and tb^3=u^3/(tx). By Tonelli,
\[
3t J(t)=\int_0^\infty e^{-u} F(u^3/t)\,du,
\quad F(v)=\int_0^\infty e^{-x-v/x}\frac{dx}{x}.
\]
For v>0, substitution x↦v/x on the interval (0,sqrt(v)) gives
\[
F(v)=2\int_{\sqrt v}^\infty e^{-x-v/x}\frac{dx}{x}.
\]
The difference from twice the exponential integral E(s)=int_s^infty e^{-x} dx/x, s=sqrt(v), is bounded in absolute value by 2v int_s^infty dx/x^2=2sqrt(v). For 0<s≤1, splitting E at 1 and using |e^{-x}-1|≤x gives E(s)=-log s-γ+O(s). The constant is indeed -γ: integration by parts gives int_s^infty e^{-u} log u du=e^{-s} log s+E(s), and the omitted integral from zero to s tends to zero. Hence F(v)=-log v-2γ+O(sqrt(v)) for v≤1. The same error estimate holds for v≥1 by F(v)≤2E(sqrt(v))≤2E(1) and log v=O(sqrt(v)). Its global form permits integration against e^{-u}, with error O(t^{-1/2}) since int_0^infty e^{-u}u^{3/2}du is finite. Inserting -log(u^3/t)-2γ and integrating gives log t+γ. This proves the claim, without invoking Bessel asymptotics or exchanging two singular limits.

Affected dependent: Proposition 18.43.3 (source 3EA55302, permanent BDAF8AE299D2), lines 72–113. Keep the existing lemma as a valid result; optionally append the finite part formula and proof.

## POME-LOG-KERNEL-NONINVARIANT-VOLUME-001

Severity low; status verified conditional deduction (strengthening, not a false printed proposition).
Proposition 18.43.3, source 3EA55302, permanent BDAF8AE299D2. The metric at lines 55–68, equation 18.43.2 (permanent AAC0258C6A86), remains unchanged. Let ν be ANY smooth strictly positive probability volume on P², with local density ρ(z) in the stated affine chart and ρ(0)=ρ0>0. The two independent rotational invariances of ν are unnecessary. In fact,
\[
B_m(p)=\frac{3m}{\pi^2\rho_0\,[\log m+\gamma+O(m^{-1/6})]}.
\]
For invariant ν the stronger error O(m^{-1/3}) inside the bracket holds.

Proof. Write a=|z1|², b=|z2|² and ell(W)=log(1+3W)/3. Fix a small δ>0 so {W≤δ} lies in a bounded coordinate neighborhood of p. Smoothness gives |ρ(z)-ρ0|≤C(sqrt(a)+sqrt(b)) there, with the radial lower bound ρ0-C(sqrt(a)+sqrt(b)) strictly positive after decreasing δ. For any β>0 the bound H_t(a)≤1/(ta) from line 29 gives
\[
\int a^\beta e^{-tW}\,da\,db
\le t^{-1}\int_0^\infty a^{\beta-1}e^{-ta^3}\,da
=O_\beta(t^{-1-\beta/3}),
\]
and likewise for b. For β=1/2 this is O(t^{-7/6}), for β=1 it is O(t^{-4/3}). Since ell(W)≥cW on W≤δ, these moment bounds apply to the weight exp(-m ell(W)) there. The difference of the exponential and logarithmic weights has the bound at line 97, with integral O(m^{-2} log m). The exponential tail on W>δ is exponentially small by J(m/2). For the norm of the constant monomial Z0^m, the actual projective tail is ≤(1+3δ)^(-m/3) by probability normalization.

Let M_m be the infimum of squared norms of global sections with value 1 in the frame Z0^m at p; then B_m(p)=1/M_m by the finite-dimensional extremal characterization, regardless of whether monomials are orthogonal. The constant monomial gives the upper bound
\[
M_m\le \pi^2\rho_0 J(m)+O(m^{-7/6})+O(m^{-2}\log m).
\]
For the lower bound, any such section has a holomorphic polynomial coefficient f(z) with f(0)=1. On every coordinate torus of radii sqrt(a),sqrt(b), its angular mean of |f|² is ≥1, by orthogonality of the distinct Taylor monomials; this is an angular integration with respect to uniform angle, not an assertion of orthogonality for ν. Integrate on W≤δ against the positive radial minorant of ρ and the radial weight. Polar integration has factor π². The resulting lower bound is π²ρ0 J(m)-O(m^{-7/6})-O(m^{-2} log m), uniformly for every admissible f. Thus the two-sided estimate follows. Substitution of the first finding and inversion give the displayed result. If ν is invariant, its first derivatives vanish at the origin as in line 92, so both bounds use β=1 and the error becomes O(m^{-4/3}) before multiplying by m. In the Fubini–Study probability case the leading factor is still 3/2, by the exact volume formula at lines 109–112. No asymptotic for a growing vanishing-order kernel is inferred.

The original proof is valid under its stated invariance hypothesis: the metric descends by homogeneity and positivity; the logarithm of squared holomorphic cubic norms is psh; the curvature at p is zero; the invariant monomial basis and evaluation identity are justified; the normalization and tail estimates agree. Proposed change: either append the noninvariant version or replace the invariance assumption only with the extremal proof above. Keep the permanent and source tags. The moment argument does not use any global Bergman approximation theorem.

## Status and scope

Two verified strengthenings, zero newly confirmed errors or demonstrated proof gaps, zero complete upstream proof-chain certifications. All mathematical lines in §18.43 were directly read; §18.42 and §18.44 are not claimed as fully audited here. Basic positive integration, elementary calculus and the finite-dimensional evaluation norm are the inputs; the extremal identity follows immediately from Cauchy–Schwarz with an orthonormal basis. All prior unresolved and deferred findings remain unchanged. No source, registry, canonicalization, website, build, test or CI modifications. No excluded Demailly approximation or dedicated Bergman/L2 work.
