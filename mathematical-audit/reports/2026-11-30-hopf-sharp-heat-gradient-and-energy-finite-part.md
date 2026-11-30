# Hopf heat-kernel gradient exponent and energy finite part

Reviewed main: b6933b772f41b45918f7e25ed1afbbb1fd892272.
Integrated source: docs/sections/unbounded-mass-on-hopf-manifolds/index.html, blob f53618e8d808de21687ff9166971cb9302ea8cfb.
Audit baseline review/mathematical-audit: 4def6d1c98e4063c45df2cb6db3d4b761c96af67.

## POME-HOPF-HEAT-LOG-GRADIENT-SHARP-EXPONENT-001

Severity low; verified conditional deduction, not a printed error. Lemma 23.1.17 (source C16AAF0D, permanent 7C9989D90F66), equation 23.1.18 (source 92026DD7, permanent 8EBD296AAFDA), physical lines 273–302. The printed estimate is valid but its exponent coefficient can be sharpened to one:
 
    t k_t(w) <= C_E exp(-|t partial_bar_w log k_t(w)|^2/t), 0<t<=1.

No parameter-dependent constant is needed. The coefficient one is optimal among uniform estimates of this form. This is about the explicit flat elliptic heat kernel in §23.1, not a regularization of a positive current.

Proof. Write r_lambda=w-lambda, Z=sum_lambda exp(-|r_lambda|^2/t), P_lambda=exp(-|r_lambda|^2/t)/Z, and H=-sum P_lambda log P_lambda. The Gaussian formula gives tk_t=2Z; the differentiated formula at lines 235–247 gives G=|sum P_lambda r_lambda|. The exact entropy identity is

    log Z = H - (sum P_lambda |r_lambda|^2)/t.

All series converge absolutely for each t>0, including entropy. The entropy is bounded uniformly in t in (0,1] and w: take a nearest lambda_0 and put l=lambda-lambda_0. The vector w-lambda_0 is bounded by a fixed fundamental-domain radius D. Thus s_lambda=|r_lambda|^2-|r_lambda0|^2 >= |l|^2-2D|l|, and s_lambda >= 0. Because P_lambda <= exp(-s_lambda/t), for |l|>=4D (and l nonzero) we have P_lambda<=exp(-|l|^2/2). The finitely many remaining terms give a uniform second moment sum P_lambda |l|^2<=B_E. Compare with the probability Q_l=exp(-|l|^2)/Z_Q on the lattice. Jensen's inequality gives sum P log(Q/P)<=log(sum Q)=0, so H<=log Z_Q+B_E. Cauchy–Schwarz gives sum P |r_lambda|^2>=G^2. The claimed estimate follows with C_E=2 exp(log Z_Q+B_E).

Sharpness. Fix a lift w=1/4 in the real direction of the rectangular lattice Z+2pi i Z. The unique nearest lattice point is zero and d=1/4. The positive gap to every other squared distance and the Gaussian tail bound above give Z=exp(-d^2/t)(1+O(exp(-c/t))) and sum P r_lambda=w+O(exp(-c/t)) for some c>0. Therefore t log(tk_t) tends to -d^2, whereas G^2 tends to d^2. If a uniform prefactor and exponent coefficient a>1 existed, multiplying its logarithm by t and passing to the limit would give -d^2<=-a d^2, impossible. The statement concerns the coefficient, not an optimal prefactor.

Suggested supplement: add this elementary entropy proof after Lemma 23.1.17. Lemma 23.1.19 and Lemma 23.1.25 use the weaker estimate and remain valid; the sharp exponent need not alter their chosen scale or constants.

## POME-HOPF-HEAT-ENERGY-FINITE-PART-001

Severity low; verified conditional deduction, not a printed error. Lemma 23.1.12 (source 4228F54D, permanent 14E6CDA9AAC4), equation 23.1.15 (permanent E73DDDEDFD02), lines 205–265, especially 255–264. With the exact energy E_eta(t)=integral_E |(F_eta)_w|^2 dA_E, the printed O(eta^2) remainder has the following finite part and exponentially small residual after its linear term:

    E_eta(t)/eta^2 = 2 log(1/t) + C_E^energy + 2t
                    - 2 integral_0^t R(r) dr,
    R(r)=r^(-1) sum_{lambda != 0} exp(-|lambda|^2/(2r)),
    C_E^energy=E_eta(1)/eta^2 - 2 + 2 integral_0^1 R(r) dr.

Here C_E^energy is independent of eta, and the final integral is O(t exp(-1/(2t))) as t decreases to zero. The actual signed residual is nonpositive.

Proof. The exact derivative in line 255 and the Gaussian formula (23.1.10) imply E_eta'(t)/eta^2=-2(1/t-1+R(t)). Integrate from t to 1. The shortest nonzero lattice vector has length one, and for r<=1 the sum is at most exp(-1/(2r)) sum_{lambda !=0} exp(-(|lambda|^2-1)/2), a finite constant times exp(-1/(2r)). In particular R is integrable at zero. Substitution s=1/(2r) gives integral_0^t exp(-1/(2r)) dr/r = integral_{1/(2t)}^infty exp(-s) ds/s <= 2t exp(-1/(2t)). Linearity of F_eta in eta proves the independence of the finite part. This proves the claim without a small-time interchange of an unbounded Fourier sum. The previous energy divergence estimate in Theorem 23.1.1 is unchanged; the sharper expansion quantifies its fixed-ball energy only, not the full Monge–Ampere mass asymptotic.

## Scope and checks

Direct selected integrated reading: §23.1 physical lines 101–674 (101–175 and 202–674 newly recorded relative to the current matrix; 176–201 already selected). Checked the Schur complement and angular/radial normalizations (Lemma 23.1.7), the heat variance and Fourier derivative identities, the square completion (23.1.27), the small/large time bounds of Lemma 23.1.25, and the base correction and dimension transfer (23.1.31–36). In particular the background radial density is (n-1)mu^(n-1)(1-mu), and multiplication by fiber mass 2 and n gives the factor in 23.1.34. On x<0 the average vertical Hessian is zero, leaving the printed bounded contribution; no localization of the large mass to the fixed heat core is inferred from the energy identity.

The Fourier/Parseval and Gaussian integral inputs are used as in the integrated text; their general foundational proofs and the earlier mass identity (23.1.5) were not independently certified here. The entropy and integration refinements are elementary proofs with the displayed heat-kernel formulas as premises. No new false printed statement or demonstrated proof gap. No whole §23.1 certificate, historical-first-visit claim, or complete upstream-chain certificate. Existing selected coverage and findings are retained.

The current main table of contents (docs/index.html) and the audit matrix have the same 747 unique section coordinates. No source, registry, permanent tag, main, or published page changes; no software build, tests, or CI. Demailly approximation and its dedicated Bergman/L2/OT/multiscale/positivity-loss programme remain deferred-by-user, not certified or reopened.
